### Windows, Linux, macOS CLI

- Download pre-built binaries from https://github.com/tobyxdd/hysteria/releases
  - Linux builds are available as `hysteria-tun` (with tun support) and `hysteria` (without tun support). Builds 
    without tun support are statically linked and do not depend on glibc. **If you use a Linux distribution that 
    can't run `hysteria-tun` properly, try `hysteria` instead.**
  - Other platforms do not have glibc compatibility issues. The builds are all with tun support.
- Use Docker or Docker Compose: https://github.com/HyNetwork/hysteria/blob/master/Docker.md
- Use our Arch Linux AUR: https://aur.archlinux.org/packages/hysteria/
- Build from source with `go build ./cmd`

### OpenWrt LuCI app

- [openwrt-passwall](https://github.com/xiaorouji/openwrt-passwall)

### Android

- [SagerNet](https://github.com/SagerNet/SagerNet) with [hysteria-plugin](https://github.com/SagerNet/SagerNet/releases/tag/hysteria-plugin-0.9.3)

### iOS

- [Shadowrocket](https://apps.apple.com/us/app/shadowrocket/id932747118)