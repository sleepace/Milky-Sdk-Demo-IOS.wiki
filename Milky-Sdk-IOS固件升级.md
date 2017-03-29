* [前置条件](#前置条件)
* [接口](#接口)
* [参数解释](#参数解释)
* [Demo部分代码供参考](#demo部分代码供参考)

***

Demo的示例

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_04.png)

***

### 前置条件
* 连接设备
* 登录设备

### 接口
MilkyBleHelper.h
```objc
/**
 *  固件升级
 *
 *  @param version 当前设备版本
 *  @param crcDes  升级信息crcdes值
 *  @param crcBin  升级信息crcBin值
 *  @param package 升级包
 *  @param progress 升级进度
 *  @param completion 升级完成与否回调
 */
- (void)upgradeDeviceWithVersion:(NSString *)version
                          crcDes:(long)crcDes
                          crcBin:(long)crcBin
                  upgradePackage:(NSData *)package
                        Progress:(void (^)(NSInteger currentCount, NSInteger total))progress
                      completion:(void (^)(BOOL fishish))completion;
```

### 参数解释
| 参数 | 说明 |
| --- | --- |
| version   |  当前设备固件版本  需要调用NewBleServiceInterface.newBleGetDeviceVersionWithSuccess获取  |
|  crcDes         |  由Sleepace提供，升级相关信息          |
|  crcBin         |  由Sleepace提供，升级相关信息          |
|  package         |  由Sleepace提供，升级包，Demo内置了一个V1.69的升级包   |

### Demo部分代码供参考
ShowFuctionViewController.m
```objc
///start upgrade device
- (IBAction)startUpgradeDevice:(id)sender
{
    NSString *filepath=[[NSBundle mainBundle] pathForResource:@"B501_20161223.1.69_32Hz_Knock&Shake_Org_Log_Beta" ofType:@"des"];
    NSData *package=[NSData dataWithContentsOfFile:filepath];
    
    long crcDes=1113535353;
    long crcBin=2763936600;
    
    [NewBleServiceInterface newBleGetDeviceVersionWithSuccess:^(NSString *version) {
        
        [SLPMilkyBleHelper upgradeDeviceWithVersion:version crcDes:crcDes crcBin:crcBin upgradePackage:package Progress:^(NSInteger currentCount, NSInteger total) {
            // 显示升级进度
            self.upgrdeProgressLabel.text=[NSString stringWithFormat:@"%.2f%%",100.0*currentCount/(CGFloat)total];
        } completion:^(BOOL fishish) {
            self.upgrdeProgressLabel.text=@"Upgrade Done";
        }];
        
    } failure:^{
        self.getDeviceVersionResultLabel.text = @"获取失败";
    }];
}
```