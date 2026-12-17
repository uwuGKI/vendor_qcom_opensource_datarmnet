KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../dataipa/*Module.symvers) $(wildcard $(obj)/../platform-drivers/*Module.symvers)
export CONFIG_ARCH_KALAMA := y
PD_ROOT := $(abspath $(src)/../platform-drivers)
# SPDX-License-Identifier: GPL-2.0
LINUXINCLUDE := -I$(PD_ROOT)/include/conn_compat/override_inc -I$(PD_ROOT)/include/conn_compat/override_inc/uapi -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
K618_COMMON_FLAGS := -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -include $(PD_ROOT)/include/conn_compat/conn_mm_compat.h \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(PD_ROOT)/include/conn_compat/internal_inc \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers 
ccflags-y += $(K618_COMMON_FLAGS)
subdir-ccflags-y += $(K618_COMMON_FLAGS)

ifneq (, $(filter y, $(CONFIG_ARCH_LAHAINA) $(CONFIG_ARCH_WAIPIO) $(CONFIG_ARCH_KALAMA) $(CONFIG_ARCH_CROW) $(CONFIG_ARCH_MONACO) $(CONFIG_ARCH_TRINKET)))
ccflags-y	+= -DRMNET_LA_PLATFORM
endif

ifeq ($(CONFIG_ARCH_KHAJE), y)
  ifeq ($(MSM_ARCH), bengal)
    ccflags-y       += -DRMNET_LA_PLATFORM
  endif
endif

ifeq ($(CONFIG_ARCH_SDXNIGHTJAR), y)
ccflags-y	+= -DRMNET_TRACE_INCLUDE_LE
endif

obj-m += rmnet_core.o

#core sources
rmnet_core-y := \
	rmnet_config.o \
	rmnet_handlers.o \
	rmnet_descriptor.o \
	rmnet_genl.o \
	rmnet_map_command.o \
	rmnet_map_data.o \
	rmnet_module.o \
	rmnet_vnd.o

rmnet_core-y += \
	rmnet_ll.o \
	rmnet_ll_ipa.o

#DFC sources
rmnet_core-y += \
	qmi_rmnet.o \
	wda_qmi.o \
	dfc_qmi.o \
	dfc_qmap.o \
	rmnet_qmap.o \
	rmnet_ll_qmap.o

ifneq (, $(filter y, $(CONFIG_ARCH_LAHAINA) $(CONFIG_ARCH_WAIPIO) $(CONFIG_ARCH_KALAMA) $(CONFIG_ARCH_CROW) $(CONFIG_ARCH_MONACO) $(CONFIG_ARCH_TRINKET)))
obj-m += rmnet_ctl.o
rmnet_ctl-y := \
	rmnet_ctl_client.o \
	rmnet_ctl_ipa.o
endif

ifeq ($(CONFIG_ARCH_KHAJE), y)
  ifeq ($(MSM_ARCH), bengal)
    obj-m += rmnet_ctl.o
    rmnet_ctl-y := \
        rmnet_ctl_client.o \
        rmnet_ctl_ipa.o
  endif
endif
