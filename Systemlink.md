# Systemlink

Systemlink is work in progress, however several games are working see [Netplay Compatibility](https://github.com/AdrianCassar/xenia-canary/wiki/Netplay-Compatibility).

A list of Xbox 360 games that support systemlink can be found here [Teamxlink](https://teamxlink.co.uk/wiki/Supported_Games#Microsoft_Xbox_360).

Retail Xbox 360 systemlink have a [ping limit of 30s](https://teamxlink.co.uk/wiki/Xbox_360_game_ping_limit) therefore a higher ping may result in undefined behavior.

---

## Types of Systemlink

- **Systemlink over Xbox Live**

Xbox Live requires a server to operate, therefore games that use systemlink over Xbox Live will need a server too.

If you want to use a public server for systemlink over Xbox Live then obviously you must [port forward](https://github.com/AdrianCassar/xenia-canary/wiki/UPnP-&-Port-Forwarding) and use a VPN for session discovery.

- **LAN Systemlink** (Completely offline)

Games that do not use systemlink over Xbox Live are fully operational offline, therefore is a lot easier to setup.

Systemlink games that have been tested and confirmed working without a server will be noted in the netplay compatibility page.

---

## Getting Started

If you want systemlink over the Internet you can use one of the following VPNs.

Virtual Network Software:
* [Radmin VPN](https://www.radmin-vpn.com/)
* [LogMeIn Hamachi](https://vpn.net/)
* [Lanemu P2P VPN](https://gitlab.com/Monsterovich/lanemu)

---

## Discovering systemlink sessions with VPN

Systemlink sessions are only discoverable on the same LAN network as host because the session will be broadcasted to each device.

Once you are connected to the same LAN network as host, all players you must change the **Network Interface** to that of the VPN. If you're not using the same network interface you will fail to join the systemlink session.

If you're not using a VPN then ensure the network interface is that of the router such as Ethernet or WIFI.

## **Netplay->Status**

Check the current selected network interface in netplay status.

![image](https://github.com/AdrianCassar/xenia-canary/assets/78108584/b0caa5c9-979e-4544-bbf3-0f8138236a4a)

The default network interface will need to be changed to the VPN.

## **Netplay->Network Interfaces->Radmin VPN**

Note you can only change the network interface while a game is not running.

![image](https://github.com/AdrianCassar/xenia-canary/assets/78108584/5a2150ca-1dbd-42f3-ab87-e18e375444c7)

## **Netplay->Status**

Check the netplay status once again and you should see the network interface has changed.

![image](https://github.com/AdrianCassar/xenia-canary/assets/78108584/2bd184f1-a5ae-4f63-bad2-cd73cc16a465)