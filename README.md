# 程序联网开关

程序联网开关是一个 Windows 桌面小工具。选中本机的 `.exe` 或指向它的桌面快捷方式，点一次「阻止出站」，即可为该程序添加 IPv4 和 IPv6 出站阻止规则。需要恢复时，可以在同一个窗口撤销。

工具使用 Windows 筛选平台（WFP），依赖正在运行的基本筛选引擎（BFE），无需启用 Windows Defender 防火墙服务。 [Windows 筛选平台文档](https://learn.microsoft.com/en-us/windows/win32/fwp/windows-filtering-platform-start-page)

## 下载与运行

1. 在最新发布的 **Assets** 中下载 `ProgramNetworkSwitch.exe`。 [下载最新版](https://github.com/mikumikuking/program-network-switch/releases/latest)
2. 双击运行，按 Windows 提示确认管理员权限。工具可直接运行，无需安装。

## 阻止或恢复联网

1. 点击「浏览…」，选择要管理的程序，核对窗口中显示的实际 `.exe` 路径。
2. 点击「阻止出站」。添加成功后，程序会出现在「本工具的规则」列表中。如需验证效果，可以退出并重新启动该程序。
3. 要恢复联网，在列表中选中该程序，点击「撤销阻止」。这会移除本工具为该程序添加的出站规则。

规则会在关闭工具或重启电脑后保留。如果不再使用工具，请先撤销相关规则，再删除工具文件。 [WFP 持久规则文档](https://learn.microsoft.com/en-us/windows/win32/fwp/object-management#object-lifetimes)

## 常见问题

**为什么提示 BFE 未运行或缺失？**  
基本筛选引擎（BFE）是添加、读取和撤销规则所需的 Windows 组件。它停止或缺失时，工具无法管理规则。

**为什么拦截后还有联网活动？**  
规则按所选 `.exe` 的路径匹配。程序更新后如果换了路径，或者程序通过独立的后台进程联网，原规则就覆盖不到对应的进程。

## 已知兼容性问题

在已报告的一例 Windows 环境中，使用本工具 v1.1.0 对 After Effects 2025（25.0）的 `AfterFX.exe` 启用出站阻止后，AE 启动即未响应。遇到这个情况，请选中 `AfterFX.exe`，点「撤销阻止」，然后完全退出并重新打开 AE。该环境下这样操作后恢复正常。

## 免责声明

请仅在你有权管理的设备上使用，并遵守所用软件的许可条款。阻止出站连接可能影响登录、更新和云同步。工具按现状提供，不同 Windows 配置下的兼容性与拦截效果可能不同。

## 署名

工具由 **OpenAI Codex** 编写。

