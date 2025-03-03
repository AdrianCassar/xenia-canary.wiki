<p align="center">
        <img alt="Network Diagram" src="https://signal.avg.com/hs-fs/hubfs/Blog_Content/Avg/Signal/AVG%20Signal%20Images/what_is_upnp_and_is_it_safe_signal/UPnP-01.png?width=500&name=UPnP-01.png" />
</p>

## Enabling UPnP

UPnP is disabled by default for security reasons, you must enable it to host sessions. If you're locally hosting the server for systemlink or LAN UPnP is not required.
```toml
upnp = true
```

## Checking if UPnP is working

Go to `Netplay->Status`.

**0** is the UPnP error code this means UPnP is working. If a different error code is displayed check the [error code summary](https://upnp.org/specs/gw/UPnP-gw-WANIPConnection-v2-Service.pdf#page=62) to understand what's causing it to fail.

![image](https://github.com/AdrianCassar/xenia-canary/assets/78108584/725c75ac-1dcc-47ba-82a1-ad617c697995)



## What is Port Forwarding?
Video: [What The Heck Is Port Forwarding?](https://www.youtube.com/watch?v=WOZQppVNGvA)

## What is Universal Plug and Play (UPnP)?
[Universal Plug and Play (UPnP)](https://www.techtarget.com/whatis/definition/Universal-Plug-and-Play-UPnP) - TechTarget

## UPnP Specification:
[Internet Gateway Device (IGD) V 2.0](https://openconnectivity.org/developer/specifications/upnp-resources/upnp/internet-gateway-device-igd-v-2-0/)

## UPnP WANIPConnection:
[UPnP WANIPConnection v2 Service.pdf](https://upnp.org/specs/gw/UPnP-gw-WANIPConnection-v2-Service.pdf)

[Error Code Summary](https://upnp.org/specs/gw/UPnP-gw-WANIPConnection-v2-Service.pdf#page=62) - Page 62

---

## MiniUPnPc return codes :

* `UPNPCOMMAND_SUCCESS` **(0)**
* `UPNPCOMMAND_UNKNOWN_ERROR` **(-1)**
* `UPNPCOMMAND_INVALID_ARGS` **(-2)**
* `UPNPCOMMAND_HTTP_ERROR` **(-3)**
* `UPNPCOMMAND_INVALID_RESPONSE` **(-4)**
* `UPNPCOMMAND_MEM_ALLOC_ERROR` **(-5)**

---

**Common Xbox 360 Ports:**
* 1000
* 1001
* 1002
* 1004