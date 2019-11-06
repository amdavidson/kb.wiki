# Install Debian 10
Just use generic Digital Ocean Instance with public keys pre-configured

## Update
`apt update && apt upgrade -y`

## Utilities

### Generic
`sudo apt install mosh neovim curl stow`

### UFW
`sudo apt install ufw
sudo ufw allow ssh
sudo ufw allow mosh`

## User Config
Log in as root: 
    `adduser amd`


# Wireguard
## Install Wireguard
`echo "deb http://deb.debian.org/debian/ unstable main" > /etc/apt/sources.list.d/unstable.list
printf 'Package: *\nPin: release a=unstable\nPin-Priority: 90\n' > /etc/apt/preferences.d/limit-unstable
apt update
apt install wireguard wireguard-dkms linux-headers-$(uname -r)`

## Wireguard Config