# MoeGirls Go
本项目是模仿 Pokemon Go 的基于地图的增强现实游戏  
### 配置说明
- 本项目最终测试运行在 iPhone SE  
- Swift 版本：4.0
- iOS 版本：iOS 12.1.2  
- Xcode 版本：version 9.2
- 项目中设定的 MoeGirlsGo -> General -> Deployment Info -> Deployment Target 为 11.2（受到了 Xcode 版本的影响）
- 本项目使用了高德地图SDK，由于其中有文件超过100M不能上传，请到 https://lbs.amap.com/api/ios-sdk/download/ 下载：  
基础SDK V1.5.6（解压文件 AMap_iOS_Foundation_Lib_V1.5.6.zip）；  
3D 地图SDK V6.6.0（解压文件 AMap_iOS_3DMap_Lib_V6.6.0.zip）；  
并粘贴在项目文件中（与.xcodeproj在同一层级）     
- 最终测试时的 Xcode 不是最新版本，可能由于 Xcode 版本问题引发错误，对部分代码进行微调即可
- 最终运行时可能引发 Thread1:... 等错误，并非代码错误导致，解决方案：重新运行项目，或者先终止运行后直接在iPhone上打开，或者先Clean项目以及删除手机上的项目后再运行，即可避免该报错
