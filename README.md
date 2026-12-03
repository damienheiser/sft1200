<img src="assets/logo.svg" alt="" width="88" height="88">

# OpenWrt builder for the GL-SFT1200

This is a GitHub Actions template for building OpenWrt for the GL-SFT1200 router. It is based on [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt).

## Use it

1. Put your OpenWrt build configuration in `.config`.
2. Add package feeds in `diy-part1.sh`, and changes to default settings in `diy-part2.sh`.
3. Run the workflow from the Actions tab, then download the firmware from the run's artifacts.

## Licence

[MIT](LICENSE), copyright P3TERX.
