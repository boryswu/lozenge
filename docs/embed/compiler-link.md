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

### 1. 全链路总览

Plaintext

```
*.c / *.h
  │  ① 预处理 (gcc -E)         → *.i
  ▼
*.i
  │  ② 编译 (gcc -S)           → *.s
  ▼
*.s
  │  ③ 汇编 (gcc -c)           → *.o
  ▼
*.o (+ 静态/动态库)
  │  ④ 链接 (ld / gcc 自动调用)  → 可执行文件 (ELF / PE)
  ▼
运行前：装载器 (OS Loader / ld.so) 映射内存并启动执行
```

| **阶段**   | **命令/组件**             | **输入 → 输出**         | **核心职责与备注**                                           |
| ---------- | ------------------------- | ----------------------- | ------------------------------------------------------------ |
| **预处理** | `gcc -E`                  | `*.c` → `*.i`           | 文本级处理：展开 `#include`、替换/展开 `#define` 宏、处理条件编译（`#if`、`#ifdef` 等）及简单宏算术。 |
| **编译**   | `gcc -S`                  | `*.i` → `*.s`           | 词法/语法/语义分析、优化并生成目标架构汇编。                 |
| **汇编**   | `gcc -c`                  | `*.s` → `*.o`           | 将汇编助记符翻译为机器码目标文件，保留符号表与重定位信息。   |
| **链接**   | `ld`（通常由 `gcc` 调用） | `*.o` + 库 → 可执行文件 | 合并段、解析跨文件符号引用、在库中补齐未解析符号、分配地址与重定位。 |
| **装载**   | OS Loader / `ld.so`       | 磁盘镜像 → 内存布局     | 映射代码/数据段、处理动态链接/重定位、建立栈并跳转到入口点（非静态编译阶段）。 |



### 2. 汇编语法对比（AT&T vs Intel）

Linux 下 GCC与 `objdump` 默认输出 **AT&T** 格式；切换 **Intel** 格式可显式指定：

- 编译输出：`gcc -S -masm=intel foo.c -o foo.s`
- 反汇编：`objdump -d -M intel foo.o`

| **维度**       | **AT&T（GNU 默认）**                    | **Intel**                            |
| -------------- | --------------------------------------- | ------------------------------------ |
| **操作数顺序** | `指令 源, 目的`（如 `movl %eax, %ebx`） | `指令 目的, 源`（如 `mov ebx, eax`） |
| **寄存器前缀** | `%`（如 `%rax`、`%rsp`）                | 无（如 `rax`、`rsp`）                |
| **立即数前缀** | `$`（如 `$0x10`）                       | 无（如 `0x10`、`16`）                |
| **内存寻址**   | `disp(base, index, scale)`              | `[base + index*scale + disp]`        |
| **位宽标注**   | 常见后缀 `b` / `w` / `l` / `q`          | 常见 `BYTE/WORD/DWORD/QWORD PTR`     |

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



## V. hex 与 bin 固件文件详解

二者都是嵌入式 MCU 开发中最常用的烧录固件格式，承载的机器码核心内容完全一致，核心区别在于**是否携带地址、校验等元信息**，以及封装形式不同。

------

### 1. 固件生成方法（基于 ARM 工具链）

编译链接的直接产物是 `.axf`（MDK/ARMCC）或 `.elf`（GCC 工具链）文件，它包含完整的代码、数据、符号表、调试信息；hex 和 bin 都是从这个文件中提取生成的。

#### 1.1. 命令行生成（fromelf 工具，MDK 自带）

fromelf 是 ARM 官方配套的 elf 文件解析工具，MDK 安装后可直接在命令行调用：

- 生成纯二进制 bin 文件：

```
fromelf --bin --output 目标文件名.bin 源文件.axf
```

- 生成反汇编代码（查看对应机器码的汇编指令）：

```
fromelf -c 源文件.axf
```

#### 1.2. MDK 工程自动生成

- hex 文件：工程选项 → `Output` 标签页 → 勾选 `Create HEX File`，编译后自动生成
- bin 文件：工程选项 → `User` 标签页 → 在 `After Build` 中添加上面的 fromelf 命令，编译完成后自动执行生成

> 补充：GCC 工具链用 `arm-none-eabi-objcopy` 完成同样的转换：
>
> ```
> # 生成bin
> arm-none-eabi-objcopy -O binary firmware.elf firmware.bin
> # 生成hex
> arm-none-eabi-objcopy -O ihex firmware.elf firmware.hex
> ```

