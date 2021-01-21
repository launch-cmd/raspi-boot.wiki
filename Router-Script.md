## Downloading the script
Download the script using curl
```
curl -O -J -L https://github.com/launch-cmd/raspi-boot/releases/download/1.0/router_script
```

## Executing the script
The router_script has multiple arguments. Those arguments are specified below.

### Mandatory
- `-w` or `--wifi-region` - WiFi region used in wpa-supplicant.conf
- `-s` or `--ssid` - SSID for AP
- `-p` or `--password` - password for AP

### Optional
Note: when changing either `dhcp-start-ip` or `dhcp-end-ip`, make sure to also change the other and `dhcp-subnet-mask`.
 
`dhcp-start-ip` or `dhcp-end-ip` need to be inside the same subnet!

- `-v` or `--verbose` - When this flag is used, verbose output of all commands will be shown (default: false)
- `--ap-ip` - The IP address of Access Point (default: RASPI_AP)
- `--dhcp-start-ip` - The first IP address in the AP DHCP range (default: 10.0.2.2)
- `--dhcp-end-ip` - The last IP address in the AP DHCP range (default: 10.0.2.254)
- `--dhcp-subnet-mask` - The subnet mask of the AP DHCP range (default: 255.255.255.0)

### Example
Below is an example of a possible run command for boot_script. Please make sure to always run with `sudo`
```
sudo ./router_script -w US -s WiFiAPName -p PasswordOfAP
```
Or a version using all arguments:
```
sudo ./router_script -w US -s WiFiAPName -p PasswordOfAP --ap-ip 192.168.10.1 --dhcp-start-ip 192.168.10.2 --dhcp-end-ip 192.168.10.254 --dhcp-subnet-mask 255.255.255.0
```