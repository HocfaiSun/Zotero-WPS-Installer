<p align="center">
    <em>Zotero WPS 加载项一键安装与卸载工具使用详细说明</em><br>
</p>

<p align="center">
    <sub>
        <b href="README.md">Mac教程</b> &middot;
        <a href="README_win.md">Win教程</a> 
    </sub>
</p>

<p align="center">
    <a href="https://github.com/HocfaiSun/Zotero-WPS-Installer/releases/tag/Zotero_WPS_Installer_0.1.1"><img src="https://img.shields.io/badge/下载%20Zotero WPS%20工具-111111?style=for-the-badge" alt="下载Zotero插件 (64-bit)" height="36"></a>
</p>

## 更新日志
【2027.01.01】Zotero WPS Installer 0.1.2 版本已更新，已适配 Zotero 11.0.1 版本。

## 1.工具安装
双击已下载的`Zotero-WPS-Installer-0.1.1-macos-arm64.dmg`，会显示以下界面（图1）。文件夹内包含三个文件，分别是`安装说明.txt`、`Applications`、`Zotero WPS Installer`。

`安装说明.txt`文件里详细介绍了客户端的安装和使用说明，可供参考。

安装过程很简单，只需要将`Zotero WPS Installer`拖到`Applications`文件夹即可，之后便可以在`访达`-`应用程序`找到已安装的软件（图2）。如果不想安装，也可以直接双击`Zotero WPS Installer`，打开软件。

<p align="center">
  <img src="docs/fig1_mac.png" width="550" alt=""><br>
  <sub>图1. 文件夹内容</sub>
</p>

<p align="center">
  <img src="docs/fig2_mac.png" width="220" alt=""><br>
  <sub>图2. 访达-应用程序</sub>
</p>

## 2.工具使用
### 2.1.准备工作
- 在安装或卸载 WPS 加载项之前，需要完全退出 Zotero 和 WPS。
- 打开`系统设置`-`隐私与安全`，找到`安全性`下方的`允许以下来源的应用程序`，确保选择的是`App Store与已知开发者`（图3）。

<p align="center">
  <img src="docs/fig3_mac.png" width="550" alt=""><br>
  <sub>图3. 安全性设置界面</sub>
</p>

### 2.2.Zotero WPS 加载项的安装/修复
打开软件后（图4），软件会自动识别`WPS 加载项目录`、`Zotero 配置目录`。如果不确定是否正确识别以上目录，可以点击`检查环境（试运行）`【这一步可省略】，再点击`开始安装`按钮，等待运行完毕即可。

在运行过程中可能会提示需要磁盘授权，直接双击右上角提示或者进入`隐私与安全`-`文件与文件夹`界面找到`Zotero WPS Installer`双击打开，打开 WPS Office 权限即可（图5）。

此时，打开 Zotero 的`工具`-`插件`可以看到 WPS 配套插件（`Zotero WPS Integration`）已经成功安装（图6）。

打开 WPS 文档会弹出对话框询问是否加载（图7），确认加载后，Zotero 加载项便会显示，如果未成功显示，完全退出 WPS 后，再打开文档，便会看到 Zotero 加载项（图6）。

至此，Zotero WPS 加载项已安装成功。

<p align="center">
  <img src="docs/fig4_mac.png" width="550" alt=""><br>
  <sub>图4. 加载项安装界面</sub>
</p>

<p align="center">
  <img src="docs/fig5_mac.png" width="550" alt=""><br>
  <sub>图5. 开启访问权限</sub>
</p>

<p align="center">
  <img src="docs/fig6_mac.png" width="550" alt=""><br>
  <sub>图6. zotero已成功安装配套插件</sub>
</p>

<p align="center">
  <img src="docs/fig7_mac.png" width="330" alt=""><br>
  <sub>图7. 首次加载需要信任加载项</sub>
</p>

<p align="center">
  <img src="docs/fig8_mac.png" width="550" alt=""><br>
  <sub>图8. WPS 已成功安装加载项</sub>
</p>

### 2.3.Zotero WPS 加载项的卸载
Zotero WPS 加载项的卸载过程也十分简单（图9），只需点击`开始卸载`按钮即可，运行完毕后，加载项相关内容便会全部清除。

<p align="center">
  <img src="docs/fig9_mac.png" width="550" alt=""><br>
  <sub>图9. 加载项卸载界面</sub>
</p>

## 3.工具使用问题反馈
如果遇到工具使用相关的问题，可以给我留言或私信。

## 4.致谢
UI界面基于tkinter和bootstack构建。

## 5.版权
此工具为免费工具，禁止用于商业用途！
