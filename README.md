# 软件与系统安全 · 实验 2A：栈溢出与 ROP 利用

中国科学院大学《软件与系统安全》实验 2A 的复现代码。

- 姓名：奉禹
- 学号：202649210129021
- 环境：Ubuntu 24.04（x86-64，安装 `libc6:i386`）、gdb、IDA Pro、pwntools
- 关键设置：`kernel.randomize_va_space = 0`（关闭 ASLR，固定地址便于复现）

## 目录

| 目录 | 题目 | 类型 | 偏移 | 利用方式 |
| --- | --- | --- | --- | --- |
| `ret2text/` | ret2text | 32 位 | 112 | 跳到程序自带的 `system("/bin/sh")`（`0x0804863A`） |
| `ret2shellcode/` | ret2shellcode | 32 位 | 112 | shellcode 放栈上，跳到缓冲区开头（新内核 `.bss` 不可执行） |
| `ret2libc1/` | ret2libc1 | 32 位 | 112 | `system@plt` + `.rodata` 里的 `"/bin/sh"` |
| `ret2libc2/` | ret2libc2 | 32 位 | 112 | `gets` 把 `"/bin/sh"` 写进 `.bss`，再 `system(bss)` |
| `ret2libc3/` | ret2libc3 | 32 位 | 112 | 泄露 `puts` 地址算 libc 基址，返回 `_start` 二次溢出 |
| `hitcon-level5/` | hitcon 2016 level5 | 64 位 | 136 | ret2csu：泄露 `write` → `read` 写入 `execve` 与 `"/bin/sh"` → `call [bss]` |

> 说明：本实验共完成 5 道基础题 + 1 道中级 ROP。按 PPT 第 5 页「复现 4~5 种」的要求，
> 未纳入 ret2syscall。

## 运行方法

```bash
sudo sysctl -w kernel.randomize_va_space=0
source ~/venv/bin/activate          # 需要已安装 pwntools

cd ret2text
python3 exploit.py                  # 出现 $ 后输入 whoami
```

每个目录下只有一个 `exploit.py`，运行时需要把对应的题目二进制放在同一目录
（二进制来自课程提供的 `softparctice2-homework` 目录，未放入本仓库）。

## 各题要点

### ret2text

`main` 用 `gets` 读入，`ebp - eax = 0x6c`，覆盖 `0x6c + 4 = 0x70 = 112` 字节到返回地址；
`secure()` 里 `system("/bin/sh")` 位于 `0x0804863A`，跳过前面的 `rand()` 校验。

### ret2shellcode

程序把输入经 `strncpy` 复制到 `.bss` 的 `0x0804A080`，但新内核（≥ 5.8）只让栈可执行，
`.bss` 为 `rw-p`。因此把 shellcode 放在栈上，用 core dump 标定 `buf` 地址
（`buf = $esp - 0x74`），返回地址指向缓冲区**开头**——放末尾会被 `push` 覆盖尚未执行的指令。

### ret2libc1

`.rodata` 有 `"/bin/sh"`（`0x08048720`），`system@plt = 0x08048460`，
构造 `system` 栈帧：返回地址、占位返回地址、参数字符串。
注意 `secure()` 中调用的是 `system("shell!?")`，是假后门。

### ret2libc2

程序删掉了 `"/bin/sh"`。先用 `gets` 把字符串写进 `.bss`（`0x0804A080`），
`gets` 返回后跳到 `system`，参数指向该 `.bss`。需要两行输入。

### ret2libc3

既无 `system` 也无 `"/bin/sh"`。第一段 `puts(puts@got)` 泄露 libc 基址；
第二段返回 **`_start`（`0x080484D0`）** 而不是 `main`，因为 `main` 开头的
`and esp, 0xfffffff0` 会改变第二次进入时的缓冲区偏移；
调用 `system` 前加 3 个 `ret`（`0x08048695`）做栈对齐。

### hitcon level5（ret2csu）

64 位、静态无 PIE、NX 开；程序无 `system`、无 `"/bin/sh"`、无 `pop rdi`。
用 `__libc_csu_init` 的两段 gadget（`0x40061A` / `0x400600`）设置 `rdi/rsi/rdx`：

1. `write(1, write@got, 8)` 泄露 libc 基址；
2. `read(0, bss, 16)` 写入 `execve` 地址与 `"/bin/sh"`；
3. `call [bss]` 执行 `execve("/bin/sh", 0, 0)`。

`rbx = 0`、`rbp = 1` 是硬约束，`r12` 必须是「指针的地址」而不是函数地址。

## 实验反思

1. 新内核下 `.bss` 不再可执行，经典 ret2shellcode 需要改打栈；
2. gdb 的 `argv[0]` 与 pwntools 不同，栈地址会偏移，改��� core dump 标定；
3. shellcode 放缓冲区末尾会被 `push` 自噬；
4. `main` 的栈对齐指令使二次进入偏移改变，返回 `_start` 才稳定；
5. i386 函数入口要求 `esp ≡ 12 (mod 16)`，调用 `system` 前需 3 个 `ret` 对齐。
