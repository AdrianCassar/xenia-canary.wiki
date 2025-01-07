# Systemlink

Systemlink is work in progress, however several games are working see [Netplay Compatibility](https://github.com/AdrianCassar/xenia-canary/wiki/Netplay-Compatibility).

A list of Xbox 360 games that support systemlink can be found here [Teamxlink](https://teamxlink.co.uk/wiki/Supported_Games#Microsoft_Xbox_360).

Retail Xbox 360 systemlink have a [ping limit of 30s](https://teamxlink.co.uk/wiki/Xbox_360_game_ping_limit) therefore a higher ping may result in undefined behavior.

---

## Types of Systemlink

- **Systemlink via Server**

Due to the current implementation some parts of net-code is inaccurate and incomplete, this unfortunately causes some games on systemlink to become server dependent. This issue will hopefully be fixed in the future given more time to accurately implement these core net-code functions properly.

You can connect a private or public server with these games and use LAN/VPN for session discovery.

- **LAN Systemlink** (Completely offline)

Games that are not dependent on a server are fully operational offline, therefore are easier to setup and should work out of the box on LAN.

Systemlink games that have been tested and confirmed working without a server will be noted in the netplay compatibility page.

---

## Getting Started

If you want systemlink over the Internet you can use one of the following VPNs.

Virtual Network Software:
* [Radmin VPN](https://www.radmin-vpn.com/)
* [LogMeIn Hamachi](https://vpn.net/)
* [Lanemu P2P VPN](https://gitlab.com/Monsterovich/lanemu)

---

## Discovering systemlink sessions

Systemlink sessions are only discoverable on the same LAN network as host because the session will be broadcasted to each device.

Once you are connected to the same LAN network as host, all players must change the **Network Interface** to that of the VPN. If you're not using the same network interface you will fail to join the systemlink session.

If you're not using a VPN then ensure the network interface is that of the router such as Ethernet or WIFI.

## **Netplay->Network Mode->LAN/Systemlink** (Optional)

Systemlink network mode may improve stability for some games.

![image](https://github.com/user-attachments/assets/b2f1f0fe-c47d-4c19-9249-5d109cad76b4)

## **Netplay->Status**

Check the current selected network interface in netplay status.

![image](https://github.com/user-attachments/assets/3cccfdd8-37a0-40b2-b4e9-554bc02c5e6b)

The default network interface will need to be changed to the VPN.

## **Netplay->Network Interfaces->Radmin VPN**

Note you can only change the network interface while a game is not running.

![image](https://github.com/user-attachments/assets/2c375672-31a8-444d-a68a-e70a6431efd3)

## **Netplay->Status**

Check the netplay status once again and you should see the network interface has changed.

![image](https://github.com/user-attachments/assets/d6911b65-3aca-4672-a7a1-a96af89bf976)