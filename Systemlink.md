# Systemlink

A list of Xbox 360 games that support Systemlink can be found here [Teamxlink](https://teamxlink.co.uk/wiki/Supported_Games#Microsoft_Xbox_360).

Retail Xbox 360 Systemlink have a [ping limit of 30s](https://teamxlink.co.uk/wiki/Xbox_360_game_ping_limit) therefore a higher ping may result in undefined behavior.

---

## Types of Systemlink

### Systemlink via Server
 
Due to the current implementation some parts of net-code is inaccurate and incomplete, this unfortunately causes some games on Systemlink to become server dependent. This issue will hopefully be fixed in the future given more time to accurately implement these core net-code functions properly.

### Normal Systemlink

Systemlink games are confirmed working without a server will be noted in the [netplay compatibility list](https://xenia-netplay-2a0298c0e3f4.herokuapp.com/compatibility.html). These games should work out of the box in a LAN environment.

---

## Getting Started

Systemlink sessions are only discoverable on the same LAN network as host because the session will be broadcasted on the network.

You can change the network interface in `Netplay->Settings->Network Interface`. Note you cannot hotswap the network interface while a game is running.

If you want Systemlink over the Internet you can use one of the following VPNs.

Virtual Network Software:
* [Radmin VPN](https://www.radmin-vpn.com/) (Recommended)
* [LogMeIn Hamachi](https://vpn.net/)
* [Lanemu P2P VPN](https://gitlab.com/Monsterovich/lanemu)

### Systemlink via Local Network

If you're not using a VPN then ensure the network interface is that of the router such as Ethernet or WIFI.

### Systemlink via VPN

Change the network interface to the VPN you're using for example Radmin VPN.