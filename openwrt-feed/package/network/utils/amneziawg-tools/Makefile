include $(TOPDIR)/rules.mk

PKG_NAME:=amneziawg-tools
PKG_VERSION:=3.1.20260812
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/amnezia-vpn/amneziawg-tools.git
PKG_SOURCE_VERSION:=ee0f0a9aa34ff0a0da4b3433b9512781cfe02843
PKG_MIRROR_HASH:=733cd5db6e1c715027ab55a5fbfd10a80159684c37e5e1babf48379c6445423d

PKG_LICENSE:=GPL-2.0
PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16:=0

include $(INCLUDE_DIR)/package.mk

MAKE_PATH:=src
MAKE_VARS += PLATFORM=linux

define Package/amneziawg-tools
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=VPN
  TITLE:=AmneziaWG 3.1 userspace control program (awg)
  URL:=https://github.com/amnezia-vpn/amneziawg-tools
  DEPENDS:=+libmnl +ip
endef

define Package/amneziawg-tools/description
  AmneziaWG userspace control tool (awg) for configuring kernel AmneziaWG interfaces.
endef

define Package/amneziawg-tools/install
	$(INSTALL_DIR) $(1)/usr/bin/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/wg $(1)/usr/bin/awg
endef

$(eval $(call BuildPackage,amneziawg-tools))
