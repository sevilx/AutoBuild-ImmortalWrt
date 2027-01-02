# ============================================================================
#  lyaml —— libYAML 的 Lua 绑定（yaml.so C 模块 + lyaml Lua 层）
#  为 luci-app-passwall2 提供运行时依赖（上游 feeds 未收录，故随仓库内置）
#
#  上游：https://github.com/gvvaughan/lyaml (v6.2.10, MIT)
#  兼容 Lua 5.1-5.5，链接系统 libyaml（feeds 提供的 libyaml 包）
# ============================================================================

include $(TOPDIR)/rules.mk

PKG_NAME:=lyaml
PKG_VERSION:=6.2.10
PKG_RELEASE:=1

PKG_MAINTAINER:=AutoBuild-ImmortalWrt
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/lyaml
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Lua
  TITLE:=libYAML binding for Lua
  URL:=https://github.com/gvvaughan/lyaml
  DEPENDS:=+libyaml +lua
endef

define Package/lyaml/description
  Lua bindings for libYAML: the "yaml" C module plus the pure-Lua "lyaml"
  layer (load / dump / null). Vendored in-tree because no ImmortalWrt /
  OpenWrt feed provides it, while luci-app-passwall2 hard-depends on it.
endef

# 源码在 ./src/ 内：5 个 C 文件（绑定 + libyaml 薄封装）和 4 个 Lua 文件
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

# Lua C 模块不链接 liblua（符号由宿主解释器提供），只链接 libyaml
define Build/Compile
	$(TARGET_CC) $(TARGET_CFLAGS) -fPIC -shared \
		-DVERSION=\"$(PKG_VERSION)\" \
		-o $(PKG_BUILD_DIR)/yaml.so \
		$(PKG_BUILD_DIR)/yaml.c \
		$(PKG_BUILD_DIR)/parser.c \
		$(PKG_BUILD_DIR)/emitter.c \
		$(PKG_BUILD_DIR)/scanner.c \
		$(TARGET_LDFLAGS) -lyaml
endef

define Package/lyaml/install
	$(INSTALL_DIR) $(1)/usr/lib/lua
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/yaml.so $(1)/usr/lib/lua/
	$(INSTALL_DIR) $(1)/usr/lib/lua/lyaml
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/init.lua $(1)/usr/lib/lua/lyaml/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/explicit.lua $(1)/usr/lib/lua/lyaml/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/functional.lua $(1)/usr/lib/lua/lyaml/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/implicit.lua $(1)/usr/lib/lua/lyaml/
endef

$(eval $(call BuildPackage,lyaml))
