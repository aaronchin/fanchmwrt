#
# MT7916 EEPROM/calibration blob for the NSY G68-PLUS.
#
# The board's MT7916 has no on-board EEPROM, so mt76 needs this file at
# /lib/firmware/mediatek/mt7916_eeprom.bin or the driver probe fails
# (Direct firmware load ... mt7916_eeprom.bin failed with error -2).
#

include $(TOPDIR)/rules.mk

PKG_NAME:=mt7916-eeprom-nsy-g68
PKG_VERSION:=1.0
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/mt7916-eeprom-nsy-g68
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=MT7916 EEPROM for NSY G68-PLUS
  DEPENDS:=+kmod-mt7915e
endef

define Package/mt7916-eeprom-nsy-g68/description
  Board-specific MT7916 EEPROM/calibration data for the NSY G68-PLUS router.
endef

define Build/Compile
endef

define Package/mt7916-eeprom-nsy-g68/install
	$(INSTALL_DIR) $(1)/lib/firmware/mediatek
	$(INSTALL_DATA) ./files/mediatek/mt7916_eeprom.bin $(1)/lib/firmware/mediatek/mt7916_eeprom.bin
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/99-mt7916-mac $(1)/etc/uci-defaults/99-mt7916-mac
endef

$(eval $(call BuildPackage,mt7916-eeprom-nsy-g68))
