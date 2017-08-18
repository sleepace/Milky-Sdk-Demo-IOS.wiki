### 集成
1. 下载Milky-Sdk-Demo-IOS
2. 将Milky-Sdk-Demo-IOS里的MilkyBluetooth.framework拖拽到你的工程
3. 在Link Binary With Libraries添加 MobileCoreService.framework, SystemConfiguration.framework,libc++.tbd

效果如下：

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_dot_integrate_03.png)

4. 配置Other Linker Flags = -all_load

效果如下：

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_integrate_02.png)
