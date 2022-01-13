本项目在 [wildma/ScreenAdaptation](https://github.com/wildma/ScreenAdaptation) 基础之上添加部分最小宽度基准值，新增的基准值从 `1.2w+` 不同特征的设备信息（来源于线上项目采集）中提取，数据文件地址 `rootProjectDir/devices_full.csv`

**参考资料**
- [一种非常好用的Android屏幕适配](https://www.jianshu.com/p/1302ad5a4b04)
- [支持不同的屏幕尺寸（官方文档 ）](https://developer.android.google.cn/training/multiscreen/screensizes.html)

**使用说明**

[![](https://jitpack.io/v/wlmxenl/ScreenAdaptation.svg)](https://jitpack.io/#wlmxenl/ScreenAdaptation)

```gradle
// Step 1. Add the JitPack repository to your build file
allprojects {
    repositories {
	...
	maven { url 'https://jitpack.io' }
    }
}

// Step 2. Add the dependency
dependencies {
    // 最小宽度 375dp
    implementation 'com.github.wlmxenl:ScreenAdaptation:1.0.0'
}
```