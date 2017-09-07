* [介绍](#介绍)
* [MilkyHistoryDataModel.h](#milkyhistorydatamodelh)


## 介绍
MilkyBluetooth.framework 包含:
* 数据module（MilkyHistoryDataModel.h）
* 蓝牙扫描连接的工具（MilkyBleManager.h）
* 蓝牙及升级接口（MilkyBleHelper.h）
* 操作Milky的工具（NewBleServiceInterface.h）


![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/milky_sdk_ios_03.png)

## MilkyHistoryDataModel.h
SDK能提供的数据都在这个文件里，详细说明如下

| 字段  | 类型  | 说明 | 备注 |
|---|---|---|---|
| originFeatureValue0Array | int数组  | 原始数据,状态0(一分钟一个数据) | |
| originFeatureValue1Array  |  int数组 | 原始数据,状态1(一分钟一个数据) | |
| originTagArray | int数组  | 原始数据-tag | |
| SleepCurveArray |  float数组 | 睡眠状态曲线<br>具体参考[如何画睡眠周期曲线](https://github.com/sleepace/Doc/wiki/%E5%A6%82%E4%BD%95%E7%94%BB%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF#sleepcycle_plot%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF) | 用于绘制图表 |
| sleepCurveStatusArray |  float数组 | 睡眠曲线中的各类状态<br>具体参考[如何画曲线状态标识](https://github.com/sleepace/Doc/wiki/%E5%A6%82%E4%BD%95%E7%94%BB%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF#sleepflag_array%E6%9B%B2%E7%BA%BF%E7%8A%B6%E6%80%81%E6%A0%87%E8%AF%86) | 用于绘制图表|
| score  | int  |  睡眠分数 | |
| startTime  |  long | 开始睡的Unix时间戳(timeIntervalSince1970)  | |
| timezone  | int  |  时区([NSTimeZone systemTimeZone] secondsFromGMT]) | |
| date  | String  |  开始睡觉的日期 <br> Sleepace定义：<br> 睡眠时间的小时（根据startTime）< 6AM，此段睡眠数据属于昨天<br>例如：<br>2017-07-03 01:00:00, date="2017-07-02" <br> 2017-07-03 05:00:00, date="2017-07-03" | |
| duration  |  int |  睡眠总时长(分钟) | |
| recordCount  |  int |  总记录数(分钟) | |
| stopMode  |  int |  结束方式<br>0: 正常结束<br>1: 自动结束<br>2: 强制结束(如:关机)<br>3: 错误结束(如:供电不足、系统异常) | | light | int | 浅睡眠时长(分钟) |  |
| rem | int | 中睡眠时长(分钟) |  |
| deep | int | 深睡眠时长(分钟) |  |
| wake | int | 清醒时长(分钟) |  |
| MdDeepSleepPerc | int | 深睡眠百分比 |  |
| MdRemSleepPerc | int | 中睡百分比 |  |
| MdLightSleepPerc | int | 浅睡百分比 |  |
| MdWakeSleepPerc | int | 清醒百分比 |  |
| MdWakeUpTime | int | 起床前的那段清醒时间(分钟) |  |
| wake_times | int | 清醒次数 |  |
| asleepTime | int | 入睡所花时间 | |
| SleepEfficient | int | 睡眠效率（有效睡眠时长所占的百分比） | |
| bodyMoveLevel | int | 体动等级(-2:极少:监测失败；-1:过少:信息丢失；+0:正常；+1:过多:躁动不安；+2:极多:严重躁动不安) | |
| arithmeticVer | String | 算法版本号 | |
| flaginvalid | int | 数据异常标记(数据有效性标识，short类型,0-有效；bit1-体动过弱；bit2-体动过少) | |
| motionIntensityArray | float数组 | 体动强度（float类型,归一化体动强度，输出范围:0-255） |  |
| md_sleep_time_decrease_scale_long | int | 睡眠时间过长扣分 | |
| md_sleep_time_decrease_scale_short | int | 睡眠时间过短扣分 | |
| md_wake_cnt_decrease_scale | int | 清醒次数扣分 | |
| md_body_move_decrease_scale | int | 体动扣分,也叫躁动不安扣分 | |
| md_perc_deep_decrease_scale | int | 深睡眠扣分 | |
| md_fall_asleep_time_decrease_scale | int | 难以入睡扣分 | |
| md_start_time_decrease_scale | int | 睡觉时间扣分(太晚睡) | |
| benignSleepLow | int | 良性睡眠扣分,(中睡/深睡 占入睡后时间百分比) | |
| sleepaceEfficientLow | int | 睡眠效率扣分 | |
| bodyMoveLow | int | 体动过少扣分,与躁动不安对应 | |

