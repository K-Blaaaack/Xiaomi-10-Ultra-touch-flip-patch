**English readers: Scroll down for the English version ↓**

# Xiaomi 10 Ultra 触控反转补丁 / Touch Flip Patch

**中文版（Chinese Version）**  
小米10 Ultra（代号：cas）触控方向反转修复补丁  

## 问题描述
本补丁针对小米10 Ultra换屏后出现的触控方向反转问题（向上滑动实际向下移动）。  
此现象多因更换屏幕（尤其是副厂屏）导致触控驱动参数不匹配，触控坐标被错误读取。  
本补丁修改DTBO，强制翻转触控坐标，实现触控区域正常。

**当前未解决的问题**：  
指纹传感器识别区方向依然反转（指纹解锁时的有效识别区域位置与实际相反）。  
此问题尚未修复，后续版本将视开发进度尝试处理，修复时间目前无法确定。

## 支持情况
- 机型：Xiaomi 10 Ultra (cas)  
- 测试版本：MIUI 13、MIUI 14、HyperOS 1/2/3、EvolutionX (Android 16)  
- 要求：已解锁Bootloader

## 安装方法
**直接使用预编译版本（推荐）**  
1. 前往 Releases 页面下载已编译好的 dtbo-cas_images_XXX_Touch_flip.img  
2. 关机后按住音量下 + 电源键进入 fastboot 模式  
3. 连接电脑，执行以下命令：  
   fastboot flash dtbo xxx.img  
   fastboot reboot  
4. 重启后触控方向应恢复正常

## 自行构建（使用 GitHub Actions）
1. Fork 本仓库到你自己的 GitHub 账号  
2. 在你 fork 的仓库中，使用 GitHub Actions 手动触发构建  
3. 构建完成后，在本次构建的详情页面即可下载生成的 dtbo.img  
（仓库已配置好 .github/workflows/build.yml，fork 后无需额外设置）

## 注意事项
- 操作有风险，请提前备份重要数据  
- 目前仅在上述测试版本验证过兼容性，其他系统请自行尝试  
- 欢迎通过 issue 反馈兼容性问题，或提交 PR 协助完善

如果帮到你了，欢迎 star 支持一下～有问题随时找我聊哦～喵

---

**English Version**  
Scroll down for English if preferred ↓

# Xiaomi 10 Ultra Touch Flip Patch

Xiaomi 10 Ultra (codename: cas) Touch Direction Flip Fix Patch

## Problem Description
This patch addresses the touch direction inversion issue that occurs after replacing the screen on the Xiaomi 10 Ultra (swiping up actually moves down).  
This issue is often caused by mismatched touch driver parameters when using a replacement screen (especially third-party ones), resulting in incorrect reading of touch coordinates.  
The patch modifies the DTBO to forcibly invert the touch coordinates, restoring normal touch behavior in the touch area.

**Currently Unresolved Issue**:  
The fingerprint sensor recognition area direction remains inverted (the effective recognition area during fingerprint unlock is opposite to the actual position).  
This issue has not yet been fixed. Future versions will attempt to address it depending on development progress; the fix timeline is currently undetermined.

## Supported Configurations
- Device: Xiaomi 10 Ultra (cas)  
- Tested ROMs: MIUI 13, MIUI 14, HyperOS 1/2/3, EvolutionX (Android 16)  
- Requirements: Bootloader unlocked

## Installation Method
**Use Prebuilt Version (Recommended)**  
1. Go to the Releases page and download the precompiled file (e.g., dtbo-cas_images_XXX_Touch_flip.img)  
2. Power off, then hold Volume Down + Power to enter fastboot mode  
3. Connect to computer and run the following commands:  
   fastboot flash dtbo xxx.img  
   fastboot reboot  
4. After reboot, the touch direction should return to normal

## Build Yourself (Using GitHub Actions)
1. Fork this repository to your own GitHub account  
2. In your forked repository, manually trigger a build using GitHub Actions  
3. After the build completes, download the generated dtbo.img from the workflow run details page  
(The repository already has .github/workflows/build.yml configured; no extra setup needed after forking)

## Notes
- Flashing carries risks; please back up important data beforehand  
- Compatibility has only been verified on the listed tested ROMs; other systems should be tested at your own risk  
- Welcome to report compatibility via issues or submit PRs to help improve

If this patch helped you, feel free to star it for support～ Questions? Just message me anytime oh～喵
