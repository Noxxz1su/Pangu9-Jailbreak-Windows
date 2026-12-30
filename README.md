# Pangu Jailbreak For iOS 9

<p align="center">              
<img src="images/logo.png" width="360" alt="Pangu logo">              
</p>

[中文](#中文)  
[English](#english)

---

## 中文

### 简介

本仓库提供 Windows 版盘古越狱（Pangu9）1.0.0 ~ 1.3.2 修复版本的 exe。

### 实现原理

所有补丁都是对原版 exe 的**静态字节修补**：不重打包、不改入口点，直接修改文件中的少量机器码指令。按功能分为两块：

#### 1. 更新检查绕过（全部 7 个版本）

原版启动后会在后台线程发起更新检查：先走 WinINet 发 HTTP 请求，再在 worker 里解析并验签响应，最后把结果交回 UI 线程决定是否弹“检查更新失败”。这条链路上的三处关键代码被分别改掉：

- **HTTP 请求函数**：函数入口 `mov eax, 0x101C`（5 字节）改为 `xor eax,eax; ret`（`31 C0 C3 90 90`），函数恒返回 0。请求根本不会发出去，也就不会出现连接拒绝后的 WinINet 重试等待；
- **worker 侧响应处理**：
  - 1.0.0 / 1.0.1 / 1.1.0：验签失败分支的 `jne`（6 字节）整段替换为 `nop × 6`，并把结果码 `push 2` 改成 `push 1`，让后续逻辑按“成功”路径继续；
  - 1.2.0 / 1.3.0 / 1.3.1 / 1.3.2：把条件跳转 `jbe 清理出口`（`0F 86 rel32`）改为无条件 `jmp 清理出口`（`E9 rel32` + `90`），直接跳过 plist 解析与验签；
- **UI 侧结果分支**：`cmp dword [ebp-0xE4 / 0xEC], 1; jne +0x16` 改为 `jmp +6; nop`，无论 worker 返回什么结果都直接越过“检查更新失败”分支进入主流程，启动时不再等待、也不弹提示。

效果：补丁后的程序不发起更新检查的网络请求、不等待超时重试、不提示失败；其余功能不受影响。

#### 2. 时间闸门绕过（仅 1.3.2）

1.3.2 新增了一个时间校验函数（VA `0x476340`）。把它的函数入口（`sub esp,0x14; push ebp; xor ebp,ebp` 6 字节）改为 `mov eax,1; ret`（`B8 01 00 00 00 C3`），使其恒返回 1（“时间合格”），不修改任何调用方代码。

### Error 0B 解决方法

遇到 Error 0B 时，按以下步骤操作：

![Error 0B 提示](images/0B-cn.png)

1. 保持设备连接 Wi-Fi；
2. 在“设置 → 通用 → 日期与时间”中开启“自动设置”；
3. 打开 Pangu9 开始越狱；
4. 设备重启后，工具会提示“进入桌面，打开飞行模式”；

![提示“进入桌面，打开飞行模式”](images/1-cn.png)

5. 此时进入“设置 → 通用 → 日期与时间”，关闭“自动设置”，将时间调整为 **2016 年 8 月 20 日**；

![关闭自动设置并调整时间](images/settime_cn.gif)

6. 随后开启飞行模式。

![继续](images/2-cn.png)

> 工具进度会卡在 30%，此时 Error 0B 已经解决，关闭当前 pangu 进程并重新打开，按正常越狱流程继续即可。

---

## English

### What is this

This repository provides patched Windows executables of Pangu9 (PanGu Jailbreak), versions 1.0.0 through 1.3.2.

### How it works

Every patch is a **static byte patch** on the original executable — nothing is repacked and the entry point is untouched; only a handful of machine-code instructions in the file are modified. There are two groups:

#### 1. Update check bypass (all 7 versions)

On startup the original app runs an update check on a background thread: it sends an HTTP request via WinINet, parses and verifies the response in a worker, then hands the result to the UI thread to decide whether to show a “check for updates failed” prompt. Three points along that path are patched:

- **HTTP request function**: the function entry `mov eax, 0x101C` (5 bytes) becomes `xor eax,eax; ret` (`31 C0 C3 90 90`), so the function always returns 0. No request is ever sent, and there is no WinINet retry wait after a refused connection;
- **Worker-side response handling**:
  - 1.0.0 / 1.0.1 / 1.1.0: the signature-failure `jne` (6 bytes) is replaced with six `nop`s, and the result code `push 2` becomes `push 1`, so the downstream logic takes the “success” path;
  - 1.2.0 / 1.3.0 / 1.3.1 / 1.3.2: the conditional `jbe cleanup exit` (`0F 86 rel32`) becomes an unconditional `jmp cleanup exit` (`E9 rel32` + `90`), skipping plist parsing and signature verification entirely;
- **UI-side result branch**: `cmp dword [ebp-0xE4 / 0xEC], 1; jne +0x16` becomes `jmp +6; nop`, so regardless of the worker's result the code jumps past the “update check failed” branch straight into the main flow. Startup no longer waits or prompts.

Result: the patched app makes no update-check network requests, does not wait out timeout retries, and shows no failure prompt; everything else is unaffected.

#### 2. Time gate bypass (1.3.2 only)

1.3.2 adds a time-validation function (VA `0x476340`). Its entry bytes (`sub esp,0x14; push ebp; xor ebp,ebp`, 6 bytes) are replaced with `mov eax,1; ret` (`B8 01 00 00 00 C3`), making it always return 1 (“time is valid”). No caller code is modified.

### Error 0B fix

If you hit Error 0B, follow these steps:

![Error 0B prompt](images/0B-en.png)

1. Keep the device connected to Wi-Fi;
2. In “Settings → General → Date & Time”, turn on “Set Automatically”;
3. Open Pangu9 and start the jailbreak;
4. After the device reboots, the tool prompts: “Please unlock the device and enable airplane mode again...”;

![Prompt: please unlock the device and enable airplane mode again](images/1-en.png)

5. Now go to “Settings → General → Date & Time”, turn off “Set Automatically”, and set the date to **August 20, 2016**;

![Turn off Set Automatically and adjust the date](images/settime_en.gif)

6. Then turn on Airplane Mode.

![Continue](images/2-en.png)

> The tool's progress will stall at 30%. At this point Error 0B is already resolved — close the current Pangu process and reopen it, then continue with the normal jailbreak flow.
