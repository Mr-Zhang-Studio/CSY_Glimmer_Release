# CSY Glimmer · 萤川 星野

玻璃态可爱风格的 Minecraft 启动器（默认樱花绯，另有 7 套配色）：装游戏、装整合包在启动器里，开服务器、管服务器在配套的服务器管理端里——独立一个 exe，双击就起网页面板（先停在欢迎页，点一下进首页），手机或另一台电脑用浏览器也能照看同一批服务器。桌面端是 Electron + React。

- **当前版本**：1.0.13
- **作者**：Mr.Zhang（张先生） · **联系方式**：ab.c@aliyun.com
- **性质**：个人学习与自用作品，未经作者许可禁止转载、分发、售卖或二次打包
- **适龄提醒**：面向 18 岁以上用户，启动前只弹一次提醒供确认，不做实名认证、不校验年龄与身份

> 本软件不附带游戏本体，需要你自行拥有合法的 Minecraft 资源；与 Mojang、Microsoft 无任何关联。
>
> 安装包内不预置第三方音乐、壁纸或游戏素材：背景图运行时按需获取，背景音乐自行放入 `config/bgm`。

## 下载与安装

- 源码仓库保持**私有**，公开的发布仓库只放打包好的 exe、便携 zip 与 `latest.json`
- 便携版一个 exe 双击即用，不需要安装；数据目录默认 `%APPDATA%\CSY_Glimmer`
- 也可以在公开 Release 里下载 zip 备份一份，解压后与 exe 用法相同
- **服务器管理端单独一个 exe**：`CSY_Glimmer_Server` 文件夹里双击 `CSY_Glimmer_Server.exe` 就启动网页面板并自动打开浏览器，服务器配置在网页里改；外观、3D 皮肤与壁纸跟启动器同步

## 一、启动器能做什么

**装游戏**

- 实时拉取官方版本清单（正式版 / 快照 / 历史版本都在，不写死列表），按需下载客户端 jar、库与资源文件，全部 SHA1 校验，断点可续传
- **自带 Java**：打开时自动从 Adoptium / 清华镜像下载匹配的 JRE 到 `runtime/java`，不需要自己装 Java；也支持指定本机已有 Java
- **下载可选版本**：选好游戏版本后打开「下载设置」，可以自己挑加载器版本（Fabric / Quilt / Forge / NeoForge），还能勾选 Fabric API（按游戏版本列版本）与光影加载器 Iris + Sodium，装好直接建好游戏
- 实例化：每个实例独立目录（mods / config / saves / natives），互不干扰
- **接管已有游戏**：「导入已有游戏」选目录后两种方式——**使用原目录**（游戏直接指向你原来的文件夹，不复制任何文件，启动时从原目录读资源，删记录也不动存档）、**复制到客户端**（把模组 / 配置 / 存档复制进客户端目录，原目录保持不动，缺的库与资源自动补齐）
- **删除游戏**：复制进客户端的游戏会把整份目录真删掉（删不掉会报错并给出路径）；使用原目录的游戏只移除记录、保留原文件夹
- 微软正版设备码登录 + 离线账号；令牌过期自动续期，凭据只存本地

**装内容**

- 整合包：支持 `.mrpack`、CurseForge `.zip`、MultiMC / Prism 实例、HMCL / PCL 导出包、纯 mods 压缩包，自动识别格式并落位
- Modrinth 整合包一键安装；模组 / 资源包 / 光影按游戏版本 + 加载器筛选
- **中英文都能搜**：输入「小地图」「优化」会自动翻译成对应英文关键词再检索

**更好看**

- 玻璃态主题（默认樱花绯，另有暮色紫 / 薄荷星 / 夜樱黑 / 薰衣草 / 棉花糖 / 晴天蓝 / 奶油可可）：卡片透明度、背景模糊、圆角、字号、字体都能调
- 8 套内置模板（樱花绯 / 暮色紫 / 薄荷星 / 夜樱黑 / 薰衣草 / 棉花糖 / 晴天蓝 / 奶油可可）
- 背景主色、文字颜色可自定义，也能上传自己的背景图；内置免费壁纸站，一键铺成半透明背景
- 主页有小屋 3D 皮肤、今日心情、小屋速览与常用入口；点击全站有低密度樱花粒子
- 下载浮窗是独立的桌面小窗：一圈樱花随进度旋转，可以拖到桌面任意位置，位置会记住

**服务器管理端（独立 exe + 网页）**

