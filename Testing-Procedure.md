This environment is most reliable in discovering working games either through Xbox Live or Systemlink. I would recommend checking the compatibility list of [Xenia](https://github.com/xenia-project/game-compatibility/issues) and [Xenia Canary](https://github.com/xenia-canary/game-compatibility/issues) before testing a game.

A separate PC or virtual machine (VM) is recommended because running two instances simultaneously on the same system will attempt to open the same ports. In addition, running the same game will increase the chances of Xenia crashing. Furthermore, the client and host should have different IPs.

When a game is working in this environment it's classified as locally working. You will then test the game on a public server.

1. Use a separate PC or VM that supports [GPU passthrough](https://www.virtualizor.com/docs/professional-features/gpu-passthrough/) such as [Hyper-V](https://techcommunity.microsoft.com/t5/educator-developer-blog/step-by-step-enabling-hyper-v-for-use-on-windows-11/ba-p/3745905).
2. Host [Xenia Web Services](https://github.com/AdrianCassar/Xenia-WebServices) locally.
3. Setup [Radmin VPN](https://www.radmin-vpn.com/) between the PC or VM.
4. (Optional) Disable virtual ethernet adapters that may interfere with systemlink broadcasting.