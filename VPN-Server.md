# Install Debian 10
Just use generic Digital Ocean Instance with public keys pre-configured

## Update System
```
apt update && apt upgrade -y
```

## Install Utilities

### Generic
```
sudo apt install mosh neovim curl stow zsh
```

### UFW
```
sudo apt install ufw
sudo ufw allow ssh
sudo ufw allow mosh
```

## User Config
Log in as `root`:
```
adduser amd
mkdir ~amd/.ssh
cp ~root/.ssh/authorized_keys ~amd/.ssh/
chown -R amd:amd ~amd
chmod 700 ~amd/.ssh
chmod 600 ~amd/.ssh/authorized_keys
```

Log in as `amd`:
```
git clone https://github.com/amdavidson/dotfiles ~/.dotfiles
cd ~/.dotfiles
stow -t $HOME tmux zsh vim
chsh -s /usr/bin/zsh
```



# Wireguard
## Install Wireguard
```
echo "deb http://deb.debian.org/debian/ unstable main" > /etc/apt/sources.list.d/unstable.list
printf 'Package: *\nPin: release a=unstable\nPin-Priority: 90\n' > /etc/apt/preferences.d/limit-unstable
apt update
apt install wireguard wireguard-dkms linux-headers-$(uname -r)
```

## Wireguard Config