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

   之前是仿真从内存读出设备数据，一次性读出`32bit`，不会修改设备内容；但是在真实的设备中，读出数据是会修改设备状态的，比如读出data后设备会清除该data，所以读出`4bit`或者`16bit`造成的状态机是完全不同的，此时需要==<u>按照设备寄存器的约定</u>==来访问设备。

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



##### AI-AXI总线

下面按 **写事务（3个通道）** 和 **读事务（2个通道）** 整理 `AXI4` 的完整信号列表。

---

###### ✍️ 写事务通道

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

###### 📖 读事务通道  ❌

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

###### ⚠️ 几个关键点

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

#### Q：为`ysyxSoC`添加AM运行时环境

> [!IMPORTANT]
>
> 添加一个`riscv32e-ysyxsoc`的新AM, 并按照上述方式提供`TRM`的`API`. 添加后, 将`cpu-tests`中的`dummy`测试编译到`riscv32e-ysyxsoc`, 并尝试在`ysyxSoC`的仿真环境中运行它.
>
> Hint: 为了完成这个任务, 你需要一些链接的知识. 如果你不熟悉, 可以参考"一生一芯"相关的视频和课件.

答：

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

> [!NOTE]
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
2. 依次执行仿真机翻译好的`IMG` 里的机器码：`start.S:_start` → 设栈/搬 `.data`/清 `.bss` → `call _trm_init` → `trm.c` → `int main()` → `dummy.c` → `halt(ret)` .
3. 宿主机监视器捕获 `ebreak`，结束仿真。



==注意：执行的第一条机器指令，是 `start.S` 汇编出来的那条机器指令（`_start`），而不是我调用的 C 程序翻译出的第一条机器指令。==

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

上述两者与 `MMU` 的虚拟/物理地址无关。



**`VMA` 是"程序运行时这个符号在哪"（代码访问用它），`LMA` 是"这个对象的初值在镜像里在哪"（`bootloader` 复制时读它）。`.data` 的 `VMA` 在 `SRAM`、`LMA` 在 `MROM`，所以需要搬；`.text` 的` VMA=LMA` 在 `MROM`，所以不用搬。上述地址复制变换与 `MMU` 的虚拟/物理地址无关**.



下面是各个段的 `LMA` 和 `VMA` 进行对照

| 段        | 运行地址 `VMA` | 初值地址 `LMA` | 需要搬吗       |
| :-------- | :------------- | :------------- | :------------- |
| `.text`   | `MROM`         | `MROM`         | ❌ 原地执行     |
| `.rodata` | `MROM`         | `MROM`         | ❌ 只读，原地读 |
| `.data`   | **`SRAM`**     | **`MROM`**     | ✅ 必须搬       |
| `.bss`    | `SRAM`         | 无             | ✅ 清零，不搬   |



把 bin 烧录 / 加载到 `MROM`（或仿真器按 `LMA` 把 `bin` 铺到 `MROM`），于是 `MROM` 的布局，：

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

```asm
_start:
  mv s0, zero
```

**`s0 = 0`**。这是约定俗成，让 `s0/fp` 为零，避免后面不知道值时误用。

```asm
  la t0, _data_lma       /* t0 = .data 在 flash/MROM 中的位置 */
  la t1, _data_start     /* t1 = .data 在 SRAM 中的目标起始 */
  la t2, _data_end       /* t2 = .data 在 SRAM 中的目标结束 */
1:
  bge t1, t2, 2f
  lw a0, 0(t0)
  sw a0, 0(t1)
  addi t0, t0, 4
  addi t1, t1, 4
  j 1b
2:
```

**拷贝 `.data` 段**。为什么需要拷？

- 编译时，`.data` 的初始值（比如 `int counter = 42;`）**存在 ROM/flash/MROM 里**（因为上电就有数据，只能放只读存储器）——这是它的 **LMA（Load Memory Address）**。
- 但程序运行时，`.data` 需要**可读写**，所以必须位于 SRAM/RAM —— 这是它的 **VMA（Virtual/Runtime Memory Address）**。
- **LMA ≠ VMA** 时，启动阶段就必须把数据从 LMA 搬到 VMA，否则 C 一读 `counter` 就是 garbage。

