# ============================================================================
#  dkjson —— Lua 的 JSON 编解码模块（纯 Lua 实现，无外部依赖）
#  为 luci-app-passwall2 提供运行时依赖（上游 feeds 未收录，故随仓库内置）
#  上游：https://dkolf.de/dkjson-lua/  (v2.11, MIT/X11)
# ============================================================================

include $(TOPDIR)/rules.mk

PKG_NAME:=dkjson
PKG_VERSION:=2.11
PKG_RELEASE:=1

PKG_MAINTAINER:=AutoBuild-ImmortalWrt
PKG_LICENSE:=MIT/X11
PKG_LICENSE_FILES:=files/dkjson.lua

include $(INCLUDE_DIR)/package.mk

define Package/dkjson
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Lua
  TITLE:=David Kolf's JSON module for Lua
  URL:=https://dkolf.de/dkjson-lua/
  DEPENDS:=+lua
  PKGARCH:=all
endef

define Package/dkjson/description
  dkjson is a module for encoding and decoding JSON data. It supports
  UTF-8 and is written in Lua without any dependencies (LPeg optional).
  Vendored in-tree because no ImmortalWrt/OpenWrt feed provides it,
  while luci-app-passwall2 hard-depends on it.
endef

# 纯 Lua 包：源码在 files/ 内，无需下载，也没有编译步骤
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/dkjson/install
	$(INSTALL_DIR) $(1)/usr/lib/lua
	$(INSTALL_DATA) $(CURDIR)/files/dkjson.lua $(1)/usr/lib/lua/
endef

$(eval $(call BuildPackage,dkjson))
