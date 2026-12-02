# 智能家居标签密度实验室

华为云开发者成长中心 2026 年 12 月鸿蒙案例「智能家居家庭控制台」云端实践的配套演示作品。

## 作品内容

`index.html` 是一个单文件交互演示，用与案例源码相同的公式复现设备名标签的绘制：

- 字体大小 `vp2px(13)` 随屏幕密度换算；
- 修复前背景高度 `bgH = fontSize + 4 = 17` 未做换算，密度调高后文字溢出背景框、点击命中区域偏小；
- 修复后 `bgH = vp2px(fontSize) + 8`，背景与命中区域随密度同步。

页面同时记录了云端实践的完整核对结果（工程结构、编译、安装启动、六设备交互验证）与源码核查结论。

## 运行方式

直接用浏览器打开 `index.html` 即可，无需构建与依赖；也可部署为任意静态站点。

## 实践依据

- 案例：智能家居家庭控制台（https://harmonybp.developer.huaweicloud.com/cases/8f1c175f6e684b14891afdc0ad406aa7）
- 实践：AI 开发者空间体验版建项目拉代码 → 鸿蒙云模拟器（Mate 80 Pro Max / HarmonyOS 6.1.1(24)）→ hvigorw assembleHap BUILD SUCCESSFUL → hdc 安装启动 → 六设备交互验证
- 问题定位：RoomScene3D.ets 的 drawLabel 中 bgH 未做 vp→px 换算，已提交案例仓 Issue #1（https://gitcode.com/harmony-practice-center/HarmonyOS-AtomSer-smarthome/issues/1）

## 说明

演示中的标签绘制为等效复现（公式与数值取自案例源码只读核对），非案例工程本身。作者：caius_xin。