`_data_lma / _data_start / _data_end` 都是**链接脚本定义**的符号（`PROVIDE(...)`），本质上是地址常量。

```asm
  la t0, _bss_start
  la t1, _bss_end
3:
  bge t0, t1, 4f
  sw zero, 0(t0)
  addi t0, t0, 4
  j 3b
4:
```

**清零 `.bss` 段**。C 标准规定：**未显式初始化的全局变量/静态变量初值为 0**。但：

- `.bss` 在可执行文件中**不占空间**（否则每个大数组都会撑爆文件），只是"占个位置"。
- SRAM 上电后**内容是不确定的**（可能残留上次数据）。
- 所以**必须由启动代码手工清零**，否则 `int arr[1024];` 读出来的就是垃圾。

```asm
  la sp, _stack_pointer
```

**设置栈指针**。`_stack_pointer` 也是链接脚本定义的（通常指向一段预留 SRAM 的末尾，栈向下增长）。这一句之后，C 才有资格被调用。

```asm
  call _trm_init
```

**终于，进入 C 世界**。`_trm_init` 是 `trm.c` 里的函数。它的任务是：

```c
// trm.c（示意）
extern int main(const char *args);
void _trm_init() {
    // 可能做一些 board_init()、串口初始化
    int ret = main(...);          // 调用真正的 main
    halt(ret);
}
```

---



##### 实现 `putch()`

UART 16550  `0x1000_0000~0x1000_0fff`

**先认识 UART 16550 的两个寄存器**

| 偏移 | 寄存器                                 | 作用                    |
| :--- | :------------------------------------- | :---------------------- |
| `+0` | **`THR`**（Transmit Holding Register） | 写这里 = 发送一个字符   |
| `+5` | **`LSR`**（Line Status Register）      | 读这里 = 查看 UART 状态 |

**`LSR` 的 `bit5`（第 6 bit）叫 `THRE`（Transmit Holding Register Empty）**：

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



------

##### （待定 学习到这里了）

问题2：是不是根据ld来生成汇编程序，sw写数据的地址也会变成SRAM的范围？

|      |          VMA（`> sram`）          |            LMA（`AT> mrom`）             |
| :--: | :-------------------------------: | :--------------------------------------: |
| 含义 | 程序**运行时**访问 `.data` 的地址 | `.data` 的**初值**在镜像文件里存放的地址 |
|  值  |            `SRAM_BASE`            |               `MROM_BASE`                |
| 谁用 |   运行时 `sw`/`lw` 访问全局变量   |       `start.S` 启动时拷贝的源地址       |



`ysyxSoC`包含的外围设备和相应的地址空间.

| 设备           | 地址空间                                     |
| -------------- | -------------------------------------------- |
| CLINT          | `0x0200_0000~0x0200_ffff`                    |
| SRAM           | `0x0f00_0000~0x0fff_ffff`  结尾`0x0f00_1fff` |
| UART16550      | `0x1000_0000~0x1000_0fff`                    |
| SPI master     | `0x1000_1000~0x1000_1fff`                    |
| GPIO           | `0x1000_2000~0x1000_200f`                    |
| PS2            | `0x1001_1000~0x1001_1007`                    |
| MROM           | `0x2000_0000~0x2000_0fff`                    |
| VGA            | `0x2100_0000~0x211f_ffff`                    |
| Flash          | `0x3000_0000~0x3fff_ffff`                    |
| ChipLink MMIO  | `0x4000_0000~0x7fff_ffff`                    |
| PSRAM          | `0x8000_0000~0x9fff_ffff`                    |
| SDRAM          | `0xa000_0000~0xbfff_ffff`                    |
| `ChipLink MEM` | `0xc000_0000~0xffff_ffff`                    |
| Reserved       | 其他                                         |





### 从一堆 Warning 里挖出 Error

`Verilator` 默认会把所有 warning 都打出来，把真正的 error 淹没。下面几招可以把 error 单独揪出来。

------

###### 🎯 方法 1：把输出重定向到文件，再 `grep`（最直接）

