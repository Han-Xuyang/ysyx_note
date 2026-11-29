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

启动顺序

```tex
linker.ld（链接时生效，不是运行时调用）
        ↓ 决定入口 = _start，分配各段地址，CPU 复位，PC = 0x20000000（MROM 起始）
--------------------------------------------
start.S 的 _start      ← 真正的第一条指令
        ↓ 设 gp/sp、复制 .data、清 .bss
call _trm_init
        ↓
---------------------------------------------
trm.c 的 _trm_init
        ↓ 调用 main(mainargs)
main
        ↓ 返回
halt(ret)
```



##### `linker.ld`

**在链接时做两件事：**

1. **分配各段的` VMA / LMA`**：代码放 `MROM`，`.data` 的 `VMA` 在 `SRAM`、`LMA` 在 `MROM`，`.bss` 只在 `SRAM`；
2. **定义符号**：`_data_lma`(MA)、`_data_start`(SA)、`_data_size`(LEN)、`_stack_top`、`_bss_start/_end`，并标记入口地址 `ENTRY(_start)`。

不复制任何东西，`linker.ld`只分配地址、定义符号。

复制 `.data`、清零 `.bss` 是 `start.S` 在运行时、跳 `main` 之前做的。



把 bin 烧录 / 加载到 `MROM`（或仿真器按 LMA 把 bin 铺到 MROM），于是 `MROM` 的布局，：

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
│ (对齐填充到 0x1000)      │
├─────────────────────────┤ _heap_start  ← 堆起点
│                         │
│      堆 (向上增长)       │  ← malloc 分配
│            ↓            │
│                         │
│            ↑            │
│      栈 (向下增长)       │  ← 函数调用栈
├─────────────────────────┤ _stack_top = _pmem_end
└─────────────────────────┘ 0x0f002000
```



##### 什么是 `VAM` / `LMA` ？

 `VAM` ：程序运行时被访问变量的地址；

 `LMA` ：变量的初值字节在 `bin` 镜像里的地址，`start.S` （即 `bootloader`）时，会把 `LMA` 里面需要复制到 `SRAM` 的数据（即.data）复制到 `SRAM` ，生成新的 `VMA` ；

上述两者与 `MMU` 的虚拟/物理地址无关。



**VMA 是"程序运行时这个符号在哪"（代码访问用它），LMA 是"这个对象的初值在镜像里在哪"（bootloader 复制时读它）。`.data` 的 VMA 在 SRAM、LMA 在 MROM，所以需要搬；`.text` 的 VMA=LMA 在 MROM，所以不用搬。跟 MMU 的虚拟/物理地址无关。**

------

AM程序编译流程：

```tex
trm.c ──编译──> trm.o ──链接──> dummy.elf ──objcopy──> dummy.bin
         (gcc)          (ld)                    (烧到内存)
```

- **编译**：每个 `.c` 变成 `.o`，里面是一堆**段（section）**：代码放 `.text`，只读数据放 `.rodata`，有初值的全局变量放 `.data`，无初值的全局变量放 `.bss`。
- **链接**：`ld` 把多个 `.o` 拼成一个 `.elf`，**决定每个段放在哪个地址**。决定"放哪个地址"的规则，就写在**链接脚本**`link.ld`里。

------

所以就需要一步步修改编译和链接，来完成重定位：

##### 1) 修改链接文件`link.ld`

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

上述代码中`VMA`是虚拟地址，也就是对应`SRAM`的地址，可以理解为程序运行时需要的是虚拟地址；`LMA`是初始加载地址，是`MROM`的地址。两个地址同时存在，是在不同的时期使用。



`.ld`的分布主要原则是：不要产生冲突，覆盖等情况

```
 _heap_start = ALIGN(0x1000); /* 对齐；heap 从 .bss 后向上长 */
  _stack_top = ORIGIN(sram) + LENGTH(sram);    /* 栈从 SRAM 顶端向下长 */
  _stack_pointer = _stack_top;
  end = _stack_top;
  _end = _stack_top;
```

改后的`SRAM`的完整布局: 

```tex
SRAM: 0x0f00_0000 ~ 0x0f00_0fff  (8K，真实内存)

0x0f00_0000  ┌──────────────┐
             │ .data        │  ← 真实占用
0x0f00_0800  ├──────────────┤
             │ .bss         │  ← 真实占用（运行时清零）
0x0f00_2340  ├──────────────┤
             │              │
             │              │  ← 真实空闲，heap 从 _heap_start 向上长
             │              │
             │              │
