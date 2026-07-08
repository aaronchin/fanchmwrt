# FanchmWrt for NSY G68-PLUS (RK3568)

NSY G68-PLUS AX3000 路由器（Rockchip RK3568）的 fanchmwrt 編譯與刷機說明。
基於 mainline OpenWrt（kernel 6.12），已於實機驗證：eMMC 開機、fwx 防火牆、
DSA switch、雙頻 WiFi 全數正常。

## 硬體支援

| 元件 | 說明 |
|------|------|
| SoC | Rockchip RK3568 |
| 網口 | RTL8365MB switch（DSA 驅動）→ `lan1`-`lan4` + `wan`，CPU 走 gmac0 RGMII |
| WiFi | MT7916 雙頻（PCIe，pcie2x1 / combphy2），`kmod-mt7915e` |
| 儲存 | eMMC 開機 |
| U-Boot | 復用 NanoPi R5C（eMMC-capable，含 MMC_SDHCI） |

> gmac1 SGMII（switch 第二 CPU 口）在 mainline 6.12 無 XPCS 支援，已停用。
> switch 單 CPU 口運作，功能完整。

## 一、本機編譯（建議 Ubuntu 22.04+）

```bash
cd <repo>
git checkout add-nsy-g68-plus            # 含 g68 支援的分支

# 1) feeds（首次，或更新套件時）
./scripts/feeds update -a
./scripts/feeds install -a

# 2) 套用 g68 config seed
cp configs/rockchip-armv8-nsy-g68-plus.config .config
make defconfig

# 3) 編譯（首次 3-5 小時；之後增量很快）
make download -j8
make -j"$(nproc)"                        # 失敗時改 make -j1 V=s 看錯誤
```

產物：
```
bin/targets/rockchip/armv8/openwrt-rockchip-armv8-nsy_g68-plus-squashfs-sysupgrade.img.gz
```

## 二、GitHub Actions 雲編譯

1. 把分支 push 到 GitHub（含 `.github/workflows/build-nsy-g68-plus.yml`）。
2. Actions 分頁 → **Build NSY G68-PLUS** → *Run workflow*。
3. 編好的 image 會發到 Release。

## 三、刷機（此機無 SD 卡槽，直接寫 eMMC）

RK3568 BootROM 從 user 區 sector 64 載 idbloader，OpenWrt image 也寫在該處，
所以 `dd` 整顆 image 到 `/dev/mmcblk0` 即可換掉 bootloader。

```bash
# 本機把 image 串流灌進實機 eMMC（不落地實機磁碟）
zcat openwrt-rockchip-armv8-nsy_g68-plus-squashfs-sysupgrade.img.gz | \
  ssh root@192.168.1.1 "dd of=/dev/mmcblk0 bs=1M conv=fsync; sync"
ssh root@192.168.1.1 reboot -f
```

- 預設 IP `192.168.1.1`。
- **救援**：刷壞可進 maskrom + `rkdeveloptool` 重刷（maskrom 刷不死）。
- 刷機為破壞性，覆蓋原系統；重要資料先備份。

## 四、客製化

改套件 / 設定：編輯 `configs/rockchip-armv8-nsy-g68-plus.config` 後
`make defconfig && make -j"$(nproc)"`；或 `make menuconfig` 互動選
（Target System = `Rockchip`，Subtarget = `armv8`，Target Profile = `NSY G68-PLUS`）。

增量重編：
```bash
make target/linux/clean                  # 改過 DTS 後
make -j"$(nproc)"
# 只重編單一套件：
make package/fcm/mt7916-eeprom-nsy-g68/{clean,compile}
```

## 五、本移植涉及的檔案

| 檔案 | 作用 |
|------|------|
| `target/linux/rockchip/image/armv8.mk` | `Device/nsy_g68-plus` 配方 |
| `target/linux/rockchip/files-6.12/arch/arm64/boot/dts/rockchip/rk3568-nsy-g68-plus.dts` | kernel 裝置樹 |
| `target/linux/rockchip/armv8/base-files/etc/board.d/02_network` | lan/wan + 每機 MAC |
| `package/boot/uboot-rockchip/Makefile` | 綁 R5C U-Boot |
| `package/fcm/mt7916-eeprom-nsy-g68/` | MT7916 EEPROM + 每機 WiFi MAC |
| `configs/rockchip-armv8-nsy-g68-plus.config` | 編譯 config seed |
| `.github/workflows/build-nsy-g68-plus.yml` | 雲編譯 |

> WiFi MAC：MT7916 卡無板載 EEPROM，firmware 內附校準檔並在首次開機由
> `/etc/uci-defaults/99-mt7916-mac` 依 eMMC CID 改寫成每機唯一 MAC。

## 已知問題（非致命）

- **PMIC rk809 IRQ**：mainline 6.12 在此板 `add irq_chip -ENXIO`，故無硬體
  RTC、rk809 自身 regulators 未註冊（U-Boot 維持 always-on，系統穩定）。
  時間由 NTP 處理；路由功能完整。根治需實機 i2c 訊號除錯。
- **vdd_cpu DVFS** 略過：CPU 跑開機預設頻率（未做動態調頻）。
