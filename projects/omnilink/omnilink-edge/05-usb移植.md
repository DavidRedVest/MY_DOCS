# USB移植 

## USB移植

### 一. 下载USBX

 使用`usbx`代码，下载地址：https://github.com/eclipse-threadx/usbx 

找到最新`release`版本下载，当前使用版本：[Eclipse ThreadX USBX v6.5.2.202603](https://github.com/eclipse-threadx/usbx/releases/tag/v6.5.2.202603_rel) 

解压之后：`usbx-6.5.2.202603_rel/docs/usbx-features.png` 图片信息

![](image/usbx-features.png) 

通过STM32官网介绍：https://wiki.st.com/stm32mcu/wiki/Introduction_to_USBX ，可以了解到USB协议分为4层。

![](image/usbx-layers.png) 

- USBX Application：实现上层接口应用
- Class layer：实现各类USB设备的操作，比如HID设备、音频设备、虚拟串口等
- Stack layer：实现USB设备的基本操作，比如描述符操作、使用endpoint进行数据传输
- Controller layer：最底层，USB设备控制器的驱动程序，通常是HAL库

移植思路：USBX官方协议提供了最新的代码，包含`Class layer`和`stack layer`两方面，`USBX Application`和`Controller layer`由`STM32CubeH5 HAL`库提供。虽然`STM32H5Cube HAL`库有`Class layer`和`stack layer`全部源码，但是ST官方单独维护，更新慢。

### 二. 移植代码 

在`third_party`目录下创建`usbx`文件夹，用于存放相关代码，`board/usb/`用于存放`usb_app`代码，先找到需要的代码：

- `common/core`：文件路径`usbx-6.5.2.202603_rel/common/core` ，`src`源文件只需要`ux_device_stack_*`相关，`ux_system_*`相关，`ux_trace_*` 相关，`ux_utility_*` 相关，其它代码不需要。`inc`头文件需要保留一个 `ux_host_stack.h` ，这是为了不修改源码。
- `common/usbx_device_classes`：文件路径`usbx-6.5.2.202603_rel/common/usbx_device_classes` ，`src`源文件只需要保留`ux_device_class_cdc_acm_*` 相关文件，`inc`头文件也只需要`ux_device_class_cdc_acm.h` 即可。
- `common/usbx_stm32_device_controllers`：文件路径 `STM32CubeH5/Middlewares/ST/usbx/common/usbx_stm32_device_controllers` ，这是ST官方适配的，可以直接使用。
- `board/usb`：文件路径`STM32CubeH5/Projects/NUCLEO-H563ZI/Applications/USBX/Ux_Device_HID_CDC_ACM/USBX/App` ，注意这个例程是鼠标和虚拟串口两个功能，需要去掉鼠标功能。

`USBX`源码解压之后，找到`common`目录，`core`就是`stack layer`，`usbx_device_classes`就是`class layer`,如下图

![](image/usbx_dir_layer.png) 



找到`STM32CubeH5/Middlewares/ST/usbx/common`目录，`usbx_stm32_device_controllers`就是`controller layer` ![](image/cube_dir_controller_layer.png) 

找到`STM32CubeH5/Projects/NUCLEO-H563ZI/Applications/USBX/Ux_Device_HID_CDC_ACM/USBX/App` 目录，里面的文件就是`usb_app`

![](image/cube_usb_app.png) 



### 三. 技术选型：为什么不用 ThreadX OSAL 模拟层，而选 UX_STANDALONE？

USBX 原生面向 ThreadX 设计，默认依赖 `tx_api.h` 中的线程、信号量、事件标志组与字节池。要在 FreeRTOS 上运行 USBX，通常有两条路线：

| 方案                                        | 做法                                                         | 优缺点                                                       |
| ------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **方案 A：手写 ThreadX-to-FreeRTOS 模拟层** | 把 `tx_thread_*` / `tx_semaphore_*` / `tx_event_flags_*` 等映射到 FreeRTOS | 适配面大、容易在 ISR 上下文 / 优先级 / 超时语义上埋隐蔽 Bug，后续升级 USBX 维护成本高 |
| **方案 B：启用官方 `UX_STANDALONE` 模式**   | 用官方无 RTOS 独立状态机模式，由一个 FreeRTOS 任务周期调用 `ux_system_tasks_run()` | **零 ThreadX 依赖**，仅需提供 3 个极简钩子函数（时基 + 开关中断）；所有协议栈与 CDC 回调都在该任务上下文中运行，天然规避 ISR 调 RTOS API 的复杂度 |

最终我们选择了 **方案 B（`UX_STANDALONE` + `UX_DEVICE_SIDE_ONLY`）**：

```
USB_DRD_FS 中断 (ISR)

  └─ HAL_PCD_IRQHandler() ──► ux_dcd_stm32_callback.c（仅置位 pending 标志）

                                       │

USBX_Core_Task (FreeRTOS, 1 ms 周期)    ▼

  └─ board_usb_tasks_run() ──► ux_system_tasks_run()

                                 ├─ 处理控制传输 / 枚举 / 类回调

                                 └─ 触发 CDC ACM 异步读写回调

                                       ├─ read_callback  ──► 1024 B StreamBuffer ──► 业务任务 RecvByte()

                                       └─ write_callback ──► 二值信号量唤醒 ◄────── 业务任务 Send()
```

### 四. **硬件与时钟前提（STM32H563 `USB_DRD_FS`）**

`STM32H563` 集成的是新一代 **USB DRD FS**（Dual-Role Device Full-Speed）控制器，与老款 F4/F7 的 `USB_OTG_FS` 有明显区别：

1. **引脚固定**：`PA11`（DM）、`PA12`（DP），复用功能 `GPIO_AF10_USB`。

2. **精确 48 MHz 时钟**：采用单 PLL 方案，HSE = 25 MHz 经 PLL1（`M=5, N=96, P=2, Q=10`）同时输出：    

   - `SYSCLK = 240 MHz`（`PLL1P`）
   - `USB 48 MHz`（`PLL1Q`，通过 `HAL_RCCEx_PeriphCLKConfig()` 选择 `RCC_USBCLKSOURCE_PLL1Q`，内部会自动使能 `PLL1_DIVQ` 输出，无需再开 `HSI48 + CRS`）。

3. **独立 `VDDUSB` 电源域**：STM32H5 的 USB PHY 有独立供电引脚 `VDDUSB`，硬件上必须接 3.3 V，软件上必须在初始化 USB 外设前调用：  

   ```c
   HAL_PWREx_EnableUSBVoltageDetector();
   HAL_PWREx_EnableVddUSB();
   ```

4. **中断优先级对齐 FreeRTOS**：`USB_DRD_FS_IRQn` 优先级设为 `5`（与 `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY = 5` 对齐）。

5. **HAL 时基隔离**：FreeRTOS 接管 `SysTick`，HAL 时基使用低优先级的 `TIM6`（优先级 15），因此**所有 HAL 外设初始化必须在创建第一个 FreeRTOS 同步对象之前完成**，避免调度器启动前 FreeRTOS 将 `BASEPRI` 置为 5 屏蔽掉 `TIM6`。

### 五. **工程目录规划与 CMake 集成**

为了满足「厂商代码只读、不改源码、警告隔离、应用层解耦硬件」的工程规范，目录划分如下：

```tex
├── third_party/
│   ├── CMakeLists.txt                       # 定义 stm32_hal / freertos / usbx 独立静态库（PRIVATE -w）
│   └── usbx/                                # Eclipse ThreadX USBX v6.5.2.202603 官方只读源码 + VERSION
│       ├── common/core/                     # 设备栈核心与 utility
│       ├── common/usbx_device_classes/      # CDC ACM 设备类
│       ├── common/usbx_stm32_device_controllers/  # STM32 HAL PCD DCD 适配层
│       └── ports/cortex_m33/gnu/inc/        # ux_port.h
├── board/
│   ├── CMakeLists.txt                       # 编译 board OBJECT 库（开启 -Wall -Wextra）
│   ├── include/board.h                      # 对 app/ 暴露 board_usb_start() / board_usb_tasks_run()
│   ├── src/
│   │   ├── app_usbx.c                       # USB 外设初始化、PMA 分配、MSP、board_usb_* 门面
│   │   ├── board_handles.h                  # 私有 extern PCD_HandleTypeDef hpcd_USB_DRD_FS;
│   │   └── stm32h5xx_it.c                   # USB_DRD_FS_IRQHandler()
│   └── usb/
│       ├── ux_user.h                        # USBX 编译宏配置
│       ├── ux_stm32_config.h                # 引入 stm32h5xx_hal.h 与 UX_DCD_STM32_MAX_ED
│       ├── ux_device_descriptors.h/.c       # 纯 CDC ACM 描述符构建器
│       ├── app_usbx_device.h/.c             # Standalone 钩子、内存池与设备栈注册
│       └── ux_device_cdc_acm.h/.c           # CDC ACM 异步回调与 Dev_Mgmt 设备封装
└── app/src/app_freertos.c                   # 不直接 include ux_api.h，仅通过 board.h 与 Dev_Mgmt 访问
```

#### **CMake 关键配置要点（`third_party/CMakeLists.txt`）**

```cmake
set(USBX_DIR        "${CMAKE_CURRENT_SOURCE_DIR}/usbx")
set(USBX_COMMON_DIR "${USBX_DIR}/common")
set(USBX_PORTS_DIR  "${USBX_DIR}/ports/cortex_m33/gnu/inc")
file(GLOB USBX_SOURCES CONFIGURE_DEPENDS
    "${USBX_COMMON_DIR}/core/src/*.c"
    "${USBX_COMMON_DIR}/usbx_device_classes/src/*.c"
    "${USBX_COMMON_DIR}/usbx_stm32_device_controllers/*.c"
)
add_library(usbx STATIC ${USBX_SOURCES})
target_include_directories(usbx SYSTEM PUBLIC
    "${PROJECT_SOURCE_DIR}/board/usb"              # ux_user.h / ux_stm32_config.h
    "${USBX_COMMON_DIR}/core/inc"
    "${USBX_COMMON_DIR}/usbx_device_classes/inc"
    "${USBX_COMMON_DIR}/usbx_stm32_device_controllers"
    "${USBX_PORTS_DIR}"
)
target_compile_definitions(usbx
    PRIVATE ${MCU_DEFINE}
    PUBLIC  UX_INCLUDE_USER_DEFINE_FILE            # 必须 PUBLIC！确保 board/app 结构体布局一致
)
target_compile_options(usbx
    PUBLIC  ${COMMON_COMPILE_OPTIONS}
    PRIVATE -w                                     # 厂商代码不报警告
)
# 链接 stm32_hal：既提供 HAL 头文件与 USE_HAL_DRIVER，又保证链接顺序 usbx 在 stm32_hal 之前
target_link_libraries(usbx PUBLIC stm32_hal)
```

> **几个容易疏忽的 CMake 细节**：
>
> 1. `UX_INCLUDE_USER_DEFINE_FILE` 必须是 **`PUBLIC`**。如果只设 `PRIVATE`，当 `board/` 编译时包含 `ux_api.h` 看不到 `ux_user.h` 中的 `UX_STANDALONE`，会直接报找不到 `tx_api.h` 或造成结构体 ABI 不一致。
> 2. `target_include_directories` 中 `SYSTEM` 关键字只需写在命令开头一次；若在 `PRIVATE` 前重复写 `SYSTEM PRIVATE`，CMake 会把第二个 `SYSTEM` 当作目录名。
> 3. 自研代码 `board/usb/*.c` 放到 `board/CMakeLists.txt`（OBJECT 库）中编译，接受项目严格警告检查（`-Wall -Wextra`），同时天然拥有 `FreeRTOS.h`、`board.h` 和 `device_manager.h` 路径。

### 六. **USBX `UX_STANDALONE` 最小适配层**

#### **1. `ux_user.h` 核心宏开关**

```C
#define UX_PERIODIC_RATE                           1000   /* 对齐 HAL_GetTick() 1 kHz，默认 100 会慢 10 倍 */
#define UX_MAX_SLAVE_CLASS_DRIVER                  2
#define UX_SLAVE_REQUEST_DATA_MAX_LENGTH           512
#define UX_DEVICE_CLASS_CDC_ACM_WRITE_AUTO_ZLP            /* 64 B 整数倍包自动补 ZLP */
#define UX_DEVICE_BIDIRECTIONAL_ENDPOINT_SUPPORT          /* 支持同一端点号 IN/OUT 共用 */
#define UX_DEVICE_SIDE_ONLY
#define UX_STANDALONE
/* 注意：使用回调异步传输模式时，不要定义 UX_DEVICE_CLASS_CDC_ACM_TRANSMISSION_DISABLE */
```

#### **2. 3 个底层钩子函数（`board/usb/app_usbx_device.c`）**

脱离 `ThreadX` 后，`USBX` 仅需外部实现以下 3 个极简函数：

```C
ALIGN_TYPE _ux_utility_interrupt_disable(VOID)
{
    uint32_t saved_flags = __get_PRIMASK();
    __disable_irq();
    return (ALIGN_TYPE)saved_flags;
}

VOID _ux_utility_interrupt_restore(ALIGN_TYPE saved_flags)
{
    __set_PRIMASK(saved_flags);
}

ULONG _ux_utility_time_get(VOID)
{
    return HAL_GetTick();
}
```

#### **3. 内存池与设备栈初始化**

使用静态 4 字节对齐数组作为 USBX 字节池（例如 `17 * 1024` B），依次完成：

1. `ux_system_initialize(ux_device_byte_pool_buffer, UX_DEVICE_APP_MEM_POOL_SIZE, UX_NULL, 0)`
2. `ux_device_stack_initialize(...)`（注入全速/高速描述符、字符串框架、语言 ID 框架）
3. `ux_device_stack_class_register(_ux_system_slave_class_cdc_acm_name, ux_device_class_cdc_acm_entry, ...)`

### 七. **实板移植踩坑全记录（高含金量）**

整个移植过程中，下面这 7 个坑最具代表性，几乎覆盖了 `STM32H5 + USBX Standalone` 90% 的疑难问题：

#### **坑 1：STM32H5 `USB_DRD_FS` 同一物理端点不能混用 Interrupt 和 Bulk**

- **现象**：曾将 CDC 端点配成 `EPINCMD = 0x81`（Interrupt）、`EPOUT = 0x01`（Bulk）、`EPIN = 0x82`（Bulk）。

- **根因**：查阅 `stm32h5xx_ll_usb.c` 中的 `USB_ActivateEndpoint()` 可知，STM32H5 `USB_DRD_FS` 的每个物理端点寄存器 `CHEPnR` **只有一个 `UTYPE` 位域供 IN/OUT 共用**。先开 `0x81` 设为 `USB_EP_INTERRUPT`，再开 `0x01` 会直接把 `CHEP1R.UTYPE` 覆写成 `USB_EP_BULK`！

- **解法**：把同为 Bulk 的收发放在同一物理端点 EP1，把 Interrupt 单独放到 EP2：

  ```C
  #define USBD_CDCACM_EPINCMD_ADDR  0x82U   /* EP2 IN  (Interrupt, MPS 8 B)  */
  #define USBD_CDCACM_EPIN_ADDR     0x81U   /* EP1 IN  (Bulk,      MPS 64 B) */
  #define USBD_CDCACM_EPOUT_ADDR    0x01U   /* EP1 OUT (Bulk,      MPS 64 B) */
  ```

#### **坑 2：PMA 起始地址 `0x14` 踩坏 EP2 的 BTABLE**

- **现象**：照搬旧例程把 EP0 OUT 的 PMA 偏移设成 `0x14`。
- **根因**：STM32H5 `USB_DRD_FS` 内置 2048 B PMA，最开头是硬件缓冲区描述符表 **BTABLE**，每个端点占 8 字节（`TXBD` 4 B + `RXBD` 4 B），8 个端点共占 `0x00 ~ 0x3F`（64 B）：

```tex
PMA 偏移地址       用途
──────────────────────────────────────────────────────────
0x00 ~ 0x07   EP0 BTABLE
0x08 ~ 0x0F   EP1 BTABLE（0x01 OUT / 0x81 IN）
0x10 ~ 0x17   EP2 BTABLE（0x82 IN，CDC CMD） ◄── 0x14 正好落在这里！
0x18 ~ 0x3F   EP3 ~ EP7 BTABLE（8 × 8 B = 64 B = 0x40）
──────────────────────────────────────────────────────────
0x40 ~ 0x7FF  安全可用的端点数据缓冲区
```

EP0 收到数据写入 `0x14 ~ 0x53` 会直接破坏 EP2 的描述符表。

**解法**：跳过前 64 B 完整 BTABLE，从 `0x40` 起按 64 B（4 B 对齐）顺序分配：

```c
HAL_PCDEx_PMAConfig(&hpcd_USB_DRD_FS, 0x00,                     PCD_SNG_BUF, 0x40);  /* 0x40 ~ 0x7F */
HAL_PCDEx_PMAConfig(&hpcd_USB_DRD_FS, 0x80,                     PCD_SNG_BUF, 0x80);  /* 0x80 ~ 0xBF */
HAL_PCDEx_PMAConfig(&hpcd_USB_DRD_FS, USBD_CDCACM_EPINCMD_ADDR, PCD_SNG_BUF, 0xC0);  /* 0xC0 ~ 0xFF */
HAL_PCDEx_PMAConfig(&hpcd_USB_DRD_FS, USBD_CDCACM_EPOUT_ADDR,   PCD_SNG_BUF, 0x100); /* 0x100 ~ 0x13F */
HAL_PCDEx_PMAConfig(&hpcd_USB_DRD_FS, USBD_CDCACM_EPIN_ADDR,    PCD_SNG_BUF, 0x140); /* 0x140 ~ 0x17F */
```

总共仅占 384 B / 2048 B，互不重叠。

#### **坑 3：`HAL_PCD_MspInit()` 覆盖了 USB 时钟源**

- **现象**：`SystemClock_Config()` 已经选好 `PLL1Q = 48 MHz`，但从例程复制过来的 `HAL_PCD_MspInit()` 又把 `UsbClockSelection` 切成了并未开启的 `RCC_USBCLKSOURCE_HSI48`，导致 USB 外设无时钟。
- **解法**：删掉 `HAL_PCD_MspInit()` 中多余的 `HAL_RCCEx_PeriphCLKConfig()`，统一由 `SystemClock_Config()` 管理外设时钟源。

#### **坑 4：静态库弱符号回调被吞的风险与 `.map` 核验**

- **现象**：`USE_HAL_PCD_REGISTER_CALLBACKS = 0` 时，`ux_dcd_stm32_callback.c` 通过强定义 `HAL_PCD_SetupStageCallback()` / `HAL_PCD_ResetCallback()` 等覆盖 `stm32h5xx_hal_pcd.c` 中的 `__weak` 实现。若 `libusbx.a` 链接顺序排在 `libstm32_hal.a` 之后，或没有任何符号引用 `ux_dcd_stm32_callback.o`，链接器可能直接采用 HAL 的空弱符号。
- **解法**：在 CMake 中让 `usbx` `PUBLIC` 链接 `stm32_hal`，保证链接顺序 `libusbx.a` 在前；编完后务必在 `.map` 文件中核验：

```tex
.text.HAL_PCD_SetupStageCallback  0x08008c08  third_party/libusbx.a(ux_dcd_stm32_callback.c.obj)
.text.HAL_PCD_ResetCallback       0x08008fc8  third_party/libusbx.a(ux_dcd_stm32_callback.c.obj)
```

#### **坑 5：`USBD_Get_Language_Id_Framework()` 调用 `strlen()` 越界**

- **现象**：ST 示例里的 `USBD_language_id_framework[2]` 只写入了 `0x09, 0x04` 两个字节，没有 `'\0'` 结束符，后面却用 `*Length = strlen((const char *)USBD_language_id_framework);` 计算长度，一旦相邻内存非零就会越界。
- **解法**：直接改为 `*Length = LANGUAGE_ID_MAX_LENGTH;`。

#### **坑 6：`HAL_PCD_Start()` 调用时机过早**

- **现象**：在 `board_init()` 中提前调用 `HAL_PCD_Start()` 会立刻接通 DP 内部上拉电阻；随后创建 FreeRTOS 对象时 `BASEPRI` 会被设为 5，临时屏蔽 USB 中断，且 `USBX_Core_Task` 尚未运行。
- **解法**：将 `HAL_PCD_Start(&hpcd_USB_DRD_FS)` 封装为 `board_usb_start()`，放到 `USBX_Core_Task` 循环开始前调用，确保调度器、同步对象和轮询任务全部就绪后再通知主机枚举。

#### **坑 7：macOS 查看虚拟串口的正确方式**

- Windows 在「设备管理器 → 端口 (COM 和 LPT)」可直接看到虚拟串口；

- macOS 不会弹窗提示新设备，免驱驱动 `AppleUSBCDC` 会自动在 `/dev/` 下生成节点，直接终端执行即可看到：

  ```shell
  ls /dev/cu.usb*
  # 输出示例：/dev/cu.usbmodemCDC0000000011（后缀即描述符中的 USBD_SERIAL_NUMBER）
  ```

- 若使用 Type-C 线直连 MacBook 完全无反应，优先排查板子 Type-C 座子 CC1/CC2 是否接了 5.1 kΩ 下拉电阻（可用 USB-A 扩展坞 + A-to-C 线交叉验证）。

### **八、生产级驱动加固：接入统一 `Dev_Mgmt` 抽象**

为了让上层业务（如后续 Modbus RTU 协议栈）用与物理串口（USART2/UART4）完全一致的接口操作 USB 虚拟串口，我们将 USB CDC ACM 封装为 `Dev_Mgmt g_usbserial_dev`（设备名 `"usb"`），并针对 RTOS 并发与大包场景做了 5 项加固：

1. **RX 升级为 1024 B `StreamBuffer` 整块搬运**    

   - 放弃 200 B 逐字节 `xQueueSend`，在 `ux_device_class_cdc_acm_read_callback()` 中直接调用 `xStreamBufferSend(s_rx_stream, data_pointer, length, 0)`，兼顾单字节与 256 B+ 协议帧吞吐。

2. **双锁设计解决 `UX_STANDALONE` 线程安全且零死锁**    

   - `UX_STANDALONE` 内部默认按单线程假设实现，没有内置互斥锁。
   - 引入 `s_tx_mutex`（串行化多任务 `Send()` 调用）和 `s_usbx_lock`（互斥保护 `ux_system_tasks_run()` 与 `write_with_callback()` / `ABORT_PIPE`）：    
     - `Send()` 仅在提交传输和超时中止两个瞬时动作持 `s_usbx_lock`，**释放 `s_usbx_lock` 后再阻塞等待 `s_tx_sem`**；
     - `read_callback` / `write_callback` 仅做非阻塞 `xStreamBufferSend(..., 0)` / `xSemaphoreGive()`，不获取任何互斥锁，彻底杜绝死锁。

3. **TX 超时安全中止（防悬空指针）**    

   - 查阅 `ux_device_class_cdc_acm_ioctl.c` 发现：Standalone 模式下 `UX_SLAVE_CLASS_CDC_ACM_IOCTL_ABORT_PIPE` 会中止端点并重置 `write_state`，但**不会自动清除 `ux_slave_class_cdc_acm_scheduled_write`**。

   - 若超时返回后不清除该标志，下一次 `ux_system_tasks_run()` 会继续访问调用方已失效的栈缓冲区！因此在超时处理中于 `s_usbx_lock` 保护下同时执行：  

     ```c
     s_cdc_acm->ux_slave_class_cdc_acm_scheduled_write = UX_FALSE;
     (void)ux_device_class_cdc_acm_ioctl(s_cdc_acm,
                                         UX_SLAVE_CLASS_CDC_ACM_IOCTL_ABORT_PIPE,
                                         (VOID *)UX_SLAVE_CLASS_CDC_ACM_ENDPOINT_XMIT);
     ```

4. **拔线即时唤醒**    

   - 在 `USBD_CDC_ACM_Deactivate()` 中清空 `s_cdc_acm`，置 `s_tx_status = UX_ERROR` 并 `xSemaphoreGive(s_tx_sem)`，避免正在阻塞等待发送完成的任务傻等到超时。

5. **精简 4 KB 冗余内存与门面隔离**    

   - 清除例程残留的 4 KB 未用 `UserRxBufferFS`/`UserTxBufferFS`；
   - `app/src/app_freertos.c` 不直接 `#include "ux_api.h"`，只通过 `board.h` 的 `board_usb_start()` / `board_usb_tasks_run()` 与 `GetUARTDevice("usb")` 交互。