0x0f01_ffff  ├──────────────┤  ← SRAM 最后一个字节
0x0f02_0000  └──────────────┘  ← _stack_pointer / _stack_top 的值（符号，不占内存）

             栈从 0x0f02_0000 向下长，第一次写到 0x0f01_fffc
```

------

（待定，下面未整理）

##### 为什么这样写start.s？

或者为什么需要写start.s, 是什么时候调用这个.s文件，是trm.c调用的吗

###### 反过来理解：**不是 trm.c 调用 start.S，而是 start.S 调用 trm.c**

这是理解整个启动流程最关键的一点。下面从头梳理。

---

###### 一、CPU 上电后到底发生了什么

CPU 复位（reset）之后，硬件会把 PC 强制设置成一个固定地址（复位向量），然后开始取指执行。这个地址通常由 SoC 的 `RESET_VECTOR` 决定，比如：

```
0x8000_0000   ← 你的 MROM 起始地址，也就是 NPC 的复位向量
```

那么问题来了：**这个地址上放的必须是"第一条指令"**。

谁来保证？——**链接脚本（linker script）**。

你的 `abstract-machine/am/src/platform/npc/linker.ld` 或类似文件里一定有类似：

```ld
SECTIONS {
  . = 0x80000000;

  .text : {
    *(.text.entry)     /* ← 把 entry 段放在最前面 */
    *(.text .text.*)
  }
  ...
}
```

而你的 `start.S` 第一行就是：

```asm
.section entry, "ax"      /* 段名 = entry，可分配可执行 */
.globl _start
_start:                    /* ← 这个符号就落在 0x80000000 */
```

所以 `_start` 这个符号的地址恰好就是复位向量。**CPU 上电 → PC=0x80000000 → 执行 `mv s0, zero`**。这就是第一条指令。

> 换句话说：**start.S 不需要任何人调用，CPU 复位后自动从它开始跑**。它不是被调用的函数，而是整个程序的生命起点。

---

###### 二、为什么非得有一段汇编

C 语言的代码（`main()` 或 `_trm_init()`）能正常运行，需要一系列**隐含前提**：

| C 语言隐含前提                       | 由谁保证               |
| ------------------------------------ | ---------------------- |
| 有可用的栈（`sp` 指向有效内存）      | ❌ C 不管，需要汇编先设 |
| 全局变量 `.data` 已经初始化好        | ❌ C 不管，需要汇编搬   |
| 全局变量 `.bss` 已经是 0             | ❌ C 不管，需要汇编清   |
| `gp`（全局指针）指向正确位置（若有） | ❌ C 不管，需要汇编设   |
| 寄存器状态合理                       | ❌ C 不管               |

**C 编译器生成的代码会直接使用 `sp`**（每次函数调用都 `sw ra, 0(sp)`），**会直接读全局变量**，它**假设**这些东西已经就绪。但"就绪"这件事，硬件不会自动做，C 自己也做不了（因为 C 跑起来才能做）。**只有汇编能干这件事**。

这就是 `start.S` 的职责：**在 C 能跑之前，把 C 所需要的运行环境搭建好**。

---

###### 三、逐段解释 start.S 在干什么

```asm
_start:
  mv s0, zero
```

**`s0 = 0`**。这是约定俗成，让 `s0/fp` 为零，避免后面不知道值时误用。也方便调试（TRM 框架里 `s0` 常被用作标记）。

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

**注意调用顺序：`start.S → _trm_init → main`**。而不是反过来。

---

###### 四、链接脚本在这套机制中的角色

可以把链接脚本理解为"内存布局的说明书"。它做了几件关键的事：

1. **决定哪个段放在哪个地址**（`.text.entry` 放最前，正好落在复位向量）。
2. **定义 `_data_lma`、`_data_start`、`_data_end`、`_bss_start`、`_bss_end`、`_stack_pointer` 这些符号**，让 `start.S` 能用 `la` 取到它们。
3. **规定 `.data` 的 LMA 和 VMA 不同**（比如用 `AT>` 指令）。

一个典型的写法长这样（简化版）：

```ld
MEMORY {
  MROM (rx)  : ORIGIN = 0x80000000, LENGTH = 4M
  SRAM (rwx) : ORIGIN = 0x90000000, LENGTH = 8M
}

