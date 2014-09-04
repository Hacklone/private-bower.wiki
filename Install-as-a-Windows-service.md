# Install private-bower as a Windows service
Using [qckwinsvc](https://github.com/tallesl/qckwinsvc)

## Install node.js
[http://nodejs.org/](http://nodejs.org/)

## Install private-bower
```
npm install -g private-bower
```

## Install qckwinsvc
```
npm install -g qckwinsvc
```

## Set up service
```
> qckwinsvc
prompt: Service name: PrivateBowerServer
prompt: Service description: Private Bower server
prompt: Node script path: <Path to your npm folder>/private-bower/bin/private-bower
Service installed
```

And you're ready to go