# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2017-2020 Yousong Zhou <yszhou4tech@gmail.com>
# Copyright (C) 2021-2023 ImmortalWrt.org

include $(TOPDIR)/rules.mk

PKG_NAME:=smartdns-rs
PKG_VERSION:=0.13.1
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/mokeyish/smartdns-rs.git
PKG_SOURCE_VERSION:=2ff10f0d5e47ad5d534eeb12531db632bb5e12b0
PKG_MIRROR_HASH:=d5860debb499e4a276fac8ae352609338e087c445501f9aa3945bf08f36f0b39

PKG_CONFIG_DEPENDS:= \
	CONFIG_SMARTDNS-RS_COMPRESS_UPX

PKG_MAINTAINER:=Zxlhhyccc <zxlhhy@gmail.com>
PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1

ifneq ($(wildcard $(INCLUDE_DIR)/rust-package.mk),)
  RUST_MK_DIR:=$(INCLUDE_DIR)
  RUST_MK_DEPENDS=RUST_PKG_DEPENDS
else
  RUST_MK_DIR:=$(TOPDIR)/feeds/packages/lang/rust
  PKG_BUILD_DEPENDS+=rust/host
  RUST_MK_DEPENDS:=$(filter-out @!USE_RUST_TOOLCHAIN,$(RUST_ARCH_DEPENDS))
endif

RUST_PKG:=smartdns

include $(INCLUDE_DIR)/package.mk
include $(RUST_MK_DIR)/rust-package.mk

define Package/smartdns-rs
    SECTION:=net
    CATEGORY:=Network
    SUBMENU:=Web Servers/Proxies
    TITLE:=smartdns-rust server
    URL:=https://github.com/mokeyish/smartdns-rs.git
    DEPENDS:=$$($(RUST_MK_DEPENDS))
endef

define Package/smartdns-rs/description
  A cross platform local DNS server (Dnsmasq like) written in rust to obtain the fastest website IP for the best Internet experience, supports DoT, DoH.
endef

define Package/smartdns-rs/config
    config SMARTDNS-RS_COMPRESS_UPX
      bool "Compress executable files with UPX"
      depends on !mips64
      default n
endef

define Package/smartdns-rs/conffiles
/etc/config/smartdns
/etc/smartdns/custom.conf
endef

define Build/Compile
	#$(call Build/Compile/Cargo,, smartdns)
	$(call Build/Compile/Cargo)
ifneq ($(CONFIG_SMARTDNS-RS_COMPRESS_UPX),)
	#$(STAGING_DIR_HOST)/bin/upx --lzma --best $(PKG_BUILD_DIR)/target/$(RUSTC_TARGET_ARCH)/stripped/smartdns
	$(STAGING_DIR_HOST)/bin/upx --lzma --best $(PKG_INSTALL_DIR)/bin/smartdns
  endif
endef

define Package/smartdns-rs/install
	$(INSTALL_DIR) $(1)/usr/sbin
	#$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTC_TARGET_ARCH)/stripped/smartdns $(1)/usr/sbin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/smartdns $(1)/usr/sbin/

	$(INSTALL_DIR) $(1)/etc/init.d $(1)/etc/smartdns $(1)/etc/config
	#$(INSTALL_BIN) $(CURDIR)/conf/smartdns.init $(1)/etc/init.d/smartdns
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/contrib/openwrt/conf/smartdns.init $(1)/etc/init.d/smartdns
	$(INSTALL_CONF) $(CURDIR)/conf/custom.conf $(1)/etc/smartdns/custom.conf
	$(INSTALL_CONF) $(CURDIR)/conf/smartdns.conf $(1)/etc/config/smartdns
endef

$(eval $(call BuildPackage,smartdns-rs))
