## Common Deb (apt) commands

### upgrade
- `sudo apt upgrade` & `sudo apt update`

### Check daemon service
- `sudo systemctl status service`

### Start daemon service
- `sudo systemctl start service`

### Enable at sturtup daemon service
- `sudo systemctl enable service`

### Packages
- install package
`sudo apt install pckg`

- uninstall package
`sudo apt purge pckg*`

### Individual package

1. yt-dlp
- `sudo wget https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -O /usr/local/bin/yt-dlp`

- `sudo chmod a+rx /usr/local/bin/yt-dlp`

2. Fastfetch (alt to neofetch)
- `sudo add-apt-repository ppa:zhangsongcui3371/fastfetch`

- `sudo apt install fastfetch`

3. Install qBittorent
- `sudo apt install dirmngr ca-certificates software-properties-common apt-transport-https -y` #dependancies

- `sudo add-apt-repository ppa:qbittorrent-team/qbittorrent-stable -y.` #ppa (micro app repo)

- `sudo apt update` #recognize the new software

- `sudo apt install qbittorrent`




## Common deb Troubleshoot commands

- `echo 'blacklist ntfs3' | sudo tee /etc/modprobe.d/disable-ntfs3.conf`

This command fixes issues with mounting or accessing NTFS partitions by writing to the priveledged etc/modprobe.d/ to disable the **ntfs3** kernel module and use the older **ntfs-3g**