- 支持 16 种服务端：Vanilla、Paper、Folia、Purpur、Spigot、Leaves、Fabric、Quilt、Forge、NeoForge、Mohist（墨端）、Arclight、CatServer、Velocity、Waterfall、BungeeCord（括号里是界面上的中文别名）
  - 自动下载安装：Vanilla / Paper / Folia / Leaves / Fabric / Quilt / Forge / Velocity / Waterfall
  - 网页端支持「一键开服」（先选类型与版本，再填端口与内存）与「导入服务器包」（上传 zip，自动解压、识别核心 jar 与 server.properties，保留世界与配置）
  - 源不可达时可「导入本地服务端」直接放 jar：Purpur / Spigot / BungeeCord / NeoForge / Mohist / Arclight / CatServer
- 生命周期：安装 / 启动 / 优雅停止 / 重启 / 崩溃自动重启；安装途中可随时中止
- 控制台实时日志、指令下发（stdin，无进程时自动降级 RCON）、玩家列表、踢人
- `server.properties` 可视化编辑、在线世界备份、备份文件可打开目录或删除
- **automod 模组同步**：服务器目录 `automod/{mods,config,scripts,datapacks}` 放好文件，一键同步到客户端实例；实例绑定服务器后，启动游戏前自动比对并补齐缺失模组与配置
- 网页面板：全中文、多用户、管理员 / 操作员 / 只读三级权限、WebSocket 实时日志、操作审计、新手引导

- **下载源**：启动时会自动判断本机有没有代理——挂了代理走官方源，没代理就优先国内镜像（BMCLAPI、mcimirror）；Fabric 元数据、Fabric 库、Fabric API 与 Mojang 资源都走同一套候选，镜像 404 会自动回退官方。下载中随时可以点「取消」，失败会在弹窗里写明原因并给「重试」

## 二、快速开始

```bash
npm install         # 国内网络如卡在 Electron 下载：
                    #   Windows: set ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
                    #   macOS/Linux: export ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
npm start           # 构建界面并启动桌面客户端
npm run dev         # 开发模式（Vite 热更新 + Electron 热重启）
```

### 一键启动脚本

| 脚本 | 作用 |
|---|---|
| `启动 CSY Glimmer.bat` | 双击启动启动器；缺依赖时自动 `npm install`，随后构建界面并拉起窗口 |
| `启动-数据放本目录.bat` | 同上，但把数据目录设为 `mc-launcher\data`，配置 / 游戏 / 服务器 / Java 都跟着文件夹走 |

两个脚本都会先检查 Node.js，缺失时提示安装；启动失败会停在窗口里显示错误。

### 双端分工

- **客户端**：只做游戏与个性化，左侧导航为「主页 / 游戏 / 下载 / 整合包 / 模组与资源 / 联机插件 / 背景音乐 / 外观 / 设置 / 关于」，不含任何服务器入口；数据目录里只有 config、games、runtime、logs，不会产出服务器目录
- **服务器管理端**：双击 `CSY_Glimmer_Server.exe` 起网页面板并自动打开浏览器，本机打开先停在欢迎页、点「进入首页」再看总览，网址里不出现账号密码；网页端做服务器完整管理——新建服务器、类型与版本、配置编辑、备份、automod 同步、多用户与三级权限、审计；点「退出管理端」会真正结束后台进程，若有服务器在运行会先问你「先关服务器再退出 / 强制关闭并退出 / 取消」，选「先关服务器」会真的下发 stop、等世界存盘退出后才关管理端

数据分两个目录，各跑各的、互不出对方的目录：启动器用 `CSY_Glimmer_Client_Data`（config 账号与外观、games 实例、runtime、logs），服务器管理端用 `CSY_Glimmer_Server_Data`（config 面板与外观、servers 服务端与存档、launch、cache、logs）；首次运行自动新建，旧版本留下的 `CSY_Glimmer_Data` 不会被读取也不会被搬动。管理端每 3 秒从启动器同步外观、壁纸与 3D 皮肤，启动器后开也能自动跟上，只同步展示用的账号信息、不复制令牌。

### 网页面板

- 服务器管理端启动时在 `http://127.0.0.1:27123` 开启（被占用会自动顺延），界面里会显示面板地址
- 首次启动创建管理员账号，写入 `config/panel/initial-credentials.txt`，登录后请立刻修改密码
- 账号与初始密码见 `config/panel/initial-credentials.txt`，登录后可在网页端改密
- 也可单独运行：`npm run panel`；默认监听 `0.0.0.0`，局域网可访问，左下角可一键复制面板地址
- 登录页是大字欢迎 + 居中登录卡；退出管理端后删除 `config/panel` 目录可恢复初始管理员（只在本机有效）

## 三、目录结构

默认数据根目录：Windows `%APPDATA%\CSY_Glimmer`，可用环境变量 `CSY_GLIMMER_HOME` 指到任意位置。

