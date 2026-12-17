include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=amneziawg
PKG_VERSION:=3.1.20261113
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/amnezia-vpn/amneziawg-linux-kernel-module.git
PKG_SOURCE_VERSION:=63ed35de3d3f135b17e8eae0b84949e7700303be
PKG_MIRROR_HASH:=3172b12b3e61d6ff7853f81e57742f3dd8c4fd48c1bd097b7793003d2ac879c5

PKG_LICENSE:=GPL-2.0
PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16:=0

export KERNELDIR:=$(LINUX_DIR)

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/kernel-defaults.mk
include $(INCLUDE_DIR)/package-defaults.mk

define Build/Compile
	$(MAKE) $(KERNEL_MAKEOPTS) M="$(PKG_BUILD_DIR)/src" modules
endef

define KernelPackage/amneziawg
  SECTION:=kernel
  CATEGORY:=Kernel modules
  SUBMENU:=Network Support
  TITLE:=AmneziaWG 3.1 kernel module
  URL:=https://github.com/amnezia-vpn/amneziawg-linux-kernel-module
  DEPENDS:=+IPV6:kmod-udptunnel6 +kmod-udptunnel4
  FILES:=$(PKG_BUILD_DIR)/src/amneziawg.$(LINUX_KMOD_SUFFIX)
  AUTOLOAD:=$(call AutoProbe,amneziawg)
endef

define KernelPackage/amneziawg/description
  AmneziaWG 3.1 kernel module (WireGuard fork with DPI-resistant obfuscation).
endef

$(eval $(call KernelPackage,amneziawg))
