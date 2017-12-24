## Download compiled release

Download latest compiled version from https://github.com/dracoapi/dracowalker/releases.  
Then move to [configure](config).  

## Build from source

This is always up to date.  

First install [node](https://nodejs.org) and [typescript](https://www.typescriptlang.org/index.html#download-links). Then:

```
git clone https://github.com/dracoapi/dracowalker.git
cd dracowalker
npm i
tsc
```
Update config.yaml file, see in data for an example, then:
```
node ./bin/app.js
```

## Video
![](https://github.com/dracoapi/dracowalker/blob/screenshots/install.gif?raw=true)