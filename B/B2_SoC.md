# git基本操作

## 1）创建/切换/删除 分支

```bash
git branch               #查看所有分支/查看当前分支*
git status               #查看当前分支
git checkout 分支名       #切换到某个分支/Hash的前4位，即可创建一个对应的新分支
git checkout -b 分支名    #创建某个分支
git branch -D 11a4       #删除叫11a4的分支
```

## 2）操作分支

### a.查看分支内容

```bash
git log                          #查看新的提交信息
git status                       #查看文件有哪些变化
git diff                         #更直观的看有哪些变化
git show 11a4:semu.c >> 11a4.c   #查看11a4分支下的semu.c文件，并且存储到11a4.c文件里
```

==绝对不要==使用这个读档，==比这个存档新的所有记录都将被删除==，这意为着不能随便回到"将来"了.

```bash
git reset --hard 2faa0         #绝对不要使用这个读档
```

### b.给分支添加新文件

``` bash
git add (文件名)file.c         #把当前文件存到暂存区
git add .                     #把所有改动过的文件存到暂存区
git reset HEAD minirv32       #清除刚刚提交该分支的文件
git status                    #再次确认文件列表
git commit                    #把暂存区所有文件提交到永久区，会进入vim进行编辑
git commit --allow-empty      #这样允许提交没做任何修改的相同文件
git commit  文件名1 文件名2     #把暂存区的2个文件提交到永久区
git commit -m                 #把暂存区所有文件提交到永久区，不会进入vim，直接提交编辑内容
```

### c.合并分支（待测试）

```bash
git checkout master               #先切换到主分支
git merge 11a4（要合并的分支名）     #合并11a4到master，但不删除11a4
```

## 3）自己的常用git指令

```bash
git add 文件(夹)名  #把当前文件存到暂存区
git switch tracer-ysyx  # 切换仓库
git restore .      #丢弃主仓库当前所有未git commit的修改（就是红色的）
git restore --staged . #清除暂存区
git restore --staged homework/Two_way_switch/obj_dir/Vtop* #清除暂存区中某个特定的文件
git rm --cached -f nemu/tools/capstone/repo  #删除暂存区的某个文件夹
git ls-tree tracer-ysyx #查看分支tracer-ysyx的目录
git ls-tree tracer-ysyx:homework #查看tracer-ysyx分支下文件夹homework的目录
cat scripts/pdk/icsprout55.tcl  #获取该tcl文件

#提交错分支的话，这样可以纠正
git switch tracer-ysyx  # 切换到最终需要提交到的分支下
git cherry-pick b6eb88(错误提交的Hash编号) 
```



# 批处理测试

```shell
make ARCH=riscv32e-ysyxsoc run ALL="char-test" -j
make ARCH=riscv32e-npc run ALL="recursion crc32 if-else shift" -j
# 所有测试程序的集合 -j8
make ARCH=riscv32e-npc run ALL="recursion crc32 if-else shift unalign bit add hello-str bubble-sort movsx leap-year add-longlong max quick-sort fib shuixianhua div pascal mul-longlong select-sort sum fact wanshu dummy prime switch sub-longlong goldbach load-store to-lower-case string mov-c min3 matrix-mul mersenne" -j8
make ARCH=riscv32-nemu run ALL="recursion crc32 if-else shift unalign bit add hello-str bubble-sort movsx leap-year add-longlong max quick-sort fib shuixianhua div pascal mul-longlong select-sort sum fact wanshu dummy prime switch sub-longlong goldbach load-store to-lower-case string mov-c min3 matrix-mul mersenne" -j8
```

需要命令里面不要`-e $(ELF_FILE)`和`-v`，以及关闭`sdb`，其他的无所谓：

```makefile
run: insert-arg
	$(MAKE) -C $(NPC_HOME) ISA=$(ISA) run ARGS="-t -d -w -b $(NPCFLAGS)" IMG=$(IMAGE).bin 
        #-e $(ELF_FILE)(ftrace) 
        #-v(vga) -t(itrace & mtrace) -w(wtrace) -b(no sdb) -d(difftest)
```

最大可以一次并行`-j`14个测试文件，但是15个会闪退，可能是内存上限，可以依靠`-j4`或者`-j8`来规定最大并行数量。



# 从一堆 Warning 里挖出 Error

`Verilator` 默认会把所有 warning 都打出来，把真正的 error 淹没。下面几招可以把 error 单独揪出来。

方法 1：把输出重定向到文件，再 `grep`（最直接）

```bash
make ARCH=riscv32e-npc run ALL=dummy > build.log 2>&1
# 然后 只看错误
grep -nE "%Error|error:|undefined reference|Error [0-9]" build.log
```

写法 2：一边跑一边过滤，只显示错误

```bash
make ARCH=riscv32e-npc run ALL=dummy 2>&1 | grep -E "%Error|error:|undefined reference|Exiting due"
```

------



# B2-`SoC`计算机系统

## ysyxSoC

### `ysyxSoC`介绍

`ysyxSoC`包含的外围设备和相应的地址空间.

| 设备           | 地址空间                  |
| -------------- | ------------------------- |
| CLINT          | `0x0200_0000~0x0200_ffff` |
| SRAM           | `0x0f00_0000~0x0fff_ffff` |
| UART16550      | `0x1000_0000~0x1000_0fff` |
| SPI master     | `0x1000_1000~0x1000_1fff` |
| GPIO           | `0x1000_2000~0x1000_200f` |
| PS2            | `0x1001_1000~0x1001_1007` |
| MROM           | `0x2000_0000~0x2000_0fff` |
| VGA            | `0x2100_0000~0x211f_ffff` |
| Flash          | `0x3000_0000~0x3fff_ffff` |
| ChipLink MMIO  | `0x4000_0000~0x7fff_ffff` |
| PSRAM          | `0x8000_0000~0x9fff_ffff` |
| SDRAM          | `0xa000_0000~0xbfff_ffff` |
| `ChipLink MEM` | `0xc000_0000~0xffff_ffff` |
| Reserved       | 其他                      |



### 接入`ysyxSoC`

​	访问设备的一些变化：

 - 1）访问设备`x bit`会造成不同的状态机

   之前是仿真从内存读出设备数据，一次性读出`32bit`，不会修改设备内容；但是在真实的设备中，读出数据是会修改设备状态的，比如读出data后设备会清除该data，所以读出`4bit`或者`16bit`造成的状态机是完全不同的，此时需要<u>**按照设备寄存器的约定**</u>来访问设备。

- 2）`AXI4-Lite`总线无法实现访问 `x bit`.

  > 因为其AR通道中没有足够的信号用于编码读取长度信息, 设备只能认为实际访问的数据位宽与`AXI4-Lite`总线的数据位宽相同. （摘录于讲义`B2`）

- 3）完整的`AXI`总线协议可以实现 访问 `x bit`.

  个人感觉`arsize`/`awsize`信号和 `rmask`/`wmask`非常类似。

  > 完整的`AXI`总线协议通过`arsize`/`awsize`信号来指示实际访问的数据位宽, 同时引入"窄传输"的概念, 用于指示"实际数据位宽小于总线数据位宽"的情况. （摘录于讲义`B2`）



#### Q：接入`ysyxSoC`

> [!IMPORTANT]
>
> 依次按照以下步骤将`NPC`接入`ysyxSoC`:
>
> - [x] 3.将`ysyxSoC/perip`目录及其子目录下的所有`.v`文件加入`verilator`的`Verilog`文件列表
>
> - [ ] 4.将`ysyxSoC/perip/uart16550/rtl`和`ysyxSoC/perip/spi/rtl`两个目录加入`verilator`的include搜索路径中
>
>   - 具体如何加入, 请RTFM(`man verilator`或`verilator`的官方手册)
>     - 如果你从来没有查阅过`verilator`有哪些选项, 我们建议你趁这次机会认真阅读一下`man`中的`argument summary`, 你很可能会发现一些新的宝藏
>
> - [x] 5.在`verilator`编译选项中添加`--timescale "1ns/1ns"`和`--no-timing`
>
> - [x] 6.将`ysyxSoC/build/ysyxSoCFull.v`加入`verilator`的`Verilog`文件列表
>
> - [x] 7.将`ysyxSoCFull`模块(在`ysyxSoC/build/ysyxSoCFull.v`中定义)设置为`verilator`仿真的顶层模块
>
> - [x] 8.将`ysyxSoC/build/ysyxSoCFull.v`中的`ysyx_00000000`模块名修改为你的处理器的模块名
>
>   - 注意, 你的处理器模块不应该包含之前作为习题的`AXI4-Lite`接口的`SRAM`和`UART`, 我们将使用`ysyxSoC`中的存储器和UART替代它们
>    - 但你的处理器模块应该包含CLINT, 它将作为流片工程中的一个模块, `ysyxSoC`不包含它
>
> - [x] 9.在仿真的`cpp`文件中加入如下内容, 用于解决链接时找不到独立和`mrom_read`的问题
>
>   ```cpp
>   extern "C" void flash_read(int32_t addr, int32_t *data) { assert(0); }
>    extern "C" void mrom_read(int32_t addr, int32_t *data) { assert(0); }
>   ```
>
> - [x] 10.在仿真环境的`main`函数中仿真开始前的位置加入语句`Verilated::commandArgs(argc, argv);`, 用于解决运行时`plusargs`功能报错的问题
>
> - [x] 11.通过`verilator`编译出仿真可执行文件
>
>   - 如果你遇到了组合回环的错误, 请自行修改你的`RTL`代码
>
> - [x] 12.尝试开始仿真, 你将观察到代码进入了仿真的主循环, 但`NPC`无有效输出. 我们将在接下来解决这个问题
>
> `ysyxSoC`中还有一些代码检查相关的步骤说明, 但你后续还要改进`NPC`, 因此我们将要求你在考核前再进行代码检查. 如果你感兴趣, 目前开展代码检查的工作亦可, 我们不做强制要求.



##### bug-1：如何任意调用 `DPI`函数 ？

**问1**：`ysyxSoCFull.v` 和 `ysyx_00000000.v`中的`main.cpp`的关系是什么？调用的先后关系，有点混乱，调用`ysyxSoCFull.v` 后， 先`ysyx_00000000.v`还是`main.cpp`，为什么？

答1：**`.v` 文件本身在运行时不会"被调用"**。它们在编译期被 `Verilator` **翻译**成一个 C++ 类 `VysyxSoCFull`。运行时真正跑的是这个类的实例和 `main.cpp` 里写的 C++ 代码。

