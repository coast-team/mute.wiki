# Configure raspberry Pi for demos.
The following configuration is only for demonstrations, not production.

## Install
We presume having the fresh installation of Raspbian OS.

**update OS**
```
sudo apt-get update
sudo apt-get dist-upgrade
```
**Setup root user**
```
sudo passwd root
```
**Enable ssh for root**
- Edit: `sudo nano /etc/ssh/sshd_config`
- Find this line: `PermitRootLogin without-password`
- Edit: `PermitRootLogin yes`
- `reboot` or restart sshd service using: `/etc/init.d/ssh restart`

**Autologin on root**
- Edit `/etc/lightdm/lightdm.conf`
- Set `autologin-user root`

**pm2 issue fix**
Use the following command for pm2 startup:
- `pm2 startup`
- `pm2 save`
- Edit: `/etc/systemd/system/pm2-pi.service` and comment out the following line: `#Type=forking`