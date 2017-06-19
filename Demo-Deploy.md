Rapid MUTE deployment for demonstration purpose on Raspberry Pi for example.

## Prerequisits
- `dist` folder with MUTE built
- [nvm](https://github.com/creationix/nvm) - Node Version Manager
- NodeJS >= 7.7.3
- [PM2](http://pm2.keymetrics.io/) - advanced, production process manager for NodeJS
- [node-static](https://github.com/cloudhead/node-static) - rfc 2616 compliant HTTP static-file server

## Install
Install `nvm`:

    curl https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh | bash

then execute:
```
source ~/.bashrc
nvm install node
npm install -g pm2
pm2 startup
npm install -g node-static
```

## Run
Check where `node-static` has been installed:
```
which static
```
For example we got `/MY_PATH/static` as a response for the previous command. Then:
```
cd dist
pm2 start --name mute /MY_PATH/static -- --host-address IP_ADDRESS --port 80 --gzip --spa
pm2 save
```

## Conclusion
We have a running instance of HTTP server listening on `http://IP_ADDRESS:80` made to serve a Single Page Application. It supports for sending compressed responses and startups on system boot automatically.
