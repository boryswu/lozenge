# compiler-link

## I.编译器与交叉编译

### 1.  编译基础流程

源码 → **预处理 → 编译 → 汇编 → 链接** → 可执行文件

1. 预处理：展开宏、引入头文件、删除注释（输出 `.i`）
2. 编译：C/C++ 代码翻译为汇编代码（输出 `.s`）
3. 汇编：汇编代码转为目标文件（输出 `.o`）
4. 链接：多个目标文件 + 库文件合并，生成 elf /hex/bin

### 2. 主流编译器

![](../assets/img/clanggcc.jpg)

#### GCC（GNU Compiler Collection）

- 支持语言：C / C++ / Obj-C / Fortran / Ada / Go / D
- 原生平台：Linux / Unix
- 嵌入式重点：`arm-none-eabi-gcc`（ARM 裸机交叉编译器，STM32、ESP32 通用）

#### Clang

- LLVM 项目的 C 家族前端
- 支持：C、C++、ObjC、OpenCL、CUDA
- 原生平台：macOS，Linux / Windows 均可部署
- 特点：报错提示清晰友好，也存在 ARM 交叉编译版本

#### MSVC（Microsoft Visual C++）

- 微软官方编译器，搭配 Visual Studio
- 适用场景：Windows 上位机程序开发
- 备注：MCU 嵌入式开发很少直接使用

### 3. Windows 下 GCC 运行环境

#### MinGW / MinGW-w64

- 全称：Minimalist GNU for Windows
- 特点：Windows 原生 GCC，编译输出独立 exe，**没有 POSIX 模拟层，不依赖额外 dll**
- 推荐：MinGW-w64（支持 64 位，淘汰旧版 MinGW）
- 用途：编译上位机小工具

#### Cygwin

- Windows 上的类 Unix 环境，自带全套 GNU 工具（bash、make、grep、gcc）
- 依赖：`cygwin1.dll`，用来模拟 POSIX API
- 缺点：编译出来的程序必须携带该 dll，无法直接裸跑在 Windows

### 4. POSIX

- 全称：Portable Operating System Interface，可移植操作系统接口
- 定义了一套标准系统 API：进程、socket、文件 IO 等
- 遵循：Linux、macOS、Cygwin
- 不遵循：Windows 原生 API

### 5. 嵌入式其他常用编译器

- `riscv64-unknown-elf-gcc`：RISC-V 架构 MCU 交叉编译器
- IAR ICCARM：闭源商业编译器，大量工业项目使用
- Keil ARMCC（armcc）：MDK 旧版编译器；新版 MDK 同时支持 `arm-none-eabi-gcc`

### 6.  编辑器、编译器、IDE 的区别

#### 编辑器（Editor）

仅用于编写、修改、保存源代码的文本工具，**本身不具备编译能力**。
> 示例：VS Code、Vim、Notepad++、Source Insight

> 💡 Source Insight 重点说明：主打代码阅读、符号跳转、全局检索，适合看大型嵌入式工程源码；自带简易语法解析，但**没有内置编译器、不能编译下载**，归类为增强型代码编辑器。

#### 编译器（Compiler）
翻译工具，把高级语言源码转换成芯片可以识别的机器代码。
> 示例：ARM GCC、ARMCC、Clang
> 链路：源代码 → 编译器 → 目标文件 / 固件

#### IDE（Integrated Development Environment，集成开发环境）
一体化开发软件，集成 **编辑器 + 编译器 + 调试器 + 工程管理** 等全套组件。
> 示例：Keil MDK、STM32CubeIDE、Visual Studio、Code::Blocks、Qt Creator

#### 完整流程
人（思想） → 编辑器编写代码(.c/.h) → 编译器翻译 → 可执行固件 → 调试器下载、运行

### 7. 核心概念区分

- 主机编译器

  ：编译出来的程序跑在当前电脑（x86）

  > gcc、clang、msvc、mingw

- 交叉编译器

  ：在 PC 上编译，程序最终跑在 MCU 芯片上

  > arm-none-eabi-gcc、riscv gcc



## II. C库

### 1. 先有 C 编译器，后有 C 标准库

极简时间线

1. 先出 C 语言 & 编译器
- 1970 年代初，Dennis Ritchie 在贝尔实验室发明 C 语言
- 最早只有编译器，用来写 Unix 内核
- 当时没有统一的标准库，大家自己写函数用
2. 后出 C 标准库
- 1978 年《C 程序设计语言》（K&R C）出现，第一次整理出一套常用函数
- 1989 年 ANSI C（C89） 正式标准化
- 这时才把：
-  stdio.h 
-  stdlib.h 
-  string.h 
-  math.h 
等定为官方标准库



