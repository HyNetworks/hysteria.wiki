### Windows, Linux, macOS CLI

- Download pre-built binaries from https://github.com/tobyxdd/hysteria/releases
  - Linux builds are available as `hysteria-tun` (with tun support) and `hysteria` (without tun support). Builds 
    without tun support are statically linked and do not depend on glibc. **If you use a Linux distribution that 
    can't run `hysteria-tun` properly, try `hysteria` instead.**
  - Other platforms do not have glibc compatibility issues. The builds are all with tun support.
- Use Docker or Docker Compose: [Docker](Docker)
- Use our Arch Linux AUR: https://aur.archlinux.org/packages/hysteria/
- Use the server installation script: https://raw.githubusercontent.com/HyNetwork/hysteria/master/install_server.sh
- Build from source with `go build ./cmd`
- [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta)

### OpenWrt LuCI app

- [openwrt-passwall](https://github.com/xiaorouji/openwrt-passwall)

### Android

- [SagerNet](https://github.com/SagerNet/SagerNet) with [hysteria-plugin](https://github.com/SagerNet/SagerNet/releases/tag/hysteria-plugin-1.1.0)
- [Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid)

### iOS

- [Stash](https://apps.apple.com/app/stash/id1596063349)
- [Shadowrocket](https://apps.apple.com/us/app/shadowrocket/id932747118)