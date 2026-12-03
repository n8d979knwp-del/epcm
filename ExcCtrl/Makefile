ARCHS = arm64 arm64e
TARGET = iphone:clang:latest:10.0

include $(THEOS)/makefiles/common.mk

LIBRARY_NAME = ExcCtrl
ExcCtrl_FILES = ExcCtrl.xm
ExcCtrl_CFLAGS = -fobjc-arc -w -O2
ExcCtrl_FRAMEWORKS = UIKit Foundation CoreGraphics
ExcCtrl_LDFLAGS = -undefined dynamic_lookup
ExcCtrl_INSTALL_PATH = /usr/lib

include $(THEOS_MAKE_PATH)/library.mk
