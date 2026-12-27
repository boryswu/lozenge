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