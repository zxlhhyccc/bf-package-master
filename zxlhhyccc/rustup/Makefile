# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2025 openwrt.org

include $(TOPDIR)/rules.mk

PKG_NAME:=rustup
PKG_VERSION:=1.29.4
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/rust-lang/rustup/tar.gz/$(PKG_VERSION)?
PKG_HASH:=8a0b6c3eba8712fc93e94f451c6c468e8d3af0422706d8c62e13d0c5dcfa558c

HOST_BUILD_DIR:=$(BUILD_DIR)/host/$(PKG_NAME)-$(PKG_VERSION)

PKG_MAINTAINER:=Zxl hhyccc <zxlhhy@gmail.com>
PKG_LICENSE:=Apache-2.0 OR MIT
PKG_LICENSE_FILES:=LICENSE-MIT LICENSE-APACHE

HOST_BUILD_PARALLEL:=1
PKG_HOST_ONLY:=1

ifneq ($(wildcard $(INCLUDE_DIR)/rust-host-build.mk),)
  RUST_MK_DIR:=$(INCLUDE_DIR)
else
  RUST_MK_DIR:=$(TOPDIR)/feeds/packages/lang/rust
  PKG_BUILD_DEPENDS+=rust/host
endif

include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/package.mk
include $(RUST_MK_DIR)/rust-host-build.mk

RUST_HOST_FEATURES := reqwest-native-tls,vendored-openssl

RUSTLS_UNSUPPORTED_ARCHS := \
	powerpc64 \
	powerpc64le \
	mips \
	mipsel \
	mips64 \
	mips64el \
	loongarch64

ifeq ($(filter $(RUSTLS_UNSUPPORTED_ARCHS),$(HOST_ARCH)),)
  RUST_HOST_FEATURES := $(RUST_HOST_FEATURES),reqwest-rustls-tls
endif

define Package/rustup
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Rust Toolchain
  TITLE:=The Rust toolchain installer (host only)
  URL:=https://github.com/rust-lang/rustup
  DEPENDS:=$(RUST_ARCH_DEPENDS)
endef

define Package/rustup/description
 Rustup is the recommended tool to install the Rust programming language.
 This package only provides a host build tool for OpenWrt build system.
endef

ifneq ($(wildcard $(INCLUDE_DIR)/rust-package.mk),)
  CARGO_HOST_ARGS:=--locked
endif

define Host/Compile
	$(call Host/Compile/Cargo,,--no-default-features)
endef

define Host/Uninstall
endef

$(eval $(call RustBinHostBuild))

define Host/Install
	$(INSTALL_DIR) $(STAGING_DIR_HOSTPKG)/bin
	$(INSTALL_BIN) \
		$(HOST_INSTALL_DIR)/bin/rustup-init \
		$(STAGING_DIR_HOSTPKG)/bin/rustup
endef

define Host/Clean
	rm -f $(STAGING_DIR_HOSTPKG)/bin/rustup
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,rustup))
