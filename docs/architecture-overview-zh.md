# CrossPoint Reader 架构总览

> CrossPoint Reader 是面向 Xteink X4 电子墨水设备的开源固件，基于 ESP32-C3 (RISC-V) 微控制器，使用 PlatformIO + Arduino 框架构建。

---

## 目录

- [1. 项目定位与硬件约束](#1-项目定位与硬件约束)
- [2. 项目目录结构](#2-项目目录结构)
- [3. 构建系统](#3-构建系统)
- [4. 系统架构全景图](#4-系统架构全景图)
- [5. 分层架构详解](#5-分层架构详解)
  - [5.1 硬件 SDK 层 (open-x4-sdk)](#51-硬件-sdk-层-open-x4-sdk)
  - [5.2 硬件抽象层 HAL (lib/hal)](#52-硬件抽象层-hal-libhal)
  - [5.3 核心库层 (lib/)](#53-核心库层-lib)
  - [5.4 应用层 (src/)](#54-应用层-src)
- [6. Activity 生命周期与导航模型](#6-activity-生命周期与导航模型)
- [7. EPUB 阅读管线](#7-epub-阅读管线)
- [8. 渲染管线](#8-渲染管线)
- [9. 网络与文件传输](#9-网络与文件传输)
- [10. 国际化 (I18n)](#10-国际化-i18n)
- [11. 主题系统](#11-主题系统)
- [12. 数据持久化与缓存](#12-数据持久化与缓存)
- [13. 构建流程与代码生成](#13-构建流程与代码生成)
- [14. 测试与质量保证](#14-测试与质量保证)
- [15. CI/CD 流水线](#15-cicd-流水线)

---

## 1. 项目定位与硬件约束

| 项目 | 说明 |
|------|------|
| **产品** | 电子书阅读器固件（替代 Xteink 官方固件） |
| **目标硬件** | Xteink X4 — ESP32-C3 (RISC-V 160MHz 单核) |
| **RAM** | ~380KB（**无 PSRAM**，这是核心约束） |
| **Flash** | 16MB |
| **屏幕** | 800×480 电子墨水屏（单色，刷新 1-2 秒） |
| **帧缓冲** | 48,000 字节 (800×480÷8)，**单缓冲模式** |
| **存储** | SD 卡（书籍存储 + 积极缓存策略） |
| **输入** | 7 个物理按键（4 前置 + 2 侧面 + 1 电源键） |
| **支持格式** | EPUB 2/3、TXT、XTC/XTCH、BMP |

> **设计哲学**: 380KB RAM 上限是第一约束。所有架构决策以「稳定性 > 功能 > 性能」为原则，积极利用 SD 卡缓存减少内存压力。

---

## 2. 项目目录结构

```
crosspoint-reader/
│
├── src/                          # 🎯 应用层（入口、Activity、组件、网络）
│   ├── main.cpp                  #    固件入口 (setup/loop)
│   ├── CrossPointSettings.*      #    用户设置单例
│   ├── CrossPointState.*         #    运行时状态单例
│   ├── MappedInputManager.*      #    逻辑按键映射
│   ├── activities/               #    UI 界面（Activity 生命周期模式）
│   │   ├── Activity.*            #       基类
│   │   ├── ActivityManager.*     #       Activity 栈管理器
│   │   ├── boot_sleep/           #       启动 & 休眠界面
│   │   ├── home/                 #       主页 & 文件浏览器
│   │   ├── reader/               #       阅读器（EPUB/TXT/XTC）
│   │   ├── settings/             #       设置菜单
│   │   ├── network/              #       WiFi & 文件传输
│   │   ├── browser/              #       OPDS 在线书城
│   │   └── util/                 #       通用子 Activity（键盘、确认框等）
│   ├── components/               #    UI 主题 & 图标
│   │   ├── UITheme.*             #       主题切换门面（GUI 宏）
│   │   ├── themes/               #       具体主题实现
│   │   └── icons/                #       单色位图图标
│   ├── network/                  #    HTTP 服务器 & OTA
│   │   ├── CrossPointWebServer.* #       嵌入式 Web 服务器
│   │   ├── HttpDownloader.*      #       HTTPS 下载客户端
│   │   ├── OtaUpdater.*          #       固件 OTA 升级
│   │   └── html/                 #       Web UI 模板（构建时生成 .generated.h）
│   └── util/                     #    工具函数
│
├── lib/                          # 📚 内部库（PlatformIO 私有库）
│   ├── Epub/                     #    EPUB 解析 & 排版引擎（核心，60+ 文件）
│   ├── GfxRenderer/              #    软件渲染器（帧缓冲绘制）
│   ├── EpdFont/                  #    电子墨水位图字体系统（70+ 文件）
│   ├── hal/                      #    硬件抽象层（封装 SDK）
│   ├── I18n/                     #    国际化（22 种语言）
│   ├── KOReaderSync/             #    KOReader 阅读进度同步
│   ├── OpdsParser/               #    OPDS 目录解析
│   ├── ZipFile/                  #    ZIP 读取
│   ├── InflateReader/            #    Deflate 流式解压
│   ├── expat/                    #    vendored XML 解析器 (Expat 2.7.3)
│   ├── uzlib/                    #    vendored 解压库
│   ├── Txt/                      #    纯文本格式支持
│   ├── Xtc/                      #    XTC 格式支持
│   ├── JpegToBmpConverter/       #    JPEG → BMP 转换
│   ├── PngToBmpConverter/        #    PNG → BMP 转换
│   ├── Utf8/                     #    UTF-8 工具函数
│   ├── Serialization/            #    二进制序列化 & 密码混淆
│   ├── FsHelpers/                #    文件路径工具
│   ├── Logging/                  #    日志系统（LOG_ERR/INF/DBG）
│   └── XmlParserUtils/           #    XML 解析器清理工具
│
├── open-x4-sdk/                  # 🔧 硬件 SDK（Git 子模块）
│   └── libs/
│       ├── display/EInkDisplay/  #    SSD1677 电子墨水驱动
│       └── hardware/
│           ├── BatteryMonitor/   #    电池电压 & 电量
│           ├── InputManager/     #    按键输入（ADC 电阻分压）
│           └── SDCardManager/    #    SD 卡文件系统 (SdFat)
│
├── test/                         # 🧪 宿主机测试（C++20，非 PlatformIO 测试）
├── scripts/                      # 🛠️ 构建脚本 & 工具
├── docs/                         # 📖 文档
├── .github/workflows/            # 🔄 CI/CD
├── platformio.ini                # 构建配置
└── partitions.csv                # Flash 分区表
```

---

## 3. 构建系统

| 项目 | 值 |
|------|-----|
| **构建工具** | PlatformIO（pioarduino fork v6.1.19） |
| **平台** | espressif32 (pioarduino v55.03.37) |
| **开发板** | esp32-c3-devkitm-1 |
| **框架** | Arduino |
| **C++ 标准** | C++20 (`-std=gnu++2a`)，禁用异常和 RTTI |
| **子模块** | `open-x4-sdk` — 必须初始化 |

### 构建环境

| 环境名 | 用途 | 日志级别 |
|--------|------|----------|
| `default` | 开发构建 | DEBUG (2) |
| `gh_release` | 正式发布 | INFO (1) |
| `gh_release_rc` | 候选版本 | INFO (1) |
| `slim` | 最小构建（无串口日志） | 禁用 |

### 关键构建命令

```bash
pio run                    # 构建固件（default 环境）
pio run -e gh_release      # 构建发布版
pio run -t upload          # 构建并烧录
pio check                  # 静态分析 (cppcheck)
./bin/clang-format-fix     # 代码格式化 (clang-format 21+)
```

---

## 4. 系统架构全景图

```
┌─────────────────────────────────────────────────────────────────────┐
│                        应用层 (src/)                                │
│  ┌──────────┐ ┌───────────┐ ┌──────────┐ ┌─────────┐ ┌──────────┐ │
│  │ 启动/休眠 │ │  主页/浏览  │ │  阅读器   │ │  设置    │ │ 网络/传输 │ │
│  │BootSleep │ │Home/Files │ │ Reader   │ │Settings │ │ Network  │ │
│  └──────────┘ └───────────┘ └──────────┘ └─────────┘ └──────────┘ │
│           ↕ ActivityManager（栈式导航 + 渲染任务调度）                 │
├─────────────────────────────────────────────────────────────────────┤
│                     组件层 (src/components/)                        │
│  ┌──────────────────┐  ┌───────────────────────────────┐           │
│  │ UITheme (GUI 宏)  │  │ 主题: Classic / Lyra / Rounded │           │
│  └──────────────────┘  └───────────────────────────────┘           │
├─────────────────────────────────────────────────────────────────────┤
│                       核心库层 (lib/)                               │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Epub引擎 │ GfxRenderer │ EpdFont │ I18n │ KOReader │ OPDS     │ │
│  │ ZIP/XML  │ UTF-8       │ 序列化   │ 日志  │ 文件工具  │ 图片转换  │ │
│  └────────────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────┤
│                   硬件抽象层 HAL (lib/hal/)                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │HalDisplay│ │ HalGPIO  │ │HalStorage│ │HalPower  │ │HalTilt   │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │
├─────────────────────────────────────────────────────────────────────┤
│                    硬件 SDK (open-x4-sdk/)                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐              │
│  │EInkDisplay│ │InputMgr  │ │SDCardMgr │ │BatteryMon│              │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘              │
├─────────────────────────────────────────────────────────────────────┤
│                 硬件 (Xteink X4)                                    │
│  ESP32-C3 (RISC-V 160MHz) │ 800×480 E-ink │ SD卡 │ 7按键 │ 电池    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5. 分层架构详解

### 5.1 硬件 SDK 层 (open-x4-sdk)

以 Git 子模块形式引入，提供最底层的硬件驱动：

| 库 | 职责 | 硬件接口 |
|----|------|----------|
| **EInkDisplay** | SSD1677 电子墨水驱动，帧缓冲管理，刷新策略 | SPI (自定义引脚) |
| **InputManager** | 7 键输入（ADC 电阻分压 + 数字电源键） | GPIO 1/2/3 |
| **BatteryMonitor** | 电池电压读取、电量百分比估算 | ADC |
| **SDCardManager** | SdFat 文件系统封装，40MHz SPI | GPIO 12 (CS) |

### 5.2 硬件抽象层 HAL (lib/hal)

封装 SDK 驱动，提供统一的日志、错误处理和资源管理接口：

| HAL 类 | 封装的 SDK 类 | 单例宏 |
|--------|-------------|--------|
| `HalDisplay` | `EInkDisplay` | — |
| `HalGPIO` | `InputManager` | — |
| `HalStorage` | `SDCardManager` | `Storage` |
| `HalPowerManager` | `BatteryMonitor` + CPU 调频 | — |
| `HalTiltSensor` | QMI8658 IMU | — |
| `HalSystem` | — (崩溃转储、重启检测) | — |

> **规则**: 应用代码必须使用 HAL 类，禁止直接访问 SDK 类。

### 5.3 核心库层 (lib/)

共 **20 个库模块**，按功能分组如下：

#### 书籍格式处理

| 库 | 文件数 | 职责 |
|----|--------|------|
| **Epub** | 60+ | EPUB 解析、HTML→分页排版、CSS、断字、SD 缓存 |
| **Txt** | 2 | 纯文本阅读 |
| **Xtc** | 6 | XTC/XTCH 预渲染电子书格式 |

#### 渲染与字体

| 库 | 文件数 | 职责 |
|----|--------|------|
| **GfxRenderer** | 8 | 软件渲染器：文字、图形、位图、方向变换、Bayer 抖动 |
| **EpdFont** | 70+ | 压缩位图字体系统，含 80+ 全局字体对象 (Noto Serif/Sans, OpenDyslexic, Ubuntu) |

#### 压缩与解析

| 库 | 职责 |
|----|------|
| **ZipFile** | ZIP 文件读取 (Central Directory 解析) |
| **InflateReader** | Deflate 流式解压封装 |
| **uzlib** | vendored C 解压实现 |
| **expat** | vendored SAX XML 解析器 (v2.7.3) |
| **OpdsParser** | OPDS Atom 目录解析 |

#### 网络与同步

| 库 | 职责 |
|----|------|
| **KOReaderSync** | KOReader 阅读进度同步 (HTTP REST) |

#### 基础工具

| 库 | 职责 |
|----|------|
| **I18n** | 国际化 (22 种语言 YAML → 编译时字符串表) |
| **Utf8** | UTF-8 码点遍历、截断、组合标记检测 |
| **Serialization** | 二进制 Pod 序列化、MAC 密码混淆 |
| **FsHelpers** | 路径规范化、扩展名判断 |
| **Logging** | `LOG_ERR`/`LOG_INF`/`LOG_DBG` 日志宏 |
| **XmlParserUtils** | Expat 解析器安全销毁 |
| **JpegToBmpConverter** | 封面 JPEG → BMP |
| **PngToBmpConverter** | 封面 PNG → BMP |

### 5.4 应用层 (src/)

#### 入口 (main.cpp)

`main.cpp` 是固件入口（Arduino `setup()` / `loop()` 模式）：

**`setup()` 流程:**
1. 初始化 HAL（系统、GPIO、电源、倾斜传感器、可选串口）
2. 挂载 SD 卡 → 加载设置/状态/语言/主题
3. 处理唤醒原因（电源键时长、USB 唤醒）
4. 初始化显示 & 注册 ~80 个字体族
5. 路由到 `BootActivity` → 根据状态进入 `HomeActivity` 或恢复 `ReaderActivity`

**`loop()` 职责:**
- 轮询 GPIO 和倾斜传感器
- 驱动当前 Activity (`activityManager.loop()`)
- 自动休眠 & 电源键长按检测
- 截图组合键处理
- 堆内存周期性日志
- 自适应延迟策略

#### 全局单例

```cpp
#define SETTINGS     CrossPointSettings::getInstance()  // 用户设置
#define APP_STATE    CrossPointState::getInstance()      // 运行时状态
#define GUI          UITheme::getInstance()              // 当前主题
#define Storage      HalStorage::getInstance()           // SD 卡 I/O
#define I18N         I18n::getInstance()                 // 国际化
```

---

## 6. Activity 生命周期与导航模型

采用类似 Android 的 **Activity 栈** 模式：

### 生命周期

```
┌─────────────────────────────────────────────┐
│  new Activity()                              │
│       ↓                                      │
│  onEnter()  — 分配资源、加载数据、requestUpdate │
│       ↓                                      │
│  loop()     — 轮询输入、状态机、网络处理        │
│       ↕                                      │
│  render()   — 在渲染任务中绘制 UI              │
│       ↓                                      │
│  onExit()   — 释放资源（逆序！）               │
│       ↓                                      │
│  delete     — Activity 被销毁                 │
└─────────────────────────────────────────────┘
```

### 导航操作

| API | 行为 |
|-----|------|
| `replaceActivity()` | 销毁当前 Activity + 清空栈 → 启动新根界面 |
| `pushActivity()` | 暂停当前（压栈） → 启动子 Activity |
| `popActivity()` / `finish()` | 销毁栈顶 → 恢复上一个 → 执行 resultHandler |
| `startActivityForResult()` | push + 回调（传递 `ActivityResult`） |

### Activity 导航地图

```
                    BootActivity
                         │
                    HomeActivity ←────────────────────────┐
                    ╱    │    ╲                           │
        FileBrowser  RecentBooks  Settings                │
                         │         │                      │
                    ReaderActivity  ├─ OtaUpdateActivity   │
                    ╱    │    ╲     ├─ ButtonRemapActivity │
              Epub  Txt  Xtc  BMP  ├─ LanguageSelectActivity
                │                  ├─ KOReaderSettings     │
                ├─ ChapterSelect   └─ OpdsServerList       │
                ├─ PercentSelect                           │
                ├─ FootnoteView   NetworkModeSelection     │
                ├─ ReaderMenu     ├─ WifiSelection         │
                └─ KOReaderSync   ├─ WebServerActivity ────┘
                                  └─ CalibreConnect
```

### 渲染架构

- **主循环** 运行 `Activity::loop()`（输入、状态机、网络）
- **渲染任务** (`ActivityManagerRender`, FreeRTOS 8KB 栈) 调用 `Activity::render()`
- **`RenderLock`** RAII 互斥锁保护帧缓冲并发访问
- `requestUpdate()` 合并更新请求；`requestUpdateAndWait()` 阻塞等待渲染完成

---

## 7. EPUB 阅读管线

EPUB 是最核心的功能，管线如下：

```
EPUB 文件 (SD 卡上的 .epub)
    │
    ▼
┌─ ZipFile 读取 ──────────────────────────────────────────────┐
│  ├─ META-INF/container.xml → ContainerParser → OPF 路径      │
│  ├─ content.opf → ContentOpfParser → 元数据/书脊/清单         │
│  ├─ TOC (NCX 或 nav) → TocNcxParser / TocNavParser           │
│  └─ 章节 XHTML + CSS + 图片                                  │
└─────────────────────────────────────────────────────────────┘
    │
    ▼  BookMetadataCache (book.bin → SD 缓存)
    │
    ▼
┌─ 章节排版管线 ──────────────────────────────────────────────┐
│  ChapterHtmlSlimParser (SAX HTML 解析)                       │
│       ↓                                                     │
│  CssParser (样式提取)                                        │
│       ↓                                                     │
│  ParsedText (词汇收集 + 字宽计算)                              │
│       ↓                                                     │
│  Hyphenator (多语言断字: en/de/fr/es/it/ru/uk)                │
│       ↓                                                     │
│  Page / TextBlock / ImageBlock (分页模型)                     │
│       ↓                                                     │
│  Section 缓存 (sections/N.bin → SD)                          │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ 渲染 ─────────────────────────────────────────────────────┐
│  GfxRenderer.drawText() — 字体解压 + 绘制到帧缓冲             │
│  GfxRenderer.drawBitmap() — 内嵌图片 (JPEG/PNG → 抖动)        │
│       ↓                                                     │
│  HalDisplay — 电子墨水屏刷新                                  │
└─────────────────────────────────────────────────────────────┘
```

### 缓存策略

缓存目录: `.crosspoint/epub_<hash>/`

| 文件 | 内容 | 失效条件 |
|------|------|----------|
| `book.bin` | 元数据、书脊、目录 | 版本号变更 (当前 v5) |
| `progress.bin` | 阅读进度 | 手动清除 |
| `cover.bmp` | 封面位图 | 手动清除 |
| `sections/N.bin` | 预排版页面数据 | 字体/间距/边距等设置变更 (当前 v12) |

> 缓存键 = `std::hash<std::string>(文件路径)`。移动/重命名文件 = 新 hash = 丢失进度。

---

## 8. 渲染管线

```
GfxRenderer
├── 坐标系统: 4 种屏幕方向 (Portrait/Inverted/Landscape CW/CCW)
├── 颜色模型: Color enum → 4×4 Bayer 抖动矩阵 (16 级灰度)
├── 文字渲染: EpdFont → FontDecompressor (uzlib 解压字形组)
│             → FontCacheManager (预热缓存 + 扫描模式)
├── 图形基元: 矩形、线条、填充
├── 位图绘制: BMP 加载/旋转/缩放
└── 帧缓冲: 48KB 单缓冲 (storeBwBuffer/restoreBwBuffer 管理灰度临时缓冲)
```

### EpdFont 字体系统

- 字体以 **static const 存储在 Flash** 中
- 字形组使用 **uzlib 压缩**，按需解压到 DRAM
- `FontDecompressor` 维护热缓存组 + 预热机制
- 支持 **连字** (ligature) 和 **字距调整** (kerning)
- 内置字体: Noto Serif/Sans (4 大小 × 4 样式)、OpenDyslexic (4 大小 × 4 样式)、Ubuntu UI

---

## 9. 网络与文件传输

### Web 服务器

| 组件 | 文件 | 职责 |
|------|------|------|
| `CrossPointWebServer` | `src/network/` | HTTP 端口 80 + WebSocket 端口 81 |
| `WebDAVHandler` | `src/network/` | Calibre 无线设备连接 (PROPFIND/PUT/MOVE) |
| `HttpDownloader` | `src/network/` | HTTPS 客户端 (OPDS 下载/OTA 检查) |
| `OtaUpdater` | `src/network/` | GitHub Release OTA 升级 |

### 连接模式

| 模式 | 说明 |
|------|------|
| **STA** | 加入已有 WiFi 网络 |
| **AP** | 创建热点 (192.168.4.1) |

### Web API

文件管理 + 设置 REST API + 实时 WebSocket 上传。详见 `docs/webserver-endpoints.md`。

---

## 10. 国际化 (I18n)

| 环节 | 说明 |
|------|------|
| **源文件** | `lib/I18n/translations/*.yaml` (22 种语言) |
| **生成器** | `scripts/gen_i18n.py` → `I18nKeys.h` + `I18nStrings.h/.cpp` |
| **运行时** | `I18n` 单例 + `tr(STR_*)` 宏 |
| **回退** | 缺失翻译回退到英语 |

**规则**: 所有用户可见文本必须使用 `tr()` 宏。日志消息可以硬编码。

---

## 11. 主题系统

| 主题 | 类 | 说明 |
|------|-----|------|
| Classic | `BaseTheme` | 默认主题 |
| Lyra | `LyraTheme` | 高头部、不同主页布局 |
| Lyra 3 Covers | `Lyra3CoversTheme` | 主页显示 3 本封面 |
| RoundedRaff | `RoundedRaffTheme` | 圆角 UI 风格 |

- `UITheme` 单例根据 `SETTINGS.uiTheme` 切换主题
- `GUI` 宏提供全局访问
- `ThemeMetrics` 使用 `constexpr` 结构体（零运行时开销）
- `BaseTheme` 提供虚函数绘制接口：`drawList()`, `drawHeader()`, `drawStatusBar()` 等

---

## 12. 数据持久化与缓存

### SD 卡目录结构

```
SD 卡根目录/
├── *.epub, *.txt, *.xtc          # 书籍文件
├── .crosspoint/                   # 缓存目录
│   ├── settings.json              # 用户设置
│   ├── state.json                 # 运行时状态
│   ├── recent_books.json          # 最近阅读
│   ├── wifi_credentials.json      # WiFi 凭证（混淆存储）
│   ├── opds_servers.json          # OPDS 服务器列表
│   ├── koreader_credentials.json  # KOReader 凭证
│   └── epub_<hash>/               # 每本书的缓存
│       ├── book.bin               # 元数据缓存
│       ├── progress.bin           # 阅读进度
│       ├── cover.bmp              # 封面
│       └── sections/              # 章节排版缓存
│           ├── 0.bin
│           ├── 1.bin
│           └── ...
```

### 序列化方式

| 数据类型 | 格式 | 说明 |
|----------|------|------|
| 设置/状态/凭证 | JSON | `JsonSettingsIO` 读写 |
| 书籍元数据 | 二进制 (book.bin) | 版本化格式，见 `docs/file-formats.md` |
| 章节布局 | 二进制 (section.bin) | 版本化格式，设置变更触发重建 |
| 密码 | MAC-XOR + Base64 | `ObfuscationUtils` |

---

## 13. 构建流程与代码生成

### 预构建脚本 (自动执行)

| 脚本 | 输入 | 输出 |
|------|------|------|
| `scripts/build_html.py` | `data/html/*.html` | `src/network/html/*.generated.h` |
| `scripts/gen_i18n.py` | `lib/I18n/translations/*.yaml` | `I18nKeys.h`, `I18nStrings.h/.cpp` |
| `scripts/git_branch.py` | Git 信息 | `CROSSPOINT_VERSION` 宏 |
| `scripts/patch_jpegdec.py` | JPEGDEC 库 | 补丁修复 |

### 生成文件规则

- `*.generated.h` — **禁止手动编辑**，构建时自动重新生成
- `I18nKeys.h`, `I18nStrings.h`, `I18nStrings.cpp` — gitignored，构建时生成
- `.pio/` — 构建产物目录

---

## 14. 测试与质量保证

### 宿主机测试

| 测试 | 命令 | 说明 |
|------|------|------|
| 差分舍入测试 | `bash test/run_differential_rounding_test.sh` | 字体宽度计算正确性 |
| 断字评估 | `bash test/run_hyphenation_eval.sh` | 6 种语言断字准确率 |

> 使用系统 `c++` 编译器 (C++20)，不依赖 PlatformIO 测试框架。

### 静态分析

```bash
pio check --fail-on-defect low --fail-on-defect medium --fail-on-defect high
```

### 代码格式化

```bash
./bin/clang-format-fix        # 格式化所有跟踪文件
./bin/clang-format-fix -g     # 仅格式化 git 修改的文件
```

> 需要 clang-format 21+。

---

## 15. CI/CD 流水线

| 工作流 | 文件 | 触发条件 | 职责 |
|--------|------|----------|------|
| CI (build) | `ci.yml` | push to master / PR | 构建 + clang-format + cppcheck |
| Release | `release.yml` | — | 正式版本发布 |
| RC | `release_candidate.yml` | — | 候选版本 |
| PR Format | `pr-formatting-check.yml` | PR | PR 标题格式检查 |

### PR 提交前检查清单

```bash
./bin/clang-format-fix                                              # 格式化
pio check --fail-on-defect low --fail-on-defect medium --fail-on-defect high  # 静态分析
pio run                                                             # 构建通过
```
