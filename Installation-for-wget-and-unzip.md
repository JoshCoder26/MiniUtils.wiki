# Here's how to install wget and unzip if you don't have them!
## The check
First, you need to check if you have wget:

`command -v wget &> /dev/null && echo "Exists" || echo "Install wget!"`

and unzip:

`command -v unzip &> /dev/null && echo "Exists" || echo "Install unzip!"`
## Installing wget and unzip
If you don't have wget and unzip, then install it using the folowing code:
### Ubuntu / Debian / Linux Mint / Kali Linux
If you have one of these distros, install wget and unzip using: `sudo apt update; sudo apt install wget unzip`, and then enter your password.
### CentOS 7 and older / Fedora 21 and older
If you have this distro, install wget and unzip using: `sudo yum install wget unzip`, and then enter your password.
### CentOS 8 or newer / Fedora 22 or newer / RHEL / Alma / Rocky
If you have one of these distros, install wget and unzip using: `sudo dnf install wget unzip`, and then enter your password.
### Arch Linux / Manjaro
If you have one of these distros, install wget and unzip using: `sudo pacman -S wget unzip`, and then enter your password.
### OpenSUSE
If you have this distro, install wget and unzip using: `sudo zypper install wget unzip`, and then enter your password.