# Update from compiled version

Just re-download from [release](https://github.com/dracoapi/dracowalker/releases) while keeping other files (config, etc...).  

# Updating from source

To update, go to the root folder of dracowalker and:
```
git reset --hard HEAD
git pull
npm i
tsc
```

You shouldn't have to `get reset` if you didn't modify files outside config file (which you shouldn't)