```bash
make ARCH=riscv32e-npc run ALL=dummy > build.log 2>&1
# 然后 只看错误
grep -nE "%Error|error:|undefined reference|Error [0-9]" build.log
```

###### 写法 B：一边跑一边过滤，只显示错误

```bash
make ARCH=riscv32e-npc run ALL=dummy 2>&1 | grep -E "%Error|error:|undefined reference|Exiting due"
```





#### 关于第一条指令执行2遍的bug复盘

bug出现背景：

- `AXI4`总线；必答题Q：`ysyxsoc`测试串口，构建新的AM环境；
- 实现总线握手：主设备模块有4个状态：IDLE，DELAY，R_WAIT，W_WAIT；
- 总线桥`Xbar`有三个状态：IDLE，`X_RUN_IFU` ，`X_RUN_LSU`；



##### 1）复位reset

**bug-1：如果是`reset(2)`,那么复位的时刻不恰当，导致指令重复执行**

<img src="https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261023182730957.jpg" alt="image-20261023182730957" style="zoom:150%;" />

```C++
reset(int n); // 复位
cycle(int n); // 复位后恢复
```

复位位置：在`int main(…) `内部，在开始运行第一条指令之前；

结论：`AXI4` 总线状态机复位需要多拍，所以 n 至少为 10,甚至可以更高。