------

### 2. Intel HEX 文件格式

hex 是**带地址信息的 ASCII 文本格式**，可以直接用记事本打开，每一行是一条独立的记录，遵循标准 Intel HEX 规范。

#### 2.1.  单行记录结构

每一行格式固定为：

```
: + 数据字节数 + 起始地址(低16位) + 记录类型 + 数据域 + 校验和
```

- 开头固定为冒号 `:`
- 所有数值都是十六进制 ASCII 字符

#### 2.2  标准记录类型

标准 Intel HEX 的 6 种记录类型如下：

| 类型码 | 含义                                       |
| :----- | :----------------------------------------- |
| 0x00   | 数据记录：承载实际的固件机器码数据         |
| 0x01   | 文件结束记录：标记整个 hex 文件结束        |
| 0x02   | 扩展段地址记录：提供地址的高段基址         |
| 0x03   | 开始段地址记录：指定程序启动的段地址       |
| 0x04   | 扩展线性地址记录：提供 32 位地址的高 16 位 |
| 0x05   | 开始线性地址记录：指定 32 位的程序启动地址 |

#### 2.3.  STM32 下的实际对应

以 STM32 Cortex-M 系列为例：

![](../assets/img/hex1.jpg)

- Flash 起始地址固定为 `0x08000000`，hex 文件会先用 `0x04` 类型记录给出地址高 16 位 `0x0800`，后续数据记录只携带低 16 位地址，拼接后形成完整的 32 位物理地址。

- Cortex-M 内核采用

  小端存储模式

  （低字节存低地址），复位向量表的前两个字是固定结构：

  - 地址`0x08000000`：值 `0x20000660` → 系统复位后的 MSP（主堆栈指针）初始值，指向 RAM 区域；Cortex-M 堆栈向低地址方向增长。
  - 地址`0x08000004`：值 `0x080001B1` → 复位中断服务函数 `Reset_Handler` 的入口地址；最低位为 1 是因为 Cortex-M 只支持 Thumb 指令集，用地址最低位标记 Thumb 状态，实际跳转时会自动忽略该位。

烧录时，烧录器会按照 hex 里的地址信息，把对应数据写入 Flash 的对应位置。

------

### 3. BIN 文件格式

bin 是**纯二进制镜像文件**，内容和写入 Flash 的原始数据完全一致，没有任何额外标记。

![](../assets/img/hex2.jpg)

##### 3.1. 核心特点

- 只有连续的机器码二进制数据，**不携带地址、校验、结构标记**等任何元信息
- 普通文本编辑器打开为乱码，需要用 WinHex、HxD 等十六进制编辑器查看
- 文件大小 = 固件实际占用的 Flash 体积，没有冗余

##### 3.2. 关键注意点

因为 bin 文件本身没有地址信息，**烧录时必须手动指定烧录起始地址**。比如 STM32 烧录 bin 文件，必须指定从 `0x08000000` 开始写入，否则会烧错地址导致程序无法运行。

------

### 4. hex 与 bin 核心对比

| 对比维度 | Intel HEX                           | BIN                        |
| :------- | :---------------------------------- | :------------------------- |
| 文件本质 | ASCII 文本文件                      | 纯二进制文件               |
| 可读性   | 记事本可直接打开查看                | 需十六进制编辑器           |
| 地址信息 | 自带完整地址，每段数据对应明确地址  | 无地址信息，仅连续二进制流 |
| 校验能力 | 每行带校验和，可检测传输 / 读取错误 | 无内置校验机制             |
| 文件体积 | 更大（ASCII 编码 + 格式标记）       | 更小，等于实际固件大小     |
| 烧录要求 | 烧录器自动识别地址，无需额外指定    | 必须手动指定烧录起始地址   |

------

### 补充：和 axf/elf 文件的关系

- `.axf` / `.elf` 是编译链接的**原始产物**，包含代码、数据、符号表、调试信息、行号映射等完整信息，用于调试、反汇编、固件提取。

![](../assets/img/elf.jpg)

- hex 和 bin 都是从 axf/elf 中提取出的**纯固件镜像**，去掉了调试和符号信息，只保留可执行的机器码和数据，用于量产烧录。





## VI.  C/C++ 构建系统速查

### 体系总览与演进