### 2. C 标准库实现：glibc 与 newlib

二者都是 **C 标准库（libc）** 的具体实现，提供 `printf`/`malloc`/`strcpy` 等标准 C 函数，但定位和适用场景完全割裂。

- glibc（GNU C Library）
  - 定位：桌面 / 服务器 Linux 系统的主流标准库，GNU 项目核心组件
  - 特点：功能最全、严格遵循 POSIX 标准，完整支持多线程、动态链接、本地化、错误处理等特性
  - 适用场景：PC、服务器、带 MMU 的高端嵌入式 Linux
  - 局限：体积大、运行开销高，无法在无操作系统的裸机上运行
- newlib
  - 定位：面向嵌入式系统的轻量级 C 标准库
  - 特点：高度可裁剪、体积极小、系统依赖极少，只需要实现少数底层桩函数（如 `_exit`/`read`/`write`/`sbrk`）就能移植到裸机或 RTOS
  - 适用场景：MCU 裸机开发、FreeRTOS 等小型 RTOS、资源受限的低功耗嵌入式设备
  - 补充：同赛道还有 `musl libc`（面向嵌入式 Linux），但裸机开发领域 newlib 是绝对主流

------

## III. C 编译完整四阶段

| 阶段                 | 输入                        | 核心操作                                                     | 输出文件                   | GCC 命令                  | 底层工具            |
| :------------------- | :-------------------------- | :----------------------------------------------------------- | :------------------------- | :------------------------ | :------------------ |
| 预处理 Preprocessing | `.c` 源文件                 | 展开头文件`#include`、替换宏`#define`、删除注释、处理条件编译 | `.i` 预处理后的 C 文件     | `gcc -E test.c -o test.i` | cpp（C 预处理器）   |
| 编译 Compilation     | `.i` 文件                   | 词法 / 语法 / 语义分析、代码优化，生成汇编指令               | `.s` 汇编代码文件assembley | `gcc -S test.i -o test.s` | cc1（GCC 编译前端） |
| 汇编 Assembly        | `.s` 文件                   | 将汇编指令翻译成机器码，生成可重定位目标文件                 | `.o` 二进制目标文件        | `gcc -c test.s -o test.o` | as（GNU 汇编器）    |
| 链接 Linking         | 多个`.o` + 库文件`.a`/`.so` | 合并段、解析符号、重定位内存地址、绑定库函数                 | 可执行文件（ELF/EXE 等）   | `gcc test.o -o test`      | ld（GNU 链接器）    |

补充说明：

1. 日常使用的 `gcc test.c -o test` 是一次性走完四步，内部自动调用 `cpp → cc1 → as → ld` 全套工具链。
2. `.o` 目标文件只有函数和数据的二进制机器码，没有最终内存地址，必须由链接器完成地址重定位。
3. 库分两类：静态库`.a`在链接时直接打包进可执行文件；动态库`.so`在程序运行时才加载。

------

## IV. 构建系统build system

核心逻辑：**make 是执行构建的工具，cmake 和 autoconf 是「生成 Makefile 的工具」**，属于更高一层的构建配置系统。

### 1. make 与 Makefile

- Makefile 中定义每个文件的编译依赖、编译命令、链接规则
- make 工具读取 Makefile，根据依赖关系做增量编译，只重新编译改动过的文件
- 局限：手写 Makefile 工作量大，跨平台兼容性差，大型项目维护困难

### 2. autoconf + automake（Unix 传统路线）

- 不直接生成 Makefile，而是先生成 `configure` 配置脚本
- 完整流程：`configure.ac` → autoconf 生成 configure 脚本 → 运行 configure 检测系统环境 → 最终生成 Makefile
- 特点：Unix/Linux 生态经典方案，兼容性极强，但配置语法复杂、学习门槛高，新项目已很少使用

### 3. CMake（现代跨平台方案）

- 用 `CMakeLists.txt` 编写构建规则
- 完整流程：`CMakeLists.txt` → cmake 生成对应平台的构建文件（Linux 生成 Makefile、Windows 生成 VS 工程、也可生成 Ninja）
- 特点：跨平台、语法简洁、支持现代构建特性，是当前 C/C++/ 嵌入式项目的主流构建系统