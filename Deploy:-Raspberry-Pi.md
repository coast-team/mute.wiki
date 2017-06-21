We presume having a fresh installation of Raspbian OS and that the Raspberry Pi is available on `RASP_IP` IP address. Thus we will deploy 
- Signaling server on `ws://RASP_IP:8000`
- HTTP server serving MUTE at `http://RASP_IP`

## Install
Install NVM, NodeJS 7.10.0, PM2, Signaling server (sigver), HTTP server (live-server).
```shell
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash &
source ~/.bashrc &
nvm install node v7.10.0 &
npm install -g pm2, sigver, live-server
```
## Build MUTE and Transmit
Edit `~/mute/src/environment/environment.prod.ts` file.
```
export const environment = {
  production: true,
  devLabel: false,
  fetchIceServers: true,
  signalingURL: 'ws://RASP_IP:8000',
  storages: []
}
```
Run `npm run build`, then transmit all files and folders inside just generated `dist` folder to Raspberry Pi: `~/html`

## Run Servers
