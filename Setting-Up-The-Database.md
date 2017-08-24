GPKG is powered by REDIS. Its a simple key-value in memory database that is very easy to setup. Please read the docs on the REDIS. This is a tutorial on getting it setup in a local network. If you want the server to be accessed to the internet you will have to edit the .conf file. Tutorial to do that is here: [redis tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-the-redis-one-click-application)


---------

Setting up Redis on OSX

```
brew install redis
```

Launch Redis when the server starts on OSX:

```
ln -sfv /usr/local/opt/redis/*.plist ~/Library/LaunchAgents
```

Start Redis server via “launchctl”.
```
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```

Stop Redis on autostart on computer start.
```
launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```

Location of Redis configuration file.
```
/usr/local/etc/redis.conf
```

Uninstall Redis and its files.
```
brew uninstall redis
rm ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```

Get Redis package information.
```
brew info redis
```
Test if Redis server is running.
```
redis-cli ping
```

If it replies “PONG”, then it’s good to go!