所以运行期的调用顺序是：

```tex
main() ──► top->eval() ──► VysyxSoCFull::eval() ──► 各子模块 eval()（包括 ysyx_00000000）
   ▲                                                      │
   └────────────────── 结果写回 top->... ◄────────────────┘
```



**问2**：怎么在 `CPP` 端读取注册在 `ysyx_00000000.v`中的 `DPI`函数 ？

答2：需要访问 正确`DPI`作用域(scope)下的 `DPI` 函数，才能正确访问。

比如`DPI`函数`get_sel()`是在`DPI`作用域(scope): `TOP.cpu.exeute` 下注册的，那么就只能通过这个scope来访问`get_sel()`.

- Q：如何获取所有`DPI`作用域(scope)下的 `DPI` 函数 ？

- A：运行 `Verilated::scopesDump(); Verilated::scopesDump();` 作用：把仿真器内部所有已注册的 `DPI` 作用域(scope)以及每个作用域下导出的 `DPI` 函数，全部打印到标准输出。

  ```
  // ysyx_00000000.v 在 ysyxSoCFull.v 中的模块名叫cpu
  SCOPE 0x6239d19404f0: TOP.ysyxSoCFull.asic.cpu.cpu
     DPI-EXPORT ...: get_IR
     DPI-EXPORT ...: get_ftrace_wrapper
     DPI-EXPORT ...: get_pc
     DPI-EXPORT ...: get_reg_wen
     DPI-EXPORT ...: get_sel
  ```

三个函数作用比较：

| 函数                             | 类比                                           |
| :------------------------------- | :--------------------------------------------- |
| `Verilated::scopesDump()`        | 打印一份"所有房间的门牌号清单"                 |
| `svGetScopeFromName(scope_name)` | 拿着门牌号，找到对应房间的钥匙（但还没进去）   |
| `svSetScope(scope)`              | 用钥匙打开门，走进去（之后你就在这个房间里了） |

```cpp
// 获取所有作用域scopedpi函数的名字，以及对应其域下的dpi函数名字
Verilated::scopesDump(); 
svScope scope = svGetScopeFromName(SCOPE_NAME);// 找到该作用域
svSetScope(scope);  // 进入该域
```

------



##### AXI4总线

下面按 **写事务（3个通道）** 和 **读事务（2个通道）** 整理 `AXI4` 的完整信号列表。

---

###### 写事务通道

**1. 写地址通道 (AW)**

| 信号       | 方向  | 位宽                | 说明                                                         |
| :--------- | :---- | :------------------ | :----------------------------------------------------------- |
| `AWID`     | 主→从 | 可配置（如4/8 bit） | 写事务ID，用于乱序完成                                       |
| `AWADDR`   | 主→从 | 32/64 bit           | 写突发的起始地址                                             |
| `AWLEN`    | 主→从 | 8 bit               | 突发长度，实际拍数 = `AWLEN` + 1（最大256拍）                |
| `AWSIZE`   | 主→从 | 3 bit               | 每拍传输的数据字节数（2^AWSIZE）                             |
| `AWBURST`  | 主→从 | 2 bit               | 突发类型：00=FIXED, 01=INCR, 10=WRAP                         |
| `AWLOCK`   | 主→从 | 1 bit               | 独占访问锁（AXI4简化为1位，仅支持独占传输）                  |
| `AWCACHE`  | 主→从 | 4 bit               | 缓存属性（Bufferable/Cacheable/Read-allocate/Write-allocate） |
| `AWPROT`   | 主→从 | 3 bit               | 保护属性（特权/安全/指令or数据）                             |
| `AWQOS`    | 主→从 | 4 bit               | 服务质量（QoS）                                              |
| `AWREGION` | 主→从 | 4 bit               | 区域标识，用于多从设备场景                                   |
| `AWUSER`   | 主→从 | 可配置              | 用户自定义信号                                               |
| `AWVALID`  | 主→从 | 1 bit               | 写地址与控制信息有效                                         |
| `AWREADY`  | 从→主 | 1 bit               | 从设备准备好接收写地址                                       |

**2. 写数据通道 (W)**

| 信号     | 方向  | 位宽        | 说明                         |
| :------- | :---- | :---------- | :--------------------------- |
| `WDATA`  | 主→从 | 32~1024 bit | 写入的数据                   |
| `WSTRB`  | 主→从 | 数据位宽/8  | 字节写选通，指示哪些字节有效 |
| `WLAST`  | 主→从 | 1 bit       | 标记写突发的最后一拍         |
| `WUSER`  | 主→从 | 可配置      | 用户自定义信号（AXI4新增）   |
| `WVALID` | 主→从 | 1 bit       | 写数据有效                   |
| `WREADY` | 从→主 | 1 bit       | 从设备准备好接收写数据       |

**3. 写响应通道 (B)**

| 信号     | 方向  | 位宽   | 说明                                                 |
| :------- | :---- | :----- | :--------------------------------------------------- |
| `BID`    | 从→主 | 可配置 | 写响应ID，必须与对应AWID一致                         |
| `BRESP`  | 从→主 | 2 bit  | 写响应状态：00=OKAY, 01=EXOKAY, 10=SLVERR, 11=DECERR |
| `BUSER`  | 从→主 | 可配置 | 用户自定义信号（AXI4新增）                           |
| `BVALID` | 从→主 | 1 bit  | 写响应有效                                           |
| `BREADY` | 主→从 | 1 bit  | 主机准备好接收写响应                                 |

---

###### 读事务通道  

**4. 读地址通道 (AR)**

| 信号        | 方向  | 位宽                | 说明                                   |
| :---------- | :---- | :------------------ | :------------------------------------- |
| ✅`ARID`     | 主→从 | 可配置（如4/8 bit） | 读事务ID，用于乱序完成                 |
| `ARADDR`    | 主→从 | 32/64 bit           | 读突发的起始地址                       |
| ✅`ARLEN`    | 主→从 | 8 bit               | 突发长度，实际拍数 = ARLEN + 1         |
| ✅`ARSIZE`   | 主→从 | 3 bit               | 每拍传输的数据字节数                   |
| ✅`ARBURST`  | 主→从 | 2 bit               | 突发类型：00=FIXED, 01=`INCR`, 10=WRAP |
| ✅`ARLOCK`   | 主→从 | 1 bit               | 独占访问锁                             |
| ✅`ARCACHE`  | 主→从 | 4 bit               | 缓存属性                               |
| ✅`ARPROT`   | 主→从 | 3 bit               | 保护属性                               |
| ✅`ARQOS`    | 主→从 | 4 bit               | 服务质量                               |
| ✅`ARREGION` | 主→从 | 4 bit               | 区域标识                               |
| ✅`ARUSER`   | 主→从 | 可配置              | 用户自定义信号                         |
| `ARVALID`   | 主→从 | 1 bit               | 读地址与控制信息有效                   |
| `ARREADY`   | 从→主 | 1 bit               | 从设备准备好接收读地址                 |

**5. 读数据通道 (R)**

| 信号     | 方向  | 位宽        | 说明                                                        |
| :------- | :---- | :---------- | :---------------------------------------------------------- |
| ✅`RID`   | 从→主 | 可配置      | 读数据ID，必须与对应ARID一致                                |
| `RDATA`  | 从→主 | 32~1024 bit | 读出的数据                                                  |
| `RRESP`  | 从→主 | 2 bit       | 读响应状态：00=OKAY, 01=`EXOKAY`, 10=`SLVERR`, 11=`DECERR`. |
| ✅`RLAST` | 从→主 | 1 bit       | 标记读突发的最后一拍                                        |
| ✅`RUSER` | 从→主 | 可配置      | 用户自定义信号（`AXI4`新增）                                |
| `RVALID` | 从→主 | 1 bit       | 读数据有效                                                  |
| `RREADY` | 主→从 | 1 bit       | 主机准备好接收读数据                                        |

---

###### 几个关键点

- **`RLAST` 和 `WLAST`** 是 `AXI4` 突发传输的核心信号，用于标记一次突发传输的最后一拍。`AXI4-Lite` 没有这两个信号，因为不支持突发。
- **`RID` 和 `BID`** 必须与对应的 `ARID` / `AWID` 保持一致，从设备据此告知主机“这是哪个事务的数据/响应”。
- **`AWLOCK` 在 `AXI4` 中简化为 1 bit**，因为 `AXI4` 不再支持锁定传输（locked transfer），仅保留独占传输（exclusive transfer）。
- **`AWQOS`、`AWREGION`、`WUSER`、`BUSER`、`RUSER`** 是 `AXI4` 新增的信号，`AXI3`中没有。

---

###### 🔗 中文参考链接

