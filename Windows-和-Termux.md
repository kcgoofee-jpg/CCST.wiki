以下脚本只做过语法检查，没有在真机上运行过，可能需要自己排错。欢迎反馈。

- **Windows**：
  1. 装 [Node.js](https://nodejs.org) LTS（安装时保持默认选项）。
  2. 下载本仓库（Code → Download ZIP）解压；用原版酒馆的话放在 `SillyTavern` 文件夹旁边。
  3. 双击 `launcher\windows\酒馆工具.bat` 打开菜单：「维护 > 登录 Claude」浏览器登录订阅（只需一次），再按回车启动：它会先自检，缺依赖时问你要不要装。
  4. TauriTavern / 酒馆里打开 CCST 面板，点「一键连接」（TauriTavern 先「扩展 → 安装扩展」填本仓库地址）。
  关闭、检查、开机自动启动也都在这个菜单里。自定义路径写在 `launcher\config.local.ps1`，例如 `$ST_DIR = 'D:\SillyTavern'`。
- **安卓 Termux**：Claude CLI 没有安卓版，脚本会在 Termux 里装一个 Debian 子系统（约 100MB），代理跑在里面，酒馆照常跑在 Termux 里。
  ```bash
  curl -fsSLO https://raw.githubusercontent.com/kcgoofee-jpg/CCST/main/launcher/termux/claude-max.sh
  bash claude-max.sh install
  claude-max login
  claude-max start
  ```
  面板从酒馆「扩展 → 安装扩展」安装。安卓会清理后台程序，请关闭 Termux 的电池优化，也不要划掉 Termux 的通知。
