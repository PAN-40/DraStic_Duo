# DraStic_Duo

针对双屏安卓掌机的 **DraStic** 修改版，重点适配 **Retroid Pocket Duo**（Android 16，上屏 1920×1080、下屏 1280×960）。

- 基于 [R-YaTian/DraStic_rev_i18n](https://github.com/R-YaTian/DraStic_rev_i18n) 项目。
- 本仓库 `universal/` 为 DraStic r2.6.0.4a (build 109) 的反编译工程；Release 成品基于 R-YaTian & MiZai 的 ver260627（循环遮罩 by 爱折腾的胖虎）APK 进一步修改。
- 双屏适配仅在设备型号为 Retroid Pocket Duo 时启用，其他设备保持原版行为。

## 双屏适配功能

1. **游戏固定上屏、主界面固定下屏**
   - 应用主界面（含设置、ROM 列表）强制在 display 2（下屏）启动。
   - 游戏由独立任务在 display 0（上屏）启动，下屏通过 Presentation 显示 DS 底屏。
   - 上屏按 4:3 等比居中（1920×1080 上为 1440×1080，左右各留 240px），下屏 1280×960 全屏显示。
   - 退出游戏、切换游戏重进或从桌面重进后，游戏仍在上屏。

2. **默认布局“横屏模式 单屏”**
   - 默认布局固定为单屏 4:3 等比布局（布局值 3：“Landscape Aspect” / “横屏模式 单屏”）。
   - 原“双屏”布局选项已移除。

3. **视频设置精简**
   - 隐藏“视频输出模式 / 输出屏幕 / 视频输出边框”三项（由 Duo 适配自动设置：按比例、下屏、边框 0）。

4. **游戏菜单时下屏只显示首页背景**
   - 游戏内打开“游戏菜单”（以及从菜单进入的切换游戏 ROM 列表、即时存档、设置、金手指等页面）时，下屏只显示首页背景图 menubg，不显示首页按钮，也不会误触首页功能。
   - 关闭菜单（上屏或下屏返回）后恢复双屏游戏画面；下屏返回可关闭菜单并回到游戏。
   - 通过菜单“退出”关闭游戏时，上下屏一起退出到桌面。

5. **首页“继续”按钮**
   - 只要存在“上次游戏”记录，即使没有即时存档 `.dss`，“继续”也可点击：
     - 有即时存档：读取最新即时存档；
     - 没有即时存档：直接启动上次游戏并读取其电池存档（`.dsv`）。

6. **稳定性修复**
   - 修复上屏返回键在“开菜单 → 回游戏 → 再按返回”循环中误结束主界面、退到桌面的问题。
   - 修复“切换游戏/开始新游戏”仍进入旧游戏、下屏任务残留等问题。
   - 强制关闭“禁用已映射的虚拟按键”和“禁用返回键”：底部菜单手柄始终可见，返回键可正常呼出游戏菜单。

## 安装

- 包名：`com.dsemu.drastic`，版本 `r2.6.0.4a (109)`。
- 成品使用本项目的签名证书，与官方/上游签名不同；首次安装若提示签名冲突，请先卸载旧版（注意备份存档与设置）。
- v2 → v9 签名相同，可直接覆盖安装并保留数据。
- 首次启动需按提示授予存储、麦克风权限；选择 ROM 文件夹一次即可。

## 已知说明

- 上屏 Noua 双屏启动器自身数据异常时可能出现黑屏，与本应用无关。
- 若菜单中进入 ROM 列表/设置等子页面，下屏返回只关闭菜单，子页面请在上屏按返回操作。

## 构建

仓库内 `universal/` 为反编译工程，可执行：

```bat
build_sign.bat
```

或手动：

```bat
java -jar apktool.jar b -o DraStic_r2.6.0.4a_build109_universal_rev.apk universal
java -jar uber-apk-signer.jar --apks DraStic_r2.6.0.4a_build109_universal_rev.apk --ks drasticrev.jks --ksAlias drasticrev
```

> 注：Release v9 的双屏适配代码是在 ver260627 反编译源上开发的，尚未合并进本仓库 `universal/`。

## 致谢与许可

- 感谢 [R-YaTian](https://github.com/R-YaTian/DraStic_rev_i18n) 的 DraStic_rev_i18n 项目，以及 MiZai、爱折腾的胖虎的循环遮罩修改。
- 本项目包含对 **DraStic APK** 的修改，仅用于研究、可访问性与本地化目的。DraStic 版权归 Exophase 所有，本项目与原作者无关联。
- 上游 better-dual-screen-assistant 等项目采用 Source-Available License，本仓库仅限个人非商业用途的查看、编译与在自有设备上运行。