- **官方手册（ARM）**：搜索 “`AMBA AXI`and ACE Protocol Specification”，需注册 ARM 账号下载，第五章 “Channel signals” 有完整信号表格。
- **博客总结**：
  - [深入AXI4总线-[二]架构](https://cloud.tencent.cn/developer/article/1650799) — 五个通道的信号分类讲解，适合对照理解。
  - [Xilinx FPGA AXI4总线（三）——握手机制、通道依赖性](https://cloud.tencent.cn/developer/article/1813651) — AXI4 与 AXI4-Lite 通道信号对比。
  - [AXI Cheatsheet (GitHub)](https://github.com/rajesh-s/axi_cheatsheet) — 一页纸速查表，信号分组清晰。



#### Q: 在`ysyx-SoC`中输出第一个字符

> [!IMPORTANT]
>
> 你需要:
>
> 1. 根据ysyxSoC中的设备地址空间约定, 以及UART手册(在`ysyxSoC/perip/`下的相关子目录中)中输出寄存器的地址, 来填写上述C代码中的`?`处, 使代码可以正确访问输出寄存器来输出一个字符
> 2. 通过`gcc`和`objcopy`命令编译`char-test`, 并将ELF文件中的代码节单独抽取到`char-test.bin`中
> 3. 修改仿真环境的相关代码, 读入`char-test.bin`并将其作为MROM的内容, 然后正确实现`mrom_read()`函数, 使其根据参数`addr`返回MROM中相应位置的内容
>
> 如果你的实现正确, 仿真过程将会在终端输出一个字符`A`.
>
> Hint: 如果你不知道如何通过`gcc`和`objcopy`命令实现上述功能, 你可以参考"一生一芯"某节课的视频或课件. 如果你不知道应该参考哪一节课, 我们建议你把所有视频和课件都查看一遍, 相信这能帮助你补上很多你还不了解的知识点.

答：这道题本质是测试`ysyx-SoC`的串口是否可以正常运行。

我直接把`char-test.c`直接加入了`cpu-tests`测试集中，所以没有`gcc`和`objcopy`命令实现。在运行过程中主要发现2个问题：1）`difftest`的检测时机和实现方式；2）`IFU`和`LSU`模块何时发起`arValid`和`awValid`.

##### bug-1：`difftest`的检测时机和实现方式

我此时实现`difftest`是把`nemu`的基地址改为了`MROM_BASE`；检测时机不对，导致呈现出`npc`比`nemu`慢一拍。

![image-20261008162641481](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261008162641481.jpg)

问题看起来是第一条指令总是执行2遍，导致两边错拍，但是其实是检测是位置不对：

![image-20261019213453926](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261019213453926.jpg)

只要是`reset`不为0时，进行`difftest`就可以：

```c++
while (get_reg_wen() != 0) single_cycle();
while (get_reg_wen() == 0) single_cycle();
single_cycle();
if (difftest_enabled() && top->reset != 0) difftest_step();
```



##### bug-2：`IFU`和`LSU`模块何时发起`Valid`？

这是实现总线时，我个人对于`AXI4`总线规定的一个误区。

避免死锁和活锁的两条核心准则：

1. **`VALID` 不依赖于 `READY`**（避免死锁）。
2. **`VALID` 一旦有效，必须保持到握手成功**（避免活锁）。

所以我就认为`arValid`一旦拉高，必须等到 R 通道完成时才能恢复为0，但是其实在`arReady`拉高后，就相当于 AR 事务握手成功，此时`arValid`就可以恢复为0；`awValid` 和 `wValid` 同理，只是两者需要注意先后顺序。下面是`LSU`在`IDLE`状态的大框架，注意必须后检测地址合法，不然中途组合逻辑`Mem_addr`内存地址可能改变而导致卡住：

```verilog
// AW
if (!lsu_awValid) begin
    if (addr_able && wen) begin
        if (!addr_able) $fatal(1, "[Mem_addr read ERROR] AXI4-Lite decerr time=%0t", $time);
        lsu_awValid <= 1;
        ...
    end
end else if (lsu_awReady) // 握手成功
    lsu_awValid <= 0;

// W
if (!lsu_wValid) begin
    if (addr_able && wen) begin
        if (!addr_able) $fatal(1, "[Mem_addr read ERROR] AXI4-Lite decerr time=%0t", $time);
        lsu_wValid <= 1;
        ...
    end
end else if (lsu_wReady) begin // 握手成功
    lsu_wValid <= 0;
    if (!lsu_awValid) begin  // W 完成且 AW 也已完成才跳
        ......
    end
end
```



##### bug-3：sw指令的Mem_addr不合法？

此时发生了sw指令卡住了，不执行，原因是`Mem_addr`不在范围内：

![image-20261019215635026](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261019215635026.jpg)

尽管我非常难以相信，但是这个确实是因为我直接把char-test加到AM测试`cpu-tests`内部了，但是没有改重定位，所以导致生成的内存地址还是依照`MROM`来生成的，故超出范围，而且`MROM`也不能改，所以直接写下一道题“为`ysyxSoC`添加AM运行时环境“。



#### Q：（待定）去掉换行也能输出

> [!IMPORTANT]
>
> 上述`char-test`在输出字符`A`之后, 还输出一个换行符. 尝试仅仅输出字符`A`而不输出换行符, 你应该会观察到仿真过程连字符`A`都不输出了. 但如果每次输出一个字符之后都紧接着输出一个换行符, 打印出的信息将很难阅读.
>
> 为了解决这个问题, 你只需要给verilator传递一个选项. 尝试根据你对这个问题的理解, 通过RTFM找到并添加这个选项. 如果你添加了正确的选项, 你将会看到即使上述程序仅输出单个字符`A`, 也能成功输出.
>
> Hint: PA讲义已经在好几处讨论过相关问题了. 如果你对此没有任何印象, 我们建议你重新仔细阅读讲义的每一处细节来查缺补漏.



## 更实用的`SoC`

注意：由于成本问题，`SRAM`的范围是`0x0f00_0000~0x0f00_1fff`, 大小是`8KB`, `NPC`不应该访问这部分空闲的地址空间。



### 为`ysyxSoC`添加AM运行时环境

#### bug复盘：关于第一条指令执行2遍

##### 第一次复盘

bug出现背景：

- `AXI4`总线；必答题Q：`ysyxsoc`测试串口，构建新的AM环境；
- 实现总线握手：主设备模块有4个状态：IDLE，DELAY，R_WAIT，W_WAIT；
- 总线桥`Xbar`有三个状态：IDLE，`X_RUN_IFU` ，`X_RUN_LSU`；



###### 1）复位reset

**bug-1：如果是`reset(2)`,那么复位的时刻不恰当，导致指令重复执行**

<img src="https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261023182730957.jpg" alt="image-20261023182730957" style="zoom:150%;" />

```C++
reset(int n); // 复位
cycle(int n); // 复位后恢复
```

复位位置：在`int main(…) `内部，在开始运行第一条指令之前；

结论：`AXI4` 总线状态机复位需要多拍，所以 n 至少为 10,甚至可以更高。

![image-20261023183907083](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261023183907083.jpg)



###### 2）Valid的拉高和恢复

**bug-2：`IFU`和`LSU`模块在执行同一条指令期间内多次拉高`Valid`.**

![image-20261023185216079](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261023185216079.jpg)

出现这个bug的主要原因是实现总线时，我对于`AXI4-Lite`总线规定的一个误区。

避免死锁和活锁的两条核心准则：

1. **`VALID` 不依赖于 `READY`**（避免死锁）；
2. **`VALID` 一旦有效，必须保持到握手成功**（避免活锁）。

![123](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/123.jpg)

综上我就认为`arValid`一旦拉高，必须等到 R 通道完成时才能恢复为0，但是其实在`arReady`拉高后，就相当于 AR 事务握手成功，此时`arValid`就可以恢复为0；`awValid` 和 `wValid` 同理，只是两者需要注意先后顺序。

下面是`LSU`在`IDLE`状态的伪代码，仅供参考：

```verilog
IDLE: begin
    // AW
    if (!lsu_awValid) begin
        if (addr_able) $fatal(...);
        lsu_awValid <= 1;
        ...
    end else if (lsu_awReady) // 握手成功
        lsu_awValid <= 0;
    ...
end
```



###### 3）bug-3：第一条指令被执行2次

若是` IR <= io_master_rdata;` ，

```verilog
X_IFU_RUN: begin  // X_IFU_RUN = 2'h01
    // IFU 读事务完成（R 通道握手）
    if (ifu_rValid && ifu_rReady) begin
        if (ifu_rResp == 2'b00) begin
            IR <= io_master_rdata; // IR需要等一个时钟周期才有效
            xbar_state <= X_IDLE;
        end 
    end
```

那么，IR就会被延迟一次，执行2遍第一条指令：

![image-20261023193422518](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261023193422518.jpg)

修改：`io_master_rdata` 直接传给 `IDU`模块 进行译码。



###### 4）其他设计

`ifu_addr` 和 `pc` 赋值：`ifu_addr` 是 `reg` 还是 组合逻辑，都不影响；

`Simple_pc_wen` 必须在当前指令执行期间拉高，拉高代表当前指令执行将在下一个时钟周期结束后稳定；



###### 第一次复盘总结

这样修改虽然可以运行成功，但是删除了`IR`，这样可能会影响后续的执行，所以要把`IR`加回去。



##### <a id="second-review"></a>第二次复盘

假设程序是：

```
0x20000000: A  addi  s0, x0, 0       (sel = 0xc)
0x20000004: B  auipc t0, 0           (sel = 0xa)
0x20000008: C  addi  t0, t0, 0xcc    (sel = 0xc)
```

我的寄存器组就在`EXU`模块内部，就是执行完直接就可以写入，我现在的问题是`pc`变化不对，第一条指令是`addi`，执行前是`pc=0x20000000`，取出并赋值 `IR` 后，`pc+4`,执行完`addi`，`pc`再一次+4, 应该加一次就够了，非要加2次。

`snpc`和`pc`是组合逻辑，`pc_wen`等于 `ifu_handshake_done`, 取出来并赋值`IR`后，`pc <= snpc`, 此时`snpc`就变为了`snpc + 4,` 也就是`pc+8`, 执行完`addi`后，需要写入寄存器，写入寄存器的`reg_wen` 也是 `ifu_handshake_done`，这时候新的`pc`（即`pc+4`）已经取出了下一条指令，与时此时执行`ifu_handshake_done =1`, 写入寄存器和 `pc <= snpc` 同时被执行了一遍。此时 `pc=pc+8` ,但是执行完第一条指令应该为 `PC+4`, 这就不对了。



###### 旧设计

只看阶段就是一个很标准的两段重叠：

|         指令         | ①                             | ②                                                     | ③                                                      | ④                                                     |
| :------------------: | ----------------------------- | ----------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------- |
| **A** @ `0x20000000` | **IF** 取 A `pc = 0x20000000` | **ID/EX/WB** `addi` 应 `0x20000000` 实 `0x20000004` ✗ | —                                                      | —                                                     |
| **B** @ `0x20000004` | —                             | **IF** 取 B `pc = 0x20000004`                         | **ID/EX/WB** `auipc` 应 `0x20000004` 实 `0x20000008` ✗ | —                                                     |
| **C** @ `0x20000008` | —                             | —                                                     | **IF** 取 C `pc = 0x20000008`                          | **ID/EX/WB** `addi` 应 `0x20000008` 实 `0x2000000c` ✗ |
| **D** @ `0x2000000c` | —                             | —                                                     | —                                                      | **IF** 取 D `pc = 0x2000000c`                         |



###### 修改方案

删除取指/执行重叠，改为串行化 取指 → 等待提交 → 下一次取指：

- `IFU` 取到指令后，**等当前指令 commit 完成后再开始下一次取指**
- 取指完成时锁存当前指令地址到 `ir_pc`
- `EXU` 中所有当前指令 PC 相关计算全部使用 `ir_pc`
- 用显式的 `commit` 驱动 PC 更新、寄存器写回、`IFU` 放行

###### 新设计

| 指令（自己的地址）   | ①                                                        | ②                                                            | ③                           | ④                                                            |
| -------------------- | -------------------------------------------------------- | ------------------------------------------------------------ | --------------------------- | ------------------------------------------------------------ |
| **A** @ `0x20000000` | **IF** 取 A `pc=0x20000000` 沿：`IR←A, ir_pc←0x20000000` | **ID/EX/`WB`** `ir_pc=0x20000000` ✓ 沿：`Reg←wdata, pc←0x20000004` | —                           | —                                                            |
| **B** @ `0x20000004` | —                                                        | —                                                            | **IF** 取 B `pc=0x20000004` | **ID/EX/`WB`** `ir_pc=0x20000004` ✓ 沿：`Reg←wdata, pc←0x20000008` |

当前设计是**完全串行化**的：取指 → 等待提交 → 下一次取指，没有取指/执行重叠，所以也不需要 flush 逻辑。



以一条普通 ALU 指令为例（结合 `IFU.v`、`top.v`）：

|           时刻           |       `IFU` 状态        | 发生的事情                                                   |
| :----------------------: | :---------------------: | :----------------------------------------------------------- |
|           `T0`           |        `R_WAIT`         | 控制信号更新 `ifu_rValid && ifu_rReady && ifu_rResp`（即 `ifu_handshake_done`）为 1 |
|       `T0` 上升沿        | `R_WAIT -> WAIT_COMMIT` | 1）top 执行 `ir_pc <= pc`、`ir_valid <= 1`；<br />2）`Xbar` 执行 `IR <= rdata`； |
| `T1`（WAIT_COMMIT 期间） |      `WAIT_COMMIT`      | 1）`IDU` 根据新的`IR`译码出新的 `sel`,`imm`等；<br />2）`EXU` 用 `ir_pc` 组合计算 `dnpc/snpc/wdata`；<br />3）控制信号更新 `commit = ir_valid` 为 1 |
|       `T1` 上升沿        |  `WAIT_COMMIT -> IDLE`  | 1）`Reg[waddr] <= wdata`写寄存器等；<br />2）`if(commit) pc <= snpc`更新`PC`；<br />3）控制信号更新`ir_valid <= 0`；<br />`IFU` 回 `IDLE` `ifu_state <= IDLE;` |

所以：

1. **`ir_pc` 是在 `R_WAIT` 握手成功那一拍（`ifu_handshake_done`）保存的**，和 `Xbar` 锁存 `IR` 是同一个边沿。也就是说，它不是等到 `WAIT_COMMIT` 才保存，而是进入 `WAIT_COMMIT` 的同一个边沿就已经锁好了 `ir_pc` 和 `IR`。
2. 到 `commit` 为 1 的那个上升沿时，**寄存器写回、`CSR/ebreak`、`pc <= snpc`、`ir_valid <= 0`、`IFU` 回到 `IDLE` 全部发生在同一拍**。

对 load/store，`WAIT_COMMIT` 会停多拍，因为 `commit = ir_valid && (mem_op ? lsu_handshake_done : 1'b1)` 要等 `LSU` 握手完成；但最终也是在同一拍完成 `Reg <= lsu_rdata` 和 `pc <= snpc`。



###### 和你之前版本的区别

严格来说，“`pc` 更新和写 reg 在同一拍”在旧版里也是成立的（都在 `ifu_handshake_done` 那一拍）。真正的变化有两点：

- **解耦了“取指地址”和“当前指令地址”**：
  旧版只有 `pc`，它既是 `IFU` 的取指地址，又被 `EXU` 拿来算 `auipc/jal/jalr/branch`。取指握手时 `pc` 就已经 +4，所以当这条指令还在 `IR` 里执行时，`pc` 已经指向下一条，导致 PC 相关计算全部多 4，顺序执行时看起来就是一条指令推进了两次 `pc+4`。
  新版把当前指令地址冻结在 `ir_pc`（取指握手时锁存），所有 PC 相关运算都改用 `ir_pc`。
- **`pc` 的更新时机从“取指完成”推迟到“commit”**：
  现在 `pc <= snpc` 只在 `commit` 那拍发生，而且 `IFU` 在 `WAIT_COMMIT` 里等 `commit` 后才回 `IDLE` 发起下一次取指，所以`pc` 每条指令只推进一次，`pc` 在整个 `WAIT_COMMIT` 期间始终等于 `ir_pc`。

也就是说，当前设计是**完全串行化**的：取指 → 等待提交 → 下一次取指，没有取指/执行重叠，所以也不需要 flush 逻辑。

`ir_pc` 目前其实和 `pc` 在指令执行期间数值相同，但它把“这条指令自己的地址”显式表达出来了，以后如果要做预取/流水重叠，继续用 `ir_pc` 就是对的。



###### 第二次复盘总结（重点）

唯一额外出现的问题：`AXI4`总线在`LSU`和`SOC`通信的时候，`LSU`的`AW`事务被多次来回拉高拉低，导致无法进入`B`事务，原因是：

- 先判断 `aw_valid`，在判断 `b_valid`
- 判断拉高 `aw_valid` 的条件是：只要`aw_valid==0`，则拉高
- 再检测到` if (aw_valid && aw_ready) `后，还原 `aw_valid=0`

于是就导致来回进入`AW`，而无法进入B事务。

修改：还原 `aw_valid=0`的时机变为 响应B事务时和 `b_valid=0`一起还原，其余的依旧是当成两个独立的事务。

其实这2个事务分开写，还是一起写的情况不一定，需要具体分析，前面我使用 取指/执行重叠 的时候，就需要写成两个完全独立的事务，但是变为 串行化后，就需要考虑一起 `valid` 还原。

------

#### Q：为`ysyxSoC`添加AM运行时环境

> [!IMPORTANT]
>
> 添加一个`riscv32e-ysyxsoc`的新AM, 并按照上述方式提供`TRM`的`API`. 添加后, 将`cpu-tests`中的`dummy`测试编译到`riscv32e-ysyxsoc`, 并尝试在`ysyxSoC`的仿真环境中运行它.
>
> Hint: 为了完成这个任务, 你需要一些链接的知识. 如果你不熟悉, 可以参考"一生一芯"相关的视频和课件.

A：

##### 启动的完整过程

Makefile 调度编译和链接；

###### 编译 / 链接

**宿主机（仿真器）线**：

```tex
verilator 翻译 .v → .h/.cpp：ysyxSoCFull.v/... + 外设 + csrc/*.cpp
        ↓
g++ 编译链接 → 生成 C++ 类 obj_dir/VysyxSoCFull（含所有子模块寄存器、组合逻辑）
        ↓
生成可执行文件 ./obj_dir/VysyxSoCFull
```

在链接阶段，只有代码，没有电路实例。

**客户机（裸机程序）线**：

`start.S`、`trm.c` 编译成 `.o`；再根据`linker.ld` 把多个`.o` 链接 成**一个可执行文件** `IMG`。

> [!TIP]
>
> 在`linker.ld` 内部标记 `ENTRY(_start)` 并把 `.text` 放到 `MROM`（`0x20000000`）。

在链接阶段，只有代码，没有电路实例。



###### 装入 + 加载

（一）**宿主机（`x86`）先运行 `csrc/main.cpp` 的 `main()`**：

先由 OS 加载仿真器可执行文件 `./obj_dir/VysyxSoCFull`，进入**宿主机** `csrc/main.cpp` 的 `main()`：

1. 解析参数（`IMG`、`NEMU_SO`）；
2. **读入 `IMG`**：把由 `start.S + trm.c + dummy.c` 编译链接好的 RISC-V 镜像读进宿主机内存。
3. **装载到仿真内存**：按 LMA 把 `IMG` 的字节铺进仿真器的 MROM 内存模型（`0x20000000` 起）。
4. **实例化硬件**：`new VysyxSoCFull`（此时只是建出电路对象，所有寄存器/子模块有初值）。
5. **开机/复位并跑时钟**：拉有效 `reset` 若干周期 → 释放 `reset` → 循环翻转 `clk` 并调用 `eval()`，这才是让硬件真正跑起来。
6. **监控**：检查 `PC`、捕获 `ebreak`、跑 `DiffTest` 等。



（二）**硬件跑起来以后，仿真机开机（内部 RISC-V CPU 开始工作）**：

1.  `PC` 从 `MROM` 的 `0x20000000` 取指；
2.  依次执行仿真机翻译好的`IMG` 里的机器码：`start.S:_start` → 设栈/搬 `.data`/清 `.bss` → `call _trm_init` → `trm.c` → `int main()` → `dummy.c` → `halt(ret)` .
3.  宿主机监视器捕获 `ebreak`，结束仿真。



**注意：执行的第一条机器指令，是 `start.S` 汇编出来的那条机器指令（`_start`），而不是我调用的 C 程序翻译出的第一条机器指令。**

------

###### 区分不同的`main()`

疑问：`trm.c` 里面调用的 `main()`和`csrc/main.cpp` 的 `main()`是同一个函数吗？

答：完全不一样。

| 对比               | `csrc/main.cpp` 的 `main()`                                  | `trm.c` 里调用的 `main()`                             |
| :----------------- | :----------------------------------------------------------- | :---------------------------------------------------- |
| **运行在哪**       | 宿主机（`x86` Linux 进程）                                   | 仿真器里的 RISC-V CPU（`NPC`）                        |
| **谁编译的**       | 宿主机 `g++`（随 `Verilator` 一起）                          | 仿真机 RISC-V 交叉编译器                              |
| **生成什么**       | `obj_dir/VysyxSoCFull` 可执行文件                            | 裸机镜像 `IMG`（`.elf`/`.bin`）                       |
| **什么时候跑**     | `./obj_dir/VysyxSoCFull` 启动时                              | 硬件复位 → `start.S` → `_trm_init`                    |
| **干什么**         | 加载 `IMG` 到 `MROM`、`new VysyxSoCFull`、翻转 `clk`、`eval()`、监控 `ebreak`/`DiffTest`. | 运行用户 C 程序主体（如 `dummy`、`hello` 的输出逻辑） |
| **谁调用它**       | 宿主机 OS 的启动代码（`_start` / `libc`）                    | `trm.c` 的 `_trm_init()`                              |
| **返回后发生什么** | 仿真结束，宿主机进程退出                                     | 返回给 `_trm_init`，然后 `halt(ret)` 执行 `ebreak`    |

可以理解为：

- 宿主机先运行`csrc/main.cpp`的 `main()`，**只负责把 `IMG` 装进仿真内存并驱动 `Verilator` 仿真**，
  - 驱动 `Verilator` 仿真：把整个`IMG`加载到 `MROM`中，再模拟时钟，实例化，让硬件跑起来后，相当于把仿真机开机
  - 启动仿真机后，仿真机再运行 `start.S -> trm.c -> dummy.c` 翻译成的 `IMG`.
- **宿主机是 `x86`，`IMG` 是 `RISC-V` 机器码，宿主机 `CPU` 不能直接执行`IMG` **。

------

##### 重定位

###### `linker.ld`的作用

**在链接时做两件事：**

1. **分配各段的` VMA / LMA`**：代码放 `MROM`，`.data` 的 `VMA` 在 `SRAM`、`LMA` 在 `MROM`，`.bss` 只在 `SRAM`；
2. **定义符号**：`_data_lma`(MA)、`_data_start`(SA)、`_data_size`(LEN)、`_stack_top`、`_bss_start/_end`，并标记入口地址 `ENTRY(_start)`。

不复制任何东西，`linker.ld`只分配地址、定义符号。

复制 `.data`、清零 `.bss` 是 `start.S` 在运行时、跳 `main` 之前做的。



**修改`link.ld`,完成重定位**

分布主要原则：不要产生冲突，覆盖等情况。

a.主要是放置变量——把需要在运行指令时用的变量放到可读写寄存储器`SRAM`中，`MROM`不可写。下面是四个段的类型和特点，重新安排位置就是完成重定位：

| 段        | 内容                                 | 有初值？     | 占 bin 文件？         | 运行时地址     | 需要清零/拷贝？                     |
| :-------- | :----------------------------------- | :----------- | :-------------------- | :------------- | :---------------------------------- |
| `.text`   | 机器指令                             | —            | ✅ 占                  | `MROM`（只读） | 不用                                |
| `.rodata` | 只读数据（`const`、字符串字面量）    | ✅ 有         | ✅ 占                  | `MROM`（只读） | 不用                                |
| `.data`   | **有非零初值**的全局/静态变量        | ✅ 有         | ✅ 占（初值存 `MROM`） | `SRAM`（可写） | **`start.S` 从 `MROM` 拷到 `SRAM`** |
| `.bss`    | **无初值或初值为 0** 的全局/静态变量 | ❌ 无（全 0） | ❌ **不占**            | `SRAM`（可写） | **`start.S` 清零**                  |



b.竟然有自己的语法`.ld`！下面代码中是对`.data`重定位：

```tex
.data : { *(.data*) } > sram AT> mrom
                          ^^^^  ^^^^^^^
                          VMA    LMA(放.data的初值)
                          运行时  烧录时
```

------

###### 什么是 `VMA` / `LMA` ？

 `VAM` ：程序运行时被访问变量的地址；

 `LMA` ：变量的初值字节在 `bin` 镜像里的地址，`start.S` （即 `bootloader`）时，会把 `LMA` 里面需要复制到 `SRAM` 的数据（即.data）复制到 `SRAM` ，生成新的 `VMA` ；

`.data` 的 `VMA` 在 `SRAM`、`LMA` 在 `MROM`，所以需要搬；`.text` 的` VMA=LMA` 在 `MROM`，所以不用搬。**<u>上述两者与 `MMU` 的虚拟/物理地址无关。</u>**



下面是各个段的 `LMA` 和 `VMA` 进行对照

| 段        | 运行地址 `VMA` | 初值地址 `LMA` | 需要搬吗       |
| :-------- | :------------- | :------------- | :------------- |
| `.text`   | `MROM`         | `MROM`         | ❌ 原地执行     |
| `.rodata` | `MROM`         | `MROM`         | ❌ 只读，原地读 |
| `.data`   | **`SRAM`**     | **`MROM`**     | ✅ 必须搬       |
| `.bss`    | `SRAM`         | 无             | ✅ 清零，不搬   |

把 bin 烧录 / 加载到 `MROM`（或仿真器按 `LMA` 把 `bin` 铺到 `MROM`），于是 `MROM` 的布局：

```
MROM (0x20000000 ~ 0x20001000)
┌────────────────────────────┐ 0x20000000
│ .text 指令                  │
├────────────────────────────┤ 0x20000100
│ .rodata                    │
├────────────────────────────┤ 0x20000120
│ 64 00 00 00   ← a=100 初值  │  ← 这个物理地址 = LMA = _data_lma
└────────────────────────────┘

SRAM (0x0f000000 ~ 0x0f002000)
┌────────────────────────────┐ 0x0f000000
│ ???? ???? ???? ????        │  ← 上电是垃圾值，a 的 VMA 在这
└────────────────────────────┘
```

运行 `start.S` 后， `SRAM` 的布局，即 `VAM`：

```
SRAM (0x0f000000 ~ 0x0f002000, 8K)
┌─────────────────────────┐ 0x0f000000
│ .data                   │  ← 有初值的全局变量（start.S 从 MROM 复制来）
├─────────────────────────┤ _data_end
│ .bss                    │  ← 无初值/初值 0 的全局变量（start.S 清零）
├─────────────────────────┤ _bss_end
│     (16字节对齐填充)      │
├─────────────────────────┤ _heap_start  ← 堆起点,16字节对齐
│                         │
│      堆 (向上增长)       │  ← malloc 分配
│            ↓            │
│─────────────────────────│_stack_end = _stack_top - 0x400
│            ↑            │
│      栈 (向下增长)       │  ← 函数调用栈
├─────────────────────────┤ _stack_top = _pmem_end
└─────────────────────────┘ 0x0f002000
```

------

###### 修改 `start.s`

简单的来说，就是按照`ld`的设置：

- 拷贝 `.data` 段：把`LMA`里面的`.data`的内容挪到 `VMA` 里面；
- 清零 `.bss` 段：初始化都为零，避免垃圾值。

其他注意点：

**保证 $0 为零**

```asm
_start:
  mv s0, zero 
```

**设置栈指针**

```asm
  la sp, _stack_pointer
```

`_stack_pointer` 也是链接脚本定义的（通常指向一段预留 `SRAM` 的末尾，栈向下增长）。这一句之后，C 才有资格被调用。



###### `sw`生成的地址范围？

根据`ld`来定义 `LMA` 和 `VMA` ，机器指令在运行时会使用 `VMA` 的地址，所以`sw` / `load` 生成或者使用的地址都是 `VMA` 的地址。

|      |         `VMA`（`> sram`）         |           `LMA`（`AT> mrom`）            |
| :--: | :-------------------------------: | :--------------------------------------: |
| 含义 | 程序**运行时**访问 `.data` 的地址 | `.data` 的**初值**在镜像文件里存放的地址 |
|  值  |            `SRAM_BASE`            |               `MROM_BASE`                |
| 谁用 |   运行时 `sw`/`lw` 访问全局变量   |       `start.S` 启动时拷贝的源地址       |

------

#### Q：无法运行的测试

> [!NOTE]
>
> 尝试在`ysyxSoC`中运行`cpu-tests`中的`fib`, 你将发现运行失败. 尝试阅读提示信息, 你觉得应该如何解决这个问题?

A：我可以正常运行，问了下AI，这个C程序主要是测试是否解决了`MROM`不可写的问题，在运行时把 `.data` 的 `VMA` 搬运到可写的 `SRAM` 中。

![image-20261225103129629](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261225103129629.jpg)



#### Q：重新添加`DiffTest`

> [!IMPORTANT]
>
> 我们新增了 `MROM` 和 `SRAM`, 接下来一段时间我们都会在 `MROM` 和 `SRAM` 上运行程序. 但目前 `NEMU` 并没有 `MROM` 和 `SRAM`, 如果我们在 `DiffTest` 的时候跳过 `MROM` 和 `SRAM` 和访问, 将会跳过所有指令的执行, 使得 `DiffTest` 将无法起到预期的作用.
>
> 为了重新添加 `DiffTest`, 你需要在 `NEMU` 中添加 `MROM` 和 `SRAM`, 并在 `NPC` 的仿真环境初始化 `DiffTest` 时, 将 `MROM` 中的内容同步到 `NEMU` 中, 然后检查在 `MROM` 中执行的每一条指令.
>
> 你可以按照你的想法修改 `NEMU` 的代码, 但我们还是建议你尽量不添加新的 `DiffTest API`, 框架代码提供的 `DiffTest API` 已经足够实现上述功能了.

A：我把`mrom`和`sram`合成了一个`12KB`的数组，转化地址就在一个宿主机内数组 `pmem[ ]` 的内部转化，并没有添加新的`difftest`的`API`.

`nemu`的宿主机数组 `pmem[ ]` 的布局：

```tex
pmem (0x0000 ~ 0x3000, 4KB + 8KB = 12KB)
┌─────────────────────────┐ 0x0    -> 0x20000000
│                         │ 
│        MROM(4KB)        │← MROM
│                         │
├─────────────────────────┤ 0x1000 -> 0x20000004
│                         │ 0x1001 -> 0x0f000000
│                         │  
│                         │
│        SRAM(8KB)        │← SRAM
│                         │
│                         │
│                         │
└─────────────────────────┘ 0x2000 -> 0x0f002000
```

1）在设置中，把 `nemu` 的基地址改为 `0x20000000`，模拟`MROM`。

2）修改 `ISA`<===> 电路地址 相互转化的逻辑。

修改相关文件`paddr.c`以及`paddr.h`的内容：

在`guest_to_host(...)`，地址转化：`nemu` -> 宿主机，根据`ISA`地址来划分`MROM`和`SRAM`，

- 加载`IMG`时，`ISA`在 [`MROM_BASE`, `MROM_TOP`] 选择载入到宿主机数组`pmem[]`的前`4KB`.
- 遇到`ISA`在 [`SRAM_BASE`, `SRAM_TOP`] 选择载入到宿主机数组`pmem[]`的 后`8KB`.

在`host_to_guest(...)`，地址转化：宿主机 -> `nemu` ，根据`pmem[ ]`地址来划分`MROM`和`SRAM`，

- 在前`4KB`，则为`MROM`.
- 在后`8KB`，则为`SRAM`.

3）修改溢出判断函数`in_pmem(addr)`

此时的`addr`只能是`ISA`地址，因为是指令调用 `paddr_read(…)`  —–> `in_pmem(addr)` 

只要`addr` 的范围在 `MROM` 和 `SRAM`之间，那么就没有溢出。



**检测访存指令**

利用的是单独对比`addr`，`rdata`和`wdata`，并没有从soc中取值，而是依靠指令上下来验证是否成功存入`soc`。



**Bug**：我需要在`npc`执行完一条指令`sw`或者`load`后对比内存，使用`DPIC`来取出`mem_addr`, 但是这个值是动态的，`LSU`和`SOC`握手完成后，再返回执行`difftest`，`mem_addr`此时就会变成0,只有中间值才是正确的`mem_addr`, 我要如何取得正确的`mem_addr`呢？

**Answer**：我是在握手成功时，就把所有的 `req_addr` , `req_rdata`等都变为0，所以最后对比的都是`0`。修改：不在握手成功时都改为零，而是等下一条访存指令覆盖相关的 `req_`，反正非访存指令也不使用 `req_`，故不产生影响。



####  Q：让`NPC`抛出`Access Fault`异常

> [!NOTE] 
>
> 尽管这不是必须的, 我们建议你在`NPC`中添加`Access Fault`的实现. 在系统运行发生意外导致访问了未分配的地址空间, 或者设备返回错误时, `ysyxSoC`可以通过`AXI`的`resp`信号传递相关的错误信息. 即使程序未启动`CTE`, 也可以让`NPC`在发生这些事件时跳转到地址`0`, 让你感觉到程序运行不正常. 相比于放过这些错误事件让`NPC`继续运行, 这也许能帮助你节省大量的调试时间.

A：

##### `AXI4` 中的`Resp`

`Resp`有四个值，这四个值同时出现在读响应通道 **`rResp[1:0]`** 和写响应通道 **`bResp[1:0]`** 中。

| 编码 |     名称     |                        含义                        |
| :--: | :----------: | :------------------------------------------------: |
| `00` |  **`OKAY`**  |   正常访问成功；**在独占访问失败时也返回 OKAY**    |
| `01` | **`EXOKAY`** |       独占访问成功（Exclusive Access OKAY）        |
| `10` | **`SLVERR`** | 从设备错误：请求到达了从设备，但从设备无法正确完成 |
| `11` | **`DECERR`** |   解码错误：互联/仲裁器找不到该地址对应的从设备    |

`AXI4` 与 `AXI4-Lite` 的区别：**`AXI4-Lite` 不支持 `EXOKAY` 响应**。

在`Xbar.v`总线桥中添加了，对于收到`soc`的`resp`四个值，作出的不同的处理：

```verilog
X_IFU_RUN: begin  // X_IFU_RUN = 2'h01
          // IFU 读事务完成（R 通道握手）
          if (ifu_rValid && ifu_rReady) begin
            if (ifu_rResp == 2'b00) begin
             ...
            end else if (ifu_rResp == 2'b10) begin
              $fatal(1, "[AXI4 slverr] 从设备无法正确完成 time=%0t", $time);
            end else if (ifu_rResp == 2'b11) begin
              $fatal(1, "[AXI4 decerr] 找不到对应的从设备 time=%0t", $time);
            end else if (ifu_rResp == 2'b10) begin
              $fatal(1, "[AXI4 exokey] 独占访问成功 time=%0t", $time);
              end
          end
        end
```



### 内存访问测试

#### Q：通过`mem-test`测试内存访问

> [!IMPORTANT]
>
> 在`am-kernels`中编写一个新的程序`mem-test`, 完成上述内存测试功能. 如果检查数据时发现不一致, 就通过`halt()`结束`mem-test`的运行.
>
> 一些提示:
>
> 1. 目前程序的全局变量分配在`MROM`中, 因此你的程序不能包含对全局变量的写入操作
> 2. `printf()`的代码较复杂, 调用`printf()`可能会使程序大小超过`MROM`空间, 而且其中还包含不少访存操作, 甚至有可能包含对全局变量的写入, 因此目前我们不推荐通过`printf()`打印信息, 不过`DiffTest`, `trace`和波形应该足够帮助你排除bug
> 3. 为了避免编译优化带来的影响, 你需要想办法确认程序在运行过程中确实执行了预期的访存操作

A：

按字节编制：往每个内存单元中 存入 每个内存单元的首地址 & `0xff`；

按`16bit`编址：往每个内存单元中 存入 每个内存单元的首地址 & `0xffff`；

按`32bit`编址：往每个内存单元中 存入 每个内存单元的首地址 & `0xffffffff`；

按`64bit`编址：往每个内存单元中 存入 每个内存单元的首地址 & `0xffffffffffffffff`；

根据讲义，以8字节为例：

> 测试分两步, 第一步是依次向各个内存区间写入相应数据, 第二步是依次从各个内存区间中读出数据, 并检查是否与之前写入的数据一致. 可分别通过8位, 16位, 32位, 64位的写入方式重复上述过程.

第一步是依次向各个内存区间写入相应数据：

```C
*(volatile uint8_t *)a = (uint8_t)(a & 0xff);
```

第二步是依次从各个内存区间中读出数据

```C
(uint8_t) b = *(volatile uint8_t *)a;
```

检查是否与之前写入的数据一致

```C
check(b == (a & 0xff));
```

对C语言语法稍作总结：

`volatile` 避免被优化，确保每次取值都是生成 store/load 指令来完成的，而不是从寄存器里面取出来的；

```C
volatile uint8_t a = (uint8_t)(a & 0xff);
```

`uintptr_t`，无符号数类型，能把指针无损变为整数，再变回指针：

```C
uintptr_t start = (uintptr_t)heap.start;
```

a先变一个字节内存单元的指针`(uint8_t *)`，再变通过`*`指向该地址的内存单元：

```C
*(volatile uint8_t *)a
```



##### 智能的链接过程

> [!NOTE]
>
> 你已经在`klib`中实现了`printf()`, 但如果没有在`mem-test`中调用`printf()`, 链接后的可执行文件确实不包含`printf()`的代码. 这种智能的链接方式能够在存储器空间有限的情况下避免生成不必要的代码,
>
> 你知道目前的链接流程中有哪些相关的步骤或选项来实现上述功能吗?

###### 机制一：静态库 `.a` + 按需抽取

机制 1 只能做到“没引用的 `.o` 不抽”，**做不到“抽出来的 `.o` 里没用的函数再删掉”**。

GNU `ld` 对 **归档文件**`.a` 的规则是：

> 只从归档里抽取“被当前未解析符号引用到”的成员 `.o`，其余成员根本不参与链接。



###### 机制二：`-ffunction-sections` + `--gc-sections`

```shell
CFLAGS  += -ffunction-sections -fdata-sections
LDFLAGS += -Wl,--gc-sections
```

在`ysyx`中有使用这种机制：

```shell
Yang@yyl-Ubuntu:~/ysyx/ysyx-workbench$ grep -rn -e "--gc-sections" \
  ~/ysyx/ysyx-workbench/abstract-machine/Makefile \
  ~/ysyx/ysyx-workbench/abstract-machine/scripts/
/home/Yang/ysyx/ysyx-workbench/abstract-machine/scripts/spike.mk:14:LDFLAGS   += --gc-sections -e _start
/home/Yang/ysyx/ysyx-workbench/abstract-machine/scripts/platform/nemu.mk:14:LDFLAGS   += --gc-sections -e _start
/home/Yang/ysyx/ysyx-workbench/abstract-machine/scripts/platform/npc.mk:18:LDFLAGS   += --gc-sections -e _start
/home/Yang/ysyx/ysyx-workbench/abstract-machine/scripts/platform/soc.mk:17:LDFLAGS   += --gc-sections -e _start
/home/Yang/ysyx/ysyx-workbench/abstract-machine/scripts/platform/logisim.mk:9:LDFLAGS   += --gc-sections -e _start
```



###### 具体实例

机制一：

- `mem_test.c` 如果调用了 `puts`，就会把 `stdio.o` 抽出来，其余的`.o`不抽取；
- `printf` 即使没调用，也**跟着 `stdio.o` 一起被链进去了**；
- `printf` 带格式解析、`vsnprintf` 等，可能几 KB，`MROM` 只有 `4K`，很容易 overflow。

机制二：

-  `stdio.o` 被抽出来后，`printf` 的 section 若没被可达性分析碰到，就被删掉，只留 `puts`.



同时，通过硬件层面也可以测试内存的好坏。



### 支持全局变量的写入操作

#### Q：通过`bootloader`将数据段加载到内存

> [!IMPORTANT]
>
> 根据上述内容, 在`TRM`调用`main()`函数前, 将数据段加载到`SRAM`, 从而支持后续代码写入全局变量. 如果你的实现正确, 你应该能成功运行`cpu-tests`中除`hello-str`外的所有测试.
>
> 一些提示:
>
> 1. `bootloader`的加载过程可以通过汇编代码编写一些简单循环来实现, 也可以在C代码中调用`memcpy()`等函数
> 2. 链接脚本的编写可以参考[官方文档](https://sourceware.org/binutils/docs/ld/index.html)
>    - 为了强迫大家仔细RTFM, 我们在上述介绍中忽略了一个你有可能已经想到的小细节, 这个细节已经在官方文档中提到, 即使你真的没想到, 也可以通过仔细阅读文档来得知
> 3. 可以通过`--print-map`选项查看`ld`如何进行链接

关于修改`ld`文件，前面已经完成，可以参考 [重定位](#重定位)。

##### 1）`ld`关键改动

| 改动                          | 作用                                                         |
| :---------------------------- | :----------------------------------------------------------- |
| `.bss (NOLOAD)`               | 告诉链接器 `.bss` 只在 `SRAM` 占 `VMA`，不生成文件内容、不归入 `PT_LOAD` 的 `LMA` |
| `.data` 增加 `*(.sdata*)`     | 收掉 `.sdata.str1` 这类小数据孤儿段                          |
| `.rodata` 增加 `*(.srodata*)` | 防止小只读数据变成孤儿段                                     |
| `KEEP(*(entry))`              | 防止 `--gc-sections` 把入口段回收掉                          |



##### 2）关于 `sh / sb` 指令

核心前提：**<u>内存地址`Mem_addr`低 2 bit 必须清零，保证对齐。</u>**`store`指令：准备好`wdata`和 `Mem_addr`，然后存到内存中。

在`AXI4`总线为中，需要额外考虑`wstrb`：`wstrb`是指 `data` 的字节位置；`Mem_addr[1:0]`是指代表位置对应的数值，以二进制形式表达出来。写入的时候，`soc`会根据`wstrb`仅仅写入`wdata`的某几个字节，其余的字节不进行写入。`wdata`需要根据`Mem_addr[1:0]`来判断写入哪一个字节，再进行移位置或者相与，以及根据`Mem_addr[1:0]`来生成`wstrb`.

`sh / shu` 指令

| `Mem_addr[1:0]` | 是否合法 `sh` | `WSTRB` | `WDATA lane` |
| :-------------: | :-----------: | :-----: | :----------: |
|      `00`       |   ✅ 低半字    | `0011`  |   `[15:0]`   |
|      `01`       |   ❌ 非对齐    |    —    |      —       |
|      `10`       |   ✅ 高半字    | `1100`  |  `[31:16]`   |
|      `11`       |   ❌ 非对齐    |    —    |      —       |

`sb / sbu` 指令

| `Mem_addr[1:0]` | `WSTRB` | 数据 `lane` |
| :-------------: | :-----: | :---------: |
|      `00`       | `0001`  |   `[7:0]`   |
|      `01`       | `0010`  |  `[15:8]`   |
|      `10`       | `0100`  |  `[23:16]`  |
|      `11`       | `1000`  |  `[31:24]`  |

例1：译码后得到的指令为`sb`指令，`Mem_addr[1:0]=01`，取出的数据为`0x12345678`，意味着需要写入编号为 `1` 的字节（有 `4` 个合法编号的字节），于是`wstrb=0010B`，`wdata`经过位移变为`0x00005600`.

例2：译码后得到的指令为`sh`指令，`Mem_addr[1:0]=10`，取出的数据为`0x12345678`，意味着需要写入编号为 `2` 的字（有 `2` 个合法编号的字节），于是`wstrb=1100B`，`wdata`经过位移变为`0x12340000`.



##### 3）关于 `store` 指令的`Difftest`

思路：由于`npc`无法高效地从`soc`取得内存数据，与`nemu`进行对比，于是仅仅对比当前特定字节/字。

**<u>地址对齐后</u>**，从`nemu`取得`wdata`，然后根据`Mem_addr[1:0]`进行位移得到特定字节/字，`npc`的`wdata`同理，然后再进行对比。



##### 4）关于 `lbu / lb / lhu / lh` 指令

核心前提，**<u>内存地址`Mem_addr`低 2 bit 必须清零，保证对齐。</u>**

`load`指令：根据对齐后的`Mem_addr`，从内存中取出`rdata`，然后存到`GPRs`中。

在`AXI4`总线为中，不需要额外考虑`rmask`，该总线中没有：只需要根据`Mem_addr[1:0]` 进行移位，移动到低16 bit 或者 低8 bit 得到 `rdata`。



### 通过串口输出

#### Q：实现`putch()`

> [!IMPORTANT]
>
> 仿照上文的`char-test`, 通过向`UART16550`写入字符, 实现`putch()`的功能. 实现后运行`hello`程序, 如果你的实现正确, 你将看到`NPC`输出若干字符.
>
> 不过你发现`NPC`并没有输出全部字符, 尽管这并不是我们所期望的, 但目前来说这是预期行为, 我们接下来将会修复这个问题.

A：`UART 16550` 范围 `0x1000_0000~0x1000_0fff`

##### 认识 UART 16550 的两个寄存器

| 偏移 | 寄存器                                 | 作用                    |
| :--- | :------------------------------------- | :---------------------- |
| `+0` | **`THR`**（Transmit Holding Register） | 写这里 = 发送一个字符   |
| `+5` | **`LSR`**（Line Status Register）      | 读这里 = 查看 UART 状态 |

**`LSR` 的 `bit 5`（第 6 bit）叫 `THRE`（Transmit Holding Register Empty）**：

- `THRE = 1`：THR 为空，**可以写新字符**
- `THRE = 0`：THR 里还有字符没发完，**此时写会覆盖/丢失**

```c
void putch(char ch) {
  volatile uint8_t *lsr = (volatile uint8_t *)(UART16550_BASE + 5);
  volatile uint8_t *thr = (volatile uint8_t *)(UART16550_BASE + 0);
  while (!(*lsr & 0x20));
  *thr = ch;
}
```



#### Q：观察`NPC`输出的行为

> [!IMPORTANT]
>
> 尝试修改`hello.c`的代码, 增加或减少字符串的长度, 观察`NPC`输出字符串的行为. 根据你的观察, 你猜测原因可能是什么?
>
> 这个问题更本质的提问方式是: 你是否了解"程序在`ysyxSoC`中输出一个字符"的每一处细节? 尽管我们接下来就会公布答案, 愿意挑战的同学可以先暂停往下阅读, 尝试`RTFSC`梳理其中的每一处细节, 毕竟通过自己的探索获得答案能收获更大的成就感.

A：下面是我编写的`hello.c`,

```C
#include "trap.h"

#define UART_BASE 0x10000000
#define UART_TX   0x00
int main() {
	int n = 100;
	while(n--){
  		*(volatile char *)(UART_BASE + UART_TX) = 'h';
  		*(volatile char *)(UART_BASE + UART_TX) = 'e';
  		*(volatile char *)(UART_BASE + UART_TX) = 'l';
  		*(volatile char *)(UART_BASE + UART_TX) = 'l';
  		*(volatile char *)(UART_BASE + UART_TX) = 'o';
  		*(volatile char *)(UART_BASE + UART_TX) = '\n';
	} //while (1);
}
```

输出如下：

```shell
hello
hello
hell✅ HIT GOOD!
ebreak() called, simulation will stop.
test list [1 item(s)]: hello
[         hello] PASS
```



#### Q：正确实现串口的初始化

> [!IMPORTANT]
>
> 你需要在`TRM`中添加代码, 设置串口的除数寄存器. 由于`ysyxSoC`本质上还是一个仿真环境, 没有串口接收端, 也没有电气特性的概念, 因此目前可随意设置上述除数, 不必担心误码率的问题. 当然, 在真实的芯片中, 除数寄存器的设置是需要仔细考量的. 此外, 我们也会在后续实验内容中接入一个串口终端来进行更多的测试.
>
> 具体如何设置除数, 你可以RTFM了解`UART IP`的功能, 也可以`RTFSC`, 结合`UART16550`寄存器的`RTL`实现, 帮助你理解设置的除数如何工作.

A：

##### 1） `UART16550` 的地址 0/1 是复用的

###### a）`UART16550` 的模式 0

```tex
========================================================================================================
模式 0：DLAB = 0  (LCR 的 bit7 = 0) —— 正常访问模式
========================================================================================================
 偏移     偏移     软件访问   名称      访问  bit7    bit6    bit5    bit4    bit3    bit2    bit1    bit0
(二进制)  (十进制)
--------------------------------------------------------------------------------------------------------
 000b      0      uart[0]   RBR(R)     R   [  		RBR[7:0]：接收缓冲器 / RX FIFO 出口（8位数据）         ]
                            THR(W)     W   [  		THR[7:0]：发送保持器 / TX FIFO 入口（8位数据）         ]
--------------------------------------------------------------------------------------------------------
 001b      1      uart[1]   IER        RW  [  0   |  0   |  0   |  0   | EDSSI |  ELSI | ETBEI | ERBFI ]  (中断使能)
--------------------------------------------------------------------------------------------------------
 010b      2      uart[2]   IIR(R)     R   [ FIFO使能[7:6]|  0   |    中断ID[3:1]       |   0   |中断挂起(0=有/1=无)]
                            FCR(W)     W   [ 触发级别[7:6] |  0   |  0  |  DMA  |  清TX |  清RX  |使能FIFO]
--------------------------------------------------------------------------------------------------------
 011b      3      uart[3]   LCR        RW  [ DLAB |  BC  |  SP  |  EP  |  PE  |  SB  |    字长[1:0] (11=8bit) ]
                                               ^
                                               +-- bit7 = 0; 地址 0/1 是 THR/RBR 和 IER
--------------------------------------------------------------------------------------------------------
 100b      4      uart[4]   MCR        RW  
--------------------------------------------------------------------------------------------------------
 101b      5      uart[5]   LSR        R   [FIFO错| TEMT | THRE |  BI  |  FE  |  PE  |  OE  |  DR  ]  (线路状态)
                                                            		^
                                                            		+-- bit5 THRE=1：TX FIFO 有空位，putch() 等这一位
--------------------------------------------------------------------------------------------------------
 110b      6      uart[6]   MSR        R   
--------------------------------------------------------------------------------------------------------
 111b      7      uart[7]   SCR        RW  
========================================================================================================
```



###### b）`UART16550`的模式 1

```
========================================================================================================
模式 1：DLAB = 1  (LCR 的 bit7 = 1) —— 除数锁存模式（写 uart[3] (LCR) = 0x80 进入）
========================================================================================================
  偏移     偏移     软件访问   名称      访问  bit7    bit6    bit5    bit4    bit3    bit2    bit1    bit0
(二进制)  (十进制)
--------------------------------------------------------------------------------------------------------
 000b      0       uart[0]   DLL      RW  [                    除数低字节 DLL[7:0]                   ]  (原 RBR/THR 暂不可用)
--------------------------------------------------------------------------------------------------------
 001b      1       uart[1]   DLH      RW  [                    除数高字节 DLH[7:0]                   ]  (原 IER 暂不可用)
--------------------------------------------------------------------------------------------------------
 010b      2       uart[2]   IIR(R)   R   [ 同模式0：中断标识寄存器 IIR ]                            (不受 DLAB 影响)
                             FCR(W)   W   [ 同模式0：FIFO 控制寄存器 FCR ]
--------------------------------------------------------------------------------------------------------
 011b      3       uart[3]   LCR      RW  [  DLAB  |  BC  |  SP  |  EP  |  PE  |  SB  |    字长[1:0] (11=8bit) ]
                                               ^
                                               +-- bit7 = DLAB = 1：地址 0/1 已切换为 DLL / DLH
--------------------------------------------------------------------------------------------------------
 100b      4       uart[4]   MCR      RW  [ 同模式0：Modem 控制 ]                                   (不受 DLAB 影响)
--------------------------------------------------------------------------------------------------------
 101b      5       uart[5]   LSR      R   [FIFO错| TEMT | THRE |  BI  |  FE  |  PE  |  OE  |  DR  ]  (线路状态)
                                                            ^
                                                            +-- bit5 THRE=1：TX FIFO 有空位，putch() 等这一位
                                          [ 同模式0：线路状态，bit5 仍是 THRE ]     				  (不受 DLAB 影响)
--------------------------------------------------------------------------------------------------------
 110b      6       uart[6]   MSR      R   [ 同模式0：Modem 状态 ]                                  (不受 DLAB 影响)
--------------------------------------------------------------------------------------------------------
 111b      7       uart[7]   SCR      RW  [ 同模式0：暂存寄存器 ]                                   (不受 DLAB 影响)
========================================================================================================
```

------

##### 2）初始化后输出流程

```text
uart_init():
  （初始模式 0）
  进入模式 1 ：uart[3] = 0x80,DLAB=1 → 写 DLL=1 / DLH=0 → 
  切回模式 0 ：uart[3] = 0x03,DLAB=0 和 8N1 → 使能/清空 FIFO
        ↓
波特率发生器开始按 D={DLH,DLL} 产生 enable 脉冲
        ↓
 enable 推动 uart_transmitter 从 TX FIFO 取数据、再串行发送
        ↓
putch():
  while(!(LSR & 0x20)) 等 THRE=1（FIFO 有空间）
  写 THR
        ↓
FIFO 不会再长期满，字符不会丢，能输出完整字符串
```



###### 第 1 步：切到模式 1 ，设置除数D

```C
uart[3] = 0x80;   // 切到模式 1 :设置uart[3](LCR) 的 bit7 (DLAB)=1
uart[0] = 0x01;   // DLL = 1
uart[1] = 0x00;   // DLH = 0
```

`uart[3] = 0x80 = 1000_0000b` 



**为什么要切换模式1 ？**

因为是 **`UART16550` 的地址 0/1 是复用的**，，只有在切换到模式 `1` 时，`uart[0]` 才为 `DLL`，`uart[1]`才为 `DLH` .

- 地址 `3` (即`uart[3]`) 是 **`LCR`（Line Control Register）**。
- `LCR` 的 **`bit7` 是 `DLAB`（Divisor Latch Access Bit）**。
- 当 DLAB=1 时：
  - 地址 `0`  (即`uart[0]`) 变成 **`DLL`（除数低 8 位）**
  - 地址 `1`  (即`uart[1]`) 变成 **`DLH`（除数高 8 位）**

标准 16550 的 `uart[3] (LCR)` 8 位定义：

|        位        |      名称       |                       作用                        |
| :--------------: | :-------------: | :-----------------------------------------------: |
| <u>**bit 7**</u> | <u>**DLAB**</u> | <u>Divisor Latch Access Bit（除数锁存访问位）</u> |
|      bit 6       |      `BC`       |            Break Control（发送 break）            |
|      bit 5       |      `SP`       |                   Stick Parity                    |
|      bit 4       |      `EP`       |                    Even Parity                    |
|      bit 3       |      `PE`       |             Parity Enable  （校验位）             |
|      bit 2       |      `SB`       |      Stop Bits（0=1位，1=1.5/2位）（停止位）      |
|   `bit [1:0]`    |     `BITS`      |      数据位：`00`=5，`01`=6，`10`=7，`11`=8       |



**为什么需要设置 除数D ？**

1）产生 脉冲 `enable` **16 倍波特率采样脉冲（baud tick）**：

- 硬件里的波特率发生器根据 \(D\) 计数，每数完 \(D\) 个时钟产生一个 `enable` 脉冲，送给 `uart_transmitter` / `uart_receiver`。

- 想边写边取走 `uart16550` 上的数据，就需要`enable` ：

  ```
  enable <—— D={DLH,DLL}产生  <———  模式1设置DLH,DLL  <—— 需要写uart[3] LSR
  						     ↓
  						 设置波特率	
  ```

2）设置波特率

- 波特率 和 除数D 的 关系

  - 两个寄存器拼成 16 位除数 \(D = \{DLH, DLL\}\)。

  - UART 内部用 **16 倍波特率过采样时钟**，波特率关系为：
    $$
    \text{baud} = \frac{f_{\text{clk}}}{16 \times D}
    $$

  - 如果想让波特率为115200，那么D需要设置为27

    > 形如`115200 8N1`等方式来描述一组参数配置, 它表示波特率是115200

  - 除数D 越小，波特率越大。

    > 除数越小, 波特率越大, 传输速率越快, 但受电气特性的影响, 误码率也越高, 字符传送成功的概率越低; 相反, 除数越大, 波特率越小, 传输速率越慢, 软件等待的时间也越长. 

------

###### 第2步：切回模式 0 ，实现写入串口+初始化参数

```C
uart[3] = 0x03;   // LCR: DLAB=0 + 8N1
```

1）要实现写入 `uart16550`，就需要 在模式 0 写入 `THR`

- 复位后 `DLAB`=0，此时：
  - 地址 `0` = `RBR`/ `THR`（读写数据）
  - 地址 `1` = IER（中断使能）

```
 写入 THR <—— 切回模式 0 <—— 写入 uart[3] LSR 的bit 7 为 0
 						 ↓
					 设置字符长度，校验位等，即8N1
```

2）初始化参数

> 形如`115200 8N1`等方式来描述一组参数配置, 它表示波特率是115200, 字符长度是8位, 不带校验位, 1位停止位.

`8N1` 是 `uart[3] = 0000_0011b`，表示：

- **8**：`8` 位数据位
- **N**：`No parity`，无校验
- **1**：`1` 位停止位

------

###### 第 3 步：配置并清空 FIFO

本质是初始化，且清除垃圾值。

```c
uart[2] = 0x07;   // FCR: 使能 FIFO + 清空 RX/TX FIFO
```

**如何实现全部取完串口数据，不溢出丢字符 ？**

利用 `putch` 轮询 `uart[5] (LSR)`  的 bit 5（`lsr5r`，`THRE`），当 `lsr5==1`时，可以在串口写入，而 `lsr5==1`由 `tf_count==0` 且 `thre_set_en==1` 共同决定。

```shell
uart_regs.v:603:assign lsr5 = (tf_count==5'b0 && thre_set_en);  // transmitter fifo is empty
```



**设置`tf_count`的大小**

- 作用：计数当前串口的 `data` 剩余个数

- 地址 `2` 写操作是 **`FCR`（FIFO Control Register）**。
- `0x07 = 0000_0111b`：
  - bit 0 = 1：**使能 FIFO**；
  - bit 1 = 1：**清空接收 FIFO**；
  - bit 2 = 1：**清空发送 FIFO**。
- 使能 FIFO 后进入 16550 FIFO 模式。
- 清空 FIFO 保证启动时 `tf_count=0`，避免残留数据占满队列；



**`tf_count`如何变化**

```tex
uart_transmitter发生器 --(enable = 1)--> 从 TX FIFO 取data -----+
															  ↓
											取一个data，tf_count减1
```

- `uart_transmitter` 只有在 `enable=1` （由除数D 决定）时才推进状态机、从 `TX FIFO` 取数据；
- 若发送器不取数据 → `tf_count` 一直不减 → `FIFO` 满 16 → 写 `THR` 被丢弃，只看到前 16 个字符。



**设置`thre_set_en==1`** 

- 作用：计数传输 `wdata` 的时间

- `thre_set_en` 受 `block_cnt` 控制，该计数器是用于写入数据后，需要等一段时间（计数器计数为0）传输完成后才能进行写下一个数据。复位时为1, 初始化为`block_value`,  不为零时每个脉冲`enable=1`减1，直到减为零时 `thre_set_en=1`。 

  ```
  uart_regs.v:746:assign thre_set_en = ~(|block_cnt);
  ```

- `block_cnt` 受  `block_value`  控制，是**一个字符发送时间对应的计数值**，根据 `LCR` 的数据位/校验/停止位配置从 `lcr[3:0]` 查表得到。

  - 比如：`block_value` 的计算（8 位数据 + 起始/停止位对应约 143 个 `enable` 节拍），确保发送一帧的计时正确。

  - ```shell
    Yang@yyl-Ubuntu:~/ysyx/ysyx-workbench/ysyxSoC/perip/uart16550/rtl$ grep -rn "thre_set_en\|block_cnt\|block_value"
    uart_regs.v:377:wire       thre_set_en; // THRE status is delayed one character time when a character is written to fifo.
    uart_regs.v:378:reg  [7:0] block_cnt;   // While counter counts, THRE status is blocked (delayed one character cycle)
    uart_regs.v:379:reg  [7:0] block_value; // One character length minus stop bit
    
    uart_regs.v:722:    4'b0000                             : block_value =  95; // 6 bits
    uart_regs.v:723:    4'b0100                             : block_value = 103; // 6.5 bits
    uart_regs.v:724:    4'b0001, 4'b1000                    : block_value = 111; // 7 bits
    uart_regs.v:725:    4'b1100                             : block_value = 119; // 7.5 bits
    uart_regs.v:726:    4'b0010, 4'b0101, 4'b1001           : block_value = 127; // 8 bits
    uart_regs.v:727:    4'b0011, 4'b0110, 4'b1010, 4'b1101  : block_value = 143; // 9 bits
    uart_regs.v:728:    4'b0111, 4'b1011, 4'b1110           : block_value = 159; // 10 bits
    uart_regs.v:729:    4'b1111                             : block_value = 175; // 11 bits
    uart_regs.v:736:    block_cnt <= #1 8'd0;
    uart_regs.v:739:    block_cnt <= #1 block_value;
    uart_regs.v:741:  if (enable & block_cnt != 8'b0)  // only work on enable times
    uart_regs.v:742:    block_cnt <= #1 block_cnt - 1;  // decrement break counter
    ```

---

##### 3）`MMIO` 的 store 指令

###### a. `UART16550` 是如何取写数据的？

`UART16550`的 APB 封装 `uart_top_apb.v` 是这么取写数据的：

- `reg_adr = in_paddr[2:0]`：`0x10000003` → 寄存器 3（`LCR`）
- 但写数据按 `in_paddr[1:0]` 从 `in_pwdata` 里取对应字节：`2'b11` → `in_pwdata[31:24]`（小端默认分支）

###### b. 如何设置`MMIO`的相关值

- `MMIO` 的 `addr[1:0]` 不能清零：需要定位到第几个 `UART` 寄存器。

- `SRAM` 的 `addr[1:0]` 2 bit 必须清零：需要对齐 再按照 `wstrb`写入，`AXI4`的规定。

- 其余的值：`Mem_wdata` 和 `wstrb` 均和普通 `store` 指令一样



##### 4）适用`MMIO`的`Difftest`

当遇到 `addr` 是UART的 `MMIO` 指令时，直接同步把 `npc` 的寄存器的内容同步到 `nemu`，`nemu`不进行执行。



## 可重复编程的非易失存储器