![image-20261023183907083](https://cdn.jsdelivr.net/gh/Xuyang-Han/Piclist_imags@main/ysyx_imags/image-20261023183907083.jpg)



##### 2）Valid的拉高和恢复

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



##### 3）bug-3：第一条指令被执行2次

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



##### 4）其他设计

`ifu_addr` 和 `pc` 赋值：`ifu_addr` 是 `reg` 还是 组合逻辑，都不影响；

`Simple_pc_wen` 必须在当前指令执行期间拉高，拉高代表当前指令执行将在下一个时钟周期结束后稳定；



# 整个程序的 PC 从`MROM_BASE-4` 开始

`top`模块

- reset时 `pc <= MROM_BASE-4`；

`IFU`模块

- 修改判断`pc_able`的合法范围；

- `ifu_exe`在`MROM_BASE - 4` 时为 1；

`Xbar`模块

- `MROM_BASE - 4`时返回 IR 为1；

`IDU`模块

-  IR 为1时 ，`sel == 32’hffff_ffff`；不要用op，避免错误

`EXU`模块

- 特殊处理 `sel == 32’hffff_ffff`时的 `snpc`，因为此时指令无法正常译码。



  B2-构建新的AM环境

​    

​    继续解决第一条指令被执行2遍的问题

​    因为不能删除IR寄存器，可能影响后面的功能！！

​    所以前面改过的需要重新改，发现2个问题：

​    

​    1）经过测试，不管何时给 IR寄存器 赋值，第一条被赋值给 IR 寄存器的指令都会被执行2遍，因为时序的延迟因素，所以整个程序从 PC = MROM - 4 开始执行，比较合理；

​    

​    2）由于 soc 无法识别 MROM 地址范围以外的addr，故无法正确返回 io_master_ 的相关信号，所以需要特殊处理 MROM - 4 时的地址；

​    

由上述两点，以及助教的提示，得出一个新的解决思路：

整个程序的 PC 从MROM_BASE-4 开始

top模块：reset时， pc <= MROM_BASE-4；

IFU模块：修改判断pc_able的合法范围；ifu_exe在MROM_BASE - 4 时为 1；

Xbar模块：MROM_BASE - 4时返回 IR 为1；

IDU模块：IR 为1时 ，sel == 32’hffff_ffff，不要用op，避免错误；

EXU模块：特殊处理 sel == 32’hffff_ffff时的 snpc，因为此时指令无法正常译码。

还没测试，过几天试试！



![image-20261122113414334](/home/Yang/.config/Typora/typora-user-images/image-20261122113414334.png)

<img src="/home/Yang/.config/Typora/typora-user-images/image-20261122113329620.png" alt="image-20261122113329620"  />



![image-20261122150820988](/home/Yang/.config/Typora/typora-user-images/image-20261122150820988.png)



在pc变化上遇到了问题，
top.v 中：
always @(posedge clock) begin
    if (reset) pc <= MROM_BASE;
    else if (SimpleBus_pc_wen) begin 
      pc <= snpc; 
    end
  end

在IFU.v
assign ifu_arAddr = pc;  // 锁存 pc


在EXU.v
 wire jump_en;
  assign jump_en = (sel == 32'h9 && (Reg[rs1] != Reg[rs2])) ? 1 :  //bne指令
      (sel == 32'hd && (Reg[rs1] == Reg[rs2])) ? 1 :  //beq指令
      (sel == 32'hf && ($unsigned(
          Reg[rs1]
      ) >= $unsigned(
          Reg[rs2]
      ))) ? 1 :  //bgeu指令
      (sel == 32'he && (Reg[rs1] >= Reg[rs2])) ? 1 :  //bge指令
      (sel == 32'h10 && (Reg[rs1] < Reg[rs2])) ? 1 :  //blt
      (sel == 32'h11 && ($unsigned(
          Reg[rs1]
      )) < ($unsigned(
          Reg[rs2]
      ))) ? 1 :  //bltu
      0;

  assign dnpc = (sel == 32'h1) ? (Reg[rs1] + imm) :  //jalr指令
      (sel == 32'hb) ? inst_pc + imm :  //jal
      ((sel==32'h9 || sel==32'hd || sel==32'he || sel==32'hf || 
  sel==32'h10|| sel==32'h11) && jump_en == 1)  ? inst_pc + imm :  //bne指令：把要跳转的距离传出去
      (sel == 32'h2f) ? csr_read(
          12'h305
      ) :  //ecall指令: dnpc = mtvec
      (sel == 32'h30) ? csr_read(
          12'h341
      ) :  //mret指令 : dnpc = mepc
      inst_pc + 32'h4;

  // //下一条要执行的指令snpc
  assign snpc = 
(sel==32'h1 || sel==32'h9 || sel==32'hb || sel==32'hd   || 
 sel==32'he || sel==32'hf || sel==32'h10 || sel==32'h11 ||
 sel==32'h2f|| sel==32'h30 ) ? dnpc & 32'hfffffffc : 
inst_pc + 4;

在Xbar.v
always @(posedge clock) begin
    if (reset) begin
      xbar_state    <= X_IDLE;
      lsu_serve_num <= 1'b0;
      Xbar_slave    <= NULL;
      IR <= 0;
      SimpleBus_reg_wen <= 0;
      inst_pc <= MROM_BASE;

    end else begin
      case (xbar_state)
    
        X_IDLE: begin
          SimpleBus_reg_wen <= 0; 
          if (grant_lsu) begin
            lsu_serve_num <= 1'b1;  // 标记这一轮已经给了 LSU
            Xbar_slave   <= (select_mrom) ? MROM : 
                            (select_sram) ? SRAM : 
                            (select_device) ? DEVICE : 
                            (select_clint)? CLINT : 
                            NULL;
            xbar_state <= X_LSU_RUN;
    
          end else if (grant_ifu) begin
            xbar_state    <= X_IFU_RUN;
            lsu_serve_num <= 1'b0;   // IFU 被服务，清除标记
            Xbar_slave    <= MROM;
            $display("grant_ifu Here");
          end
    
        end
    
        X_IFU_RUN: begin  // X_IFU_RUN = 2'h01
          // IFU 读事务完成（R 通道握手）
          if (ifu_rValid && ifu_rReady) begin
            if (ifu_rResp == 2'b00) begin
              IR <= io_master_rdata;
              SimpleBus_reg_wen <= 1;
              inst_pc <= ifu_arAddr; 
              xbar_state <= X_IDLE;
              $strobe("X_IFU_RUN 完成 Here!");
              $strobe("inst_pc = %h",inst_pc);
            end
          end
        end

现在只能执行完第一条指令，第二条指令不进行取值，为什么？哪里有问题

![image-20261122223548475](/home/Yang/.config/Typora/typora-user-images/image-20261122223548475.png)