```
CSY_Glimmer/
├── config/                 配置与凭据（备份这个目录就够了）
│   ├── config.json         设置、账号、实例列表
│   ├── servers.json        服务器列表
│   ├── appearance/         自定义背景图与本地图库
│   ├── identity/           适龄确认记录
│   ├── skins/              本地皮肤（含 library 子目录）
│   ├── bgm/                背景音乐；资源包/ 子目录放整体界面资源包（清理游戏文件时不会动它）
│   └── panel/              网页面板数据库与初始凭据
├── games/                  游戏文件（可以很大，独立备份/迁移）
│   ├── versions/ libraries/ assets/ meta/
│   ├── instances/          每个实例的 mods、config、saves、natives、resourcepacks
│   └── modpacks/           下载中的整合包
├── servers/                每个服务器一个目录（server.jar、world、automod、backups）
├── launch/                 导入服务器的启动参数（按服务器 id 分目录，不往原目录写文件）
├── backups/                实例备份 zip
├── runtime/                java/（自动下载的 JRE）、cache/（插件与服务端类型清单缓存）
└── logs/
```

代码目录：

```
electron/   Electron 主进程与 preload（含桌面下载浮窗）
core/       纯 Node 核心：版本、启动、Java、账号、整合包、automod、服务器、RCON、ZIP、类型注册表
server/     网页面板后端
web/        网页面板前端（原生 ES Module，无构建步骤）
src/        启动器界面（React）
scripts/    校验脚本与开发脚本
```

## 四、封装成 exe

工程已内置 electron-builder 配置（`package.json > build`）：

```bash
npm run pack:win     # 便携版，产物固定叫 release/CSY_Glimmer.exe（不带版本号，方便直接覆盖更新）
npm run pack:nsis    # 安装版，可自选安装目录
```

打包提示：

- 首次打包会下载 Electron / winCodeSign 等资源，国内网络建议先设镜像：
  ```bash
  set ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
  set ELECTRON_BUILDER_BINARIES_MIRROR=https://npmmirror.com/mirrors/electron-builder-binaries/
  ```
- 数据仍按 `config / games / servers / runtime` 四个目录分开，不会混在一起
- 想让便携版把数据放在 exe 旁边（绿色版），启动前把 `CSY_GLIMMER_HOME` 指向 exe 同级的 `data` 目录

## 五、自检脚本

```bash
npm run verify:core         # 版本清单、安装规划、启动参数、ZIP、RCON、UUID、属性
npm run verify:runtime      # 运行目录结构、Java 选择与实例启动参数组装
npm run verify:java         # 真实下载 JRE 并执行 java -version，二次调用命中缓存
npm run verify:servertypes  # 16 类服务端枚举 + 实时版本 + Fabric/Paper 真实下载
npm run verify:modpack      # 四种整合包格式识别与导入 + 中英文搜索
npm run verify:automod      # automod 清单、本机补齐、客户端同步
npm run verify:panel        # 面板登录、角色权限、服务器 API、WebSocket、审计
npm run verify:server       # 真实下载服务端并开服、指令、RCON、备份、停止（约 1 分钟）
npm run verify              # 串行跑 core / java / servertypes / modpack / automod / panel
```

## 六、已知边界

- Forge / Quilt / Fabric 服务端通过官方安装器部署，首次安装要下载较多依赖；Fabric / Quilt 的版本列表走 BMCLAPI 镜像，安装器清单同时尝试官方与镜像再逐个候选探测；Purpur、Spigot、BungeeCord、NeoForge、Mohist、Arclight、CatServer 的官方源在部分网络不可达，此时用「导入服务器包」放 zip 或「导入本地服务端」放 jar
- CurseForge 整合包的模组直链需要官方接口；接口不可达时会先导入配置并把待补清单写到 `curseforge-pending.json`
- 微软正版登录默认使用公共通道：每次打开客户端都会从公开启动器上游（Prism Launcher 官方仓库）拉取公共 Client ID，用微软 devicecode 接口实测验证后缓存 12 小时；登录时若 ID 被注销（AADSTS700016）会自动换 ID 重试一次，也可以填自己的 Azure Client ID 覆盖默认值
- 备份是在线备份，运行中会跳过被系统锁定的文件；需要强一致请先停服
- 删除游戏时，复制进客户端的游戏会连目录一起删除（不可恢复，删不掉会报错并给出路径）；使用原目录的游戏只删列表记录，原文件夹与存档保留
- 面板是 HTTP + HttpOnly Cookie 会话，公网部署请置于 HTTPS 反代之后

## 七、隐私与合规

- 登录凭据与微软令牌只写在本机 `config/` 目录，启动器不会向作者或任何第三方上传
- 本软件不做实名认证或年龄校验：仅在首次启动弹出 18+ 提醒，勾选确认后即可使用，不收集身份证号、不判断年龄
- 面板登录令牌只保存在本地配置中，请勿把面板端口直接暴露到公网

## License

MIT（仅限作者本人学习使用；未经许可禁止对外传播）