| **体系**             | **核心定位**         | **典型输入**                   | **中间/派生产物**                                  | **底层执行器**         |
| -------------------- | -------------------- | ------------------------------ | -------------------------------------------------- | ---------------------- |
| **Kconfig / Kbuild** | 内核与固件强裁剪     | `Kconfig`、`.config`、`Kbuild` | `auto.conf`、`autoconf.h`、`Makefile`              | `make` + `gcc`/`ld`    |
| **Autotools**        | 传统 GNU 跨机器打包  | `configure.ac`、`Makefile.am`  | `configure`、`Makefile.in`、`Makefile`、`config.h` | `make`                 |
| **CMake**            | 跨平台/多 IDE 元构建 | `CMakeLists.txt`               | `Makefile` / `Ninja` / IDE 工程                    | `make` / `ninja` / IDE |

> 边界提醒：三者通常是独立体系，不要把 Kconfig 直接串进 Autotools/CMake 的自动生成链；若在 SDK/CMake 中复用 Kconfig，通常由外部脚本把 `.config` 转成头文件后再接入。

### 1. Kconfig / Kbuild 体系（内核与固件开关派）

- **演进背景**：2000s 起内核选项动辄上万，把“选开关（`.config`）”与“挑文件编译（`Makefile`/`Kbuild`）”拆分。

- **5 步流程**：

  1. **定义选项（`Kconfig`）**：静态规则，日常切板子一般不改。
  2. **选配置（`.config`）**：通过 `make defconfig`、`make menuconfig`、`make olddefconfig` 生成 `CONFIG_*`。
  3. **同步派生文件**：生成 `auto.conf`（供 `Makefile`/Kbuild 读取）与 `autoconf.h`（供 C 源码 `#include`）。

  ![](../assets/img/autoconf.jpg)

  1. **按配置编代码**：顶层 `Makefile` 引入 `auto.conf`，递归子目录 `Kbuild`/`Makefile`，按 `obj-$(CONFIG_FOO) += foo.o` 挑文件与打宏。
  2. **链接与封装**：`.o`/`.a` → 链接镜像（如 `vmlinux`）→ 按需压缩或封装（如 `zImage`/`uImage`）。

- **Kconfig 语法要点**：

  - `menuconfig` 是 `Makefile` target，读取 `Kconfig` 生成菜单，结果落入 `.config`。
  - **基础条目**：`config <SYM>`（`bool`/`tristate`/`int`/`hex`/`string`）、`default <EXPR>`、`help`（标准 Linux 用 `help`；`help_cht`/`help_chs` 多为 SDK 扩展）。
  - **分组与条件**：`choice ... endchoice`、`menu ... endmenu`、`if ... endif`、`comment "<TEXT>"`。
  - **依赖与引入**：`depends on <EXPR>`（驱动开关优先）、`select <SYM>`（反向强拉，不检目标 `depends on`，易出隐蔽依赖/循环）、`source "<PATH>"`（优先相对路径或显式导出变量）。

### 2. Autotools 体系（GNU 打包派）

- **演进背景**：1976 年 `make` + `Makefile` 起步；1990s Unix 厂商环境差异大，用 M4 宏展开生成可移植 `configure` 与 `Makefile`。
- **最小工程结构**：源码（如 `hello.c`）、`configure.ac`、`Makefile.am`。
- **生成与构建链路**：
  - 一键重生成：`autoreconf --verbose --install --force`（常用 `autoreconf -vif`）。
  - 分步链路：`autoscan` → `aclocal`（`aclocal.m4`）→ `autoheader`（`config.h.in`）→ `autoconf`（`configure`）→ `automake --add-missing`（`Makefile.in`）→ `./configure`（`Makefile`、`config.h`）→ `make`。
- **GNU Make 常用 Target**：

| **类别** | **Target**                            | **说明**                                                     |
| -------- | ------------------------------------- | ------------------------------------------------------------ |
| **构建** | `make all`                            | 默认目标，构建程序、库与文档。                               |
| **测试** | `make check` / `make installcheck`    | 运行构建树测试 / 验证已安装产物。                            |
| **安装** | `make install` / `make install-strip` | 安装（可配 `DESTDIR=...`）；`install-strip` 去符号，排障建议保留。 |
| **卸载** | `make uninstall`                      | 需在原构建树执行，部分项目未实现。                           |
| **清理** | `make clean`                          | 清中间/目标文件，保留配置。                                  |
|          | `make distclean`                      | 额外清 `./configure` 等配置产物。                            |
|          | `make maintainer-clean`               | 连同生成的模板/脚本一起清，需能重跑 `autoreconf`。           |
| **打包** | `make dist`                           | 生成发布归档包（常配 `make distcheck` 做隔离校验）。         |

