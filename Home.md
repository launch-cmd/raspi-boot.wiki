
## Checklist
Before continuing with this guide, please make sure you have the following components.
- 2x Raspberry Pi (at least Raspberry Pi 2)
- 1x UTP cable
- 1x micro-sd card (16GB recommended)
- 1x [Raspberry Pi OS](https://downloads.raspberrypi.org/raspios_lite_armhf/images/raspios_lite_armhf-2021-01-12/2021-01-11-raspios-buster-armhf-lite.zip) (previously called Raspbian) image


## Flashing the image
Flash the Raspberry Pi OS image on the micro-sd card using tools like `balenaEtcher` or `Rufus`. Open the boot partition of the sd-card and create a file called 'ssh'.
```
touch ssh
```

Next start disabling ipv6 by adding the command below to the first line of `cmdline.txt` Make sure all commands on this line are separated by spaces!
```
ipv6.disable=1
``` 


## Configuring the diskless client
To diskless boot a Raspberry Pi first set `usb_boot_mode` in `/boot/config.txt`

```
echo program_usb_boot_mode=1 | sudo tee -a /boot/config.txt
```
After this restart the Pi to check if `usb_boot_mode` is now set.
Execute the command below.
```
vcgencmd otp_dump | grep 17:
```

This command should return `17:3020000a`. If this is not the case, please repeat the steps above.

Please also take note of the MAC address of `eth0` as we will need this information in the following steps. The MAC address can be acquired by running `ifconfig`.


## Configuring the server
The client is now setup and ready, so let's configure the server. The sd card from the previous steps can be used to set up the server as well. Start by connecting the server to the internet using the UTP cable. Now boot the server using the sd card and wait for the Pi to boot. 

Search for the IP address of the server in your router. An alternative way to get the IP is by pinging to `raspberrypi.local` however this does not always work.

Log in to ssh with username `pi` and its IP address .
```
ssh pi@ip_address
```
The password is `raspberry`.

Now that the ssh connection with the Pi is established, there are two options, continue following this guide, or [download the script](https://github.com/launch-cmd/raspi-boot/wiki#download-the-script).

## Manual Configuration
Running the script might be easier, but configuring the server manually is much more fun!

Let's start of by getting some updates for apt packages:
```
sudo apt update
``` 
After that install rsync. Rsync is needed to backup the filesystem of the Raspberry Pi. This backup will be the basis for the client's filesystem.
```
sudo apt install rsync -y
```

Create a folder for the filesystem:
```
sudo mkdir -p /nfs/client
```

With rsync installed, let's copy the filesystem
```
sudo rsync -xa --progress --exclude /nfs / /nfs/client
```

When rsync is done, create a copy of the boot folder:
```
sudo mkdir /tftpboot
sudo chmod 777 /tftpboot/
sudo cp -r /boot/* /tftpboot/
```
Regenerate ssh keys because those were copied to the client as well:
```
sudo rm /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server
```

Make sure the client can get its filesystem from NFS by installing an NFS server:
```
sudo apt install nfs-kernel-server -y 

echo /nfs/client *(rw,sync,no_subtree_check,no_root_squash) | sudo tee -a /etc/exports

echo /tftpboot *(rw,sync,no_subtree_check,no_root_squash) | sudo tee -a /etc/exports

sudo systemctl enable nfs-kernel-server
```
#### Ethernet
Configure the ethernet interface of the server. The `10.0.0.1/30` subnet is used. The server will use the `10.0.0.1` address. The client will use the `10.0.0.2` address. This will be configured in dnsmasq.conf later. Open `/etc/dhcpcd.conf` using `nano` and add the following settings to this file:
```
interface eth0
static ip_address=10.0.0.1/30
static routers=10.0.0.1
nogateway
```
#### Dnsmasq
Install dnsmasq for DHCP and TFTP to serve the bootfiles to the client. Dnsmasq will also cache DNS requests. 
```
sudo apt install dnsmasq -y
```
Open `/etc/dnsmasq.conf` with `nano` and add the following settings. Make sure to substitute your own client MAC address for `aa:12:bb:34:cc:dd` on the last line of the settings.
```
#explicitly exclude wlan0 interface
except-interface=wlan0

#interface server should listen on
interface=eth0

#server should not forward domain names without a dot (.com)
domain-needed

#server should not forward reverse lookup of local names
bogus-priv

#server should not poll changes in /etc/resolv.conf
no-poll

#server should not read /etc/resolv.conf file for upstream name servers
no-resolv

#server should use upstream name servers from cloudflare or google
server=8.8.8.8
server=1.1.1.1

#dns cache size
cache-size=1000

#tftp boot server
enable-tftp
tftp-root=/tftpboot
pxe-service=0, "Raspberry Pi Boot"

#dhcp range for eth0
dhcp-range=eth0, 10.0.0.2, 10.0.0.2, 24h
dhcp-host=aa:12:bb:34:cc:dd,10.0.0.2,client
```

Enable forwarding of traffic for ipv4. This way traffic can be forwarded from wlan0 to eth0.
```
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
```

Make sure that dnsmasq starts when the server does:
```
sudo systemctl enable dnsmasq
```
#### Hostfiles
To be able to resolve local hostnames, change the `/etc/hosts` file. Remove the line with `127.0.0.1 raspberrypi` and add `10.0.0.1 gateway` and `10.0.0.2 client` on seperate lines.
Now change the hostname of the server in `/etc/hostname`. Replace `raspberrypi` with `server`.
Do the same for the client hostname in `/nfs/client/hostname`. Replace `raspberrypi` with `client`.
Remove the line with `127.0.0.1 raspberrypi` in `/nfs/client/hosts`.


#### Firewall
The configuration of the firewall will make sure that traffic can flow between `wlan0` and `eth0`.
The iptables firewall package will be used:
```
echo iptables-persistent iptables-persistent/autosave_v4 boolean true | sudo debconf-set-selections

echo iptables-persistent iptables-persistent/autosave_v6 boolean true | sudo debconf-set-selections

sudo apt install iptables-persistent -y
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
sudo systemctl enable netfilter-persistent
sudo netfilter-persistent save
```
#### Configuring client files
Lastly some client files need to be modified. The cmdline file needs to point to the NFS server. 
Open `/tftpboot/cmdline.txt` and replace the line starting with `root=` by:
```
root=/dev/nfs nfsroot=10.0.0.1:/nfs/client,vers=4.1,proto=tcp rw ip=dhcp rootwait elevator=deadline ipv6.disable=1
```
Point the `/nfs/client/etc/fstab` file to the correct boot files. Remove all but the `proc` line from this file.
Add the following line below the `proc` line:
```
10.0.0.1:/tftpboot /boot nfs defaults,vers=4.1,proto=tcp 0 0
```

#### Configuring WiFi
With all those steps done, the only thing left is to configure WiFi on the server. Do this using `raspi-config`.
When WiFi is configured, shutdown the Pi. Continue reading the guide at [Testing](https://github.com/launch-cmd/raspi-boot-server/wiki#testing)

## Download the script
You can download the script [here](https://github.com/launch-cmd/raspi-boot/releases/tag/1.0). 
Copy this script to the Pi using `scp` or `git clone`An alternative way to download this script from the Pi: 
```
curl -O -J -L https://github.com/launch-cmd/raspi-boot/releases/download/1.0/boot_script
```

make sure it can be executed.
```
sudo chmod +x boot_script
```

Let's continue executing the script.


## Executing the script
The boot_script has multiple arguments. Those arguments are specified below.

### Mandatory
- `-m` or `--mac` - MAC address of the client device
- `-w` or `--wifi-region` - WiFi region used in wpa-supplicant.conf
- `-s` or `--ssid` - SSID wlan0 should connect to
- `-p` or `--password` - The password used to connect to the specified SSID

### Optional
Note: when changing either 'boot-server-ip' or 'boot-client-ip', make sure to also change the other. 
They both need to be inside the same subnet! Also note that without changing the code, only the `x.x.x.1` and `x.x.x.2` address in a subnet can be used because of a `/30` subnet mask.

- `-v` or `--verbose` - When this flag is used, verbose output of all commands will be shown (default: false)
- `--server-hostname` - The hostname of the server Raspberry Pi (default: server)
- `--client-hostname` - The hostname of the client Raspberry Pi (default: client)
- `--boot-server-ip` - The IP address of the server (default: 10.0.1.1)
- `--boot-client-ip` - The IP address of the client (default: 10.0.1.2)

### Example
Below is an example of a possible run command for boot_script. Please make sure to always run with `sudo`
```
sudo ./boot_script -m 12::3a:45:c6:d7:8e -w US -s WiFiToConnectTo -p PasswordOfWifi
```
Or a version using all arguments:
```
sudo ./boot_script -m 12::3a:45:c6:d7:8e -w US -s WiFiToConnectTo -p PasswordOfWifi --server-hostname boot-server --client-hostname boot-client --boot-server-ip 192.168.10.1 --boot-client-ip 192.168.10.2
```

## Testing
After all the configuration steps it is now time to test!
First make sure that the server Pi has fully powered down.
Next, start by disconnecting the Pi's UTP cable from the internet. Plug the internet side of this cable into the client Pi instead.
The two Raspberry Pi's should now be connected together using the UTP cable.
The client Pi should not yet be connected to power. First boot the server Pi again and search for it on the network. It will have a different IP from before because it is now using WiFi to connect.

After reconnecting to the server using ssh, connect the client Pi to power.  
It should boot in about 2 minutes. To monitor this process the command below can be used:
```
tail -f /var/log/daemon.log
```
The logs should show the client getting bootfiles.
After this the client should send a DHCP request. When this has happened the client is ready. Start a connection using ssh.
```
ssh pi@client
```