SECTIONS {
  .text : {
    *(.text.entry)          /* _start 在最前 */
    *(.text .text.*)
  } > MROM

  .data : AT(_data_lma) {   /* VMA 在 SRAM, LMA 在 MROM */
    _data_start = .;
    *(.data .data.*)
    _data_end = .;
  } > SRAM

  .bss : {
    _bss_start = .;
    *(.bss .bss.*)
    _bss_end = .;
  } > SRAM

  _stack_pointer = ORIGIN(SRAM) + LENGTH(SRAM);   /* 栈顶 */
}
```

> 你遇到的那个 `lw/sw` 汇编问题之所以存在，就是因为 `.data` 需要从 MROM 搬到 SRAM —— 说明你的链接脚本里 `.data` 的 LMA 和 VMA 确实是分离的。

---

###### 五、完整启动链路图

```
上电 / 复位
   │
   ▼
PC ← RESET_VECTOR (0x8000_0000)
   │
   ▼
执行 .text.entry 段的第一条指令 = _start (start.S)
   │
   ├─ s0 = 0
   ├─ 拷贝 .data: MROM(LMA) → SRAM(VMA)
   ├─ 清零 .bss: SRAM
   ├─ sp = _stack_pointer
   │
   ▼
call _trm_init        ← 第一次进入 C 世界
   │
   ▼
_trm_init()  (trm.c)
   │
   ▼
main()               ← 你的 am-kernels 测试开始跑
   │
   ▼
halt()
```

---

###### 六、回答你的几个疑问

> **为什么需要 start.S？**

因为 C 语言运行需要栈、初始化好的 `.data`、清零的 `.bss`，这些在 C 跑起来之前必须由汇编搭建。汇编是**唯一能在"一片空白"中开始执行的代码**。

> **什么时候调用这个 .S 文件？**

**不需要任何人"调用"它**。CPU 复位后 PC 自动指向它。它**是整个程序的第一条指令**，是入口，不是被调用者。

> **是 trm.c 调用的吗？**

**恰恰相反**。是 `start.S` 里的 `call _trm_init` 调用了 `trm.c`。方向是：

```
start.S  →  trm.c (_trm_init)  →  main()
```

而不是 `trm.c → start.S`。

> **为什么用 a0 而不是 t3？**

上一问已经回答：RV32E 没有 `t3`（x28）。这里补一句：`a0` 在 `call _trm_init` 之前是自由的（`_trm_init` 不接收参数），所以拿来当临时寄存器完全没问题，用完就丢。

---

###### 七、一句话总结

**`start.S` 是 CPU 复位后自动执行的第一段代码，它先把 C 语言赖以生存的环境（栈、`.data`、`.bss`）准备好，然后才 `call` 进 `trm.c` 的 `_trm_init`，最终进入 `main()`。它是"C 世界的接生婆"，不是被 C 调用的。**



实现 `putch()`.

UART 16550  `0x1000_0000~0x1000_0fff`

##### 先认识 UART 16550 的两个寄存器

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





#### 重定位到`SRAM`

我现在有很多疑问，
1.什么是链接脚本？什么后缀？
2.最后要的效果是：运行AM程序，然后把指令都加载到SRAM内部是吗？后续对数据操作也是在SRAM内部吗？那放到MROM的指令呢？取值应该是根据MROM的地址来取的呀，这里有点晕，这里的重定位是针对谁的？

问题 1：链接脚本怎么写一个.text   : { *(.text*) }   > mrom    就可以定义代码放 MROM ？而且是怎么识别不同内存的名字的？哪里有定义吗？

还有下面这样子写的依据是什么？

```tex
.data : { *(.data*) } > sram AT> mrom
                          ^^^^  ^^^^^^^
                          VMA    LMA(放.data的初值)
                          运行时  烧录时
```



|      |          VMA（`> sram`）          |            LMA（`AT> mrom`）             |
| :--: | :-------------------------------: | :--------------------------------------: |
| 含义 | 程序**运行时**访问 `.data` 的地址 | `.data` 的**初值**在镜像文件里存放的地址 |
|  值  |            `SRAM_BASE`            |               `MROM_BASE`                |
| 谁用 |   运行时 `sw`/`lw` 访问全局变量   |       `start.S` 启动时拷贝的源地址       |



问题2：是不是根据ld来生成汇编程序，sw写数据的地址也会变成SRAM的范围？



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



##### 从一堆 Warning 里挖出 Error

Verilator 默认会把所有 warning 都打出来，把真正的 error 淹没。下面几招可以把 error 单独揪出来。

------

###### 🎯 方法 1：把输出重定向到文件，再 grep（最直接）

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
