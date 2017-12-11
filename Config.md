Configuration is done via a `config.yaml` file in the data directory.  
There is a example file to start with.

## Credentials
Define how the bot is connecting to the server.
You don't have to but it's better to define a deviceId. Ideally the same as your phone, or you can generate one.  
For example here: https://www.guidgenerator.com/ (choose uppercase).
```
credentials:
  login: Google
  deviceId: AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAAAAAA
  username: your google email address
  password: your password
```

## UI & Running multiple bots
If you want to run multiple instances on the same machine and still use the UI, you need to configure a different port for each instance. The is done through the `ui.port` setting.
```
ui:
  enabled: true
  port: 8001
```

## Routers
Routers define how the bot is finding directions to walk to.  
Zoom on how to configure [[routers]]