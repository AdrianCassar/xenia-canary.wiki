To connect to a **Xenia Web Server** you can either [privately host](https://github.com/AdrianCassar/Xenia-WebServices#xenia-web-services) it yourself locally or connect to a public server.

This [video guide](https://www.youtube.com/watch?v=NnjGLTQig3U) illustrates how to setup the config.

---

# Xbox Live

## API Address

The `api_address` must be changed from its default value to a online or locally hosted web server address.\
A placeholder address is used because pointing to a public server may change or become offline.

```toml
api_address = "https://xenia-netplay-2a0298c0e3f4.herokuapp.com"
```

## UPnP (Universal Plug and Play)

UPnP is disabled by default for security reasons, you must enable it to host sessions.
```toml
upnp = true
```

## API List

This setting stores the history of used `api_address` where each server is separated by a comma up to a maximum of **10** servers.

```toml
api_list = "https://xenia-netplay-2a0298c0e3f4.herokuapp.com/, 192.168.0.1:36000/"
```

## Friends List

This setting stores a list of friend XUIDs. If the XUID is in use you can discover and join friend sessions if the game supports it.

```toml
friends_xuids = "0009XXXXXXXXXXXX, 0009XXXXXXXXXXXX"
```

##