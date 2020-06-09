1 首先创建目录结构为：  
  openwrt/package/helloworld  
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── Makefile  
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; └── src  
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── helloworld.c  
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; └── Makefile  
2 写helloworld.c内容:
```
#include <stdio.h>
int main()
{
    printf(“hello world\n”);
    return 0;
}
```
3 写helloworld/src/Makefile内容：
```
helloworld: helloworld.o
	$(CC) $(LDFLAGS) helloworld.o -o helloworld
helloworld.o: helloworld.c
	$(CC) $(CFLAGS) -c helloworld.c

clean:
	rm *.o helloworld
```
执行./helloworld,正常运行  
hello world  
4 写helloworld/Makefile内容：
```
include $(TOPDIR)/rules.mk

PKG_NAME:=helloworld
PKG_RELEASE:=1

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk


define Package/helloworld
	SECTION:=utils
	CATEGORY:=Utilities
	TITLE:=Helloworld
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Package/helloworld/install
	$(INSTALL_DIR) $(1)/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/helloworld $(1)/bin/
endef

$(eval $(call BuildPackage,helloworld))
```
注意：Makefile中的tab键和空格不能混用。

5 编译：
```
make menuconfig 
# 把Utilities里的helloworld要么打M, 要么打*
make package/helloworld/compile
ls bin/ar71xx/packages/base/helloworld*.ipk

### 然后部署
scp bin/ar71xx/packages/base/helloworld*.ipk root@192.168.1.1:/tmp/
opkg install helloworld*.ipk
```