### 3. CMake 体系（现代跨平台派）

- **演进背景**：2000s–2010s 跨平台、多 IDE、多编译器场景下替代手写 `Makefile`/Autotools 的元构建层。

- **构建方式**：

  - **外部编译（推荐）**：`cmake -S . -B build`（源码与产物隔离，便于多配置并行与 `rm -rf build` 清理；`CMakeFiles/`、`CMakeCache.txt`、`cmake_install.cmake` 落在构建目录）。
  - **内部编译（仅临时测试）**：`cmake .`（产物混入源码，易污染仓库）。

  ![](../assets/img/cmake.jpg)

- **常用命令**：

  - `cmake --build build --parallel`
  - `cmake --build build --verbose`

- **基础语法**：

  - `cmake_minimum_required(VERSION 3.20)`（避免过时 `2.8` 策略警告）
  - `project(Demo1 LANGUAGES C CXX VERSION 0.1.0)`
  - 注释：`#` 单行、`#[[ ... ]]` 块注释。


## VII. GDB调试

  ### 1. 编译期调试与 Sanitizer

  * **基础调试符号**：`gcc -g -O0 -Wall -Wextra prog.c -o prog`（`-g` 生成调试信息，`-O0` 关闭优化以防变量被优化掉或单步乱跳）。
  * **现代快速内存/UB 检测**：`gcc -g -O1 -fsanitize=address,undefined prog.c -o prog`（相比 Valgrind 开销更小，适合日常开发快速定位越界、UAF 和未定义行为）。

  ### 2. GDB 核心命令

  * **启动**：`gdb -q ./prog`（`-q` 隐藏版权与启动说明）
  * **加载/运行**：`file ./prog`、`run [args]`、`kill`
  * **断点管理**：`break main` / `break file.c:42`、`info breakpoints`、`disable 1`、`clear file.c:42`
  * **单步与继续**：`next`（简写 `n`，不进函数）、`step`（简写 `s`，进函数）、`continue`（简写 `c`）
  * **查看状态**：`list [n,m]`（简写 `l`）、`print expr`（简写 `p`）、`display expr`、`backtrace`（简写 `bt`）
  * **历史值与连续打印**：`$1`、`$2`、`$`（上一条值）、`$$`（倒数第二条值）、`print *arr@10`（连续查看 10 个元素）
  * **命令钩子与 Shell**：`command 1`（命中断点后自动执行）、`shell ls -la`、`help breakpoint`

  ### 3. 静态分析与断言

  * **cxref**：生成 C 源码交叉引用文档。
  * **cflow**：生成函数调用树（`cflow main.c`）。
  * **splint**：静态检查隐患（`splint -strict debug0.c`）。
  * **assert.h**：运行时契约检查（`assert(ptr != NULL)`；发布版定义 `NDEBUG` 可禁用）。

  ### 4. 性能剖析（gprof）

  编译与链接都必须带 `-pg`：

  ```bash
  gcc -Wall -pg -O2 TestGprof.c -o TestGprof
  ./TestGprof                 # 生成 gmon.out
  gprof -b TestGprof gmon.out > analysis.out
  ```

  常用过滤参数：`-b`（精简说明）、`-a`（忽略 `static` 函数）、`-p`（仅 flat profile）、`-P`（去掉 flat profile）、`-q`（仅 call graph）、`-Q`（去掉 call graph）。

  ### 5. 内存检测（Valgrind）

  Bash

  ```shell
  valgrind --leak-check=full --show-leak-kinds=all -v ./checker
  ```

  相比基础的 `--leak-check=yes`，`full` 能更完整地定位泄露来源与越界读写。

  ### 6. 运行栈回溯与地址反查（backtrace + addr2line）

  - **程序内打印调用栈**：`backtrace()` + `backtrace_symbols()`（配合 `gcc -g -rdynamic` 效果更完整）。
  - **地址转源码行号**：

  ```
  objdump -d -C a.out | grep -A20 "<main>:"
  addr2line -e a.out -f -p -s 0x401136
  ```