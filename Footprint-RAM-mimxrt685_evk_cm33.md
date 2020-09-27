# v2.4.0

```
Path                                                                                             Size    %
==============================================================================================================
root                                                                                             4249 52.39%
├── _kernel                                                                                        44 0.54%
├── _sw_isr_table                                                                                 480 5.92%
├── arch                                                                                           21 0.26%
│   └── arm                                                                                        21 0.26%
│       └── core                                                                                   21 0.26%
│           └── aarch32                                                                            21 0.26%
│               └── cortex_m                                                                       21 0.26%
│                   └── mpu                                                                        21 0.26%
│                       ├── arm_mpu.c                                                               1 0.01%
│                       │   └── static_regions_num                                                  1 0.01%
│                       └── arm_mpu_v8_internal.h                                                  20 0.25%
│                           └── dyn_reg_info                                                       20 0.25%
├── drivers                                                                                       188 2.32%
│   ├── console                                                                                     4 0.05%
│   │   └── uart_console.c                                                                          4 0.05%
│   │       └── uart_console_dev                                                                    4 0.05%
│   ├── gpio                                                                                      160 1.97%
│   │   └── gpio_mcux_lpc.c                                                                       160 1.97%
│   │       ├── gpio_mcux_lpc_port0_data                                                           80 0.99%
│   │       └── gpio_mcux_lpc_port1_data                                                           80 0.99%
│   ├── serial                                                                                      8 0.10%
│   │   └── uart_mcux_flexcomm.c                                                                    8 0.10%
│   │       └── mcux_flexcomm_0_data                                                                8 0.10%
│   └── timer                                                                                      16 0.20%
│       └── cortex_m_systick.c                                                                     16 0.20%
│           ├── announced_cycles                                                                    4 0.05%
│           ├── cycle_count                                                                         4 0.05%
│           ├── last_load                                                                           4 0.05%
│           └── overflow_cyc                                                                        4 0.05%
├── g_clkinFreq                                                                                     4 0.05%
├── g_mclkFreq                                                                                      4 0.05%
├── g_xtalFreq                                                                                      4 0.05%
├── kernel                                                                                       2773 34.19%
│   ├── init.c                                                                                   2369 29.21%
│   │   ├── z_idle_stacks                                                                         320 3.95%
│   │   ├── z_main_stack                                                                         2048 25.25%
│   │   └── z_sys_post_kernel                                                                       1 0.01%
│   ├── mempool.c                                                                                 372 4.59%
│   │   ├── _heap_mem_pool                                                                          4 0.05%
│   │   ├── kheap_poolheap__heap_mem_pool                                                         348 4.29%
│   │   └── poolheap__heap_mem_pool                                                                20 0.25%
│   ├── sched.c                                                                                    12 0.15%
│   │   ├── pending_current                                                                         4 0.05%
│   │   ├── slice_max_prio                                                                          4 0.05%
│   │   └── slice_time                                                                              4 0.05%
│   └── timeout.c                                                                                  20 0.25%
│       ├── announce_remaining                                                                      4 0.05%
│       ├── curr_tick                                                                               8 0.10%
│       └── timeout_list                                                                            8 0.10%
├── lib                                                                                             8 0.10%
│   ├── libc                                                                                        4 0.05%
│   │   └── minimal                                                                                 4 0.05%
│   │       └── source                                                                              4 0.05%
│   │           └── stdout                                                                          4 0.05%
│   │               └── stdout_console.c                                                            4 0.05%
│   │                   └── _stdout_hook                                                            4 0.05%
│   └── os                                                                                          4 0.05%
│       └── printk.c                                                                                4 0.05%
│           └── _char_out                                                                           4 0.05%
├── modules                                                                                        32 0.39%
│   └── hal                                                                                        32 0.39%
│       └── nxp                                                                                    32 0.39%
│           └── mcux                                                                               32 0.39%
│               └── drivers                                                                        32 0.39%
│                   └── imxrt6xx                                                                   32 0.39%
│                       └── fsl_pint.c                                                             32 0.39%
│                           └── s_pintCallback                                                     32 0.39%
├── my_stack_area                                                                                 512 6.31%
├── my_stack_area_0                                                                               512 6.31%
├── my_thread                                                                                     160 1.97%
├── my_thread_0                                                                                   160 1.97%
├── pint_inited.10950                                                                               1 0.01%
├── tests                                                                                         840 10.36%
│   └── benchmarks                                                                                840 10.36%
│       └── footprints                                                                            840 10.36%
│           └── src                                                                               840 10.36%
│               ├── libc.c                                                                         32 0.39%
│               │   └── new_string                                                                 32 0.39%
│               ├── semaphore.c                                                                    16 0.20%
│               │   └── semaphore0                                                                 16 0.20%
│               ├── system_thread.c                                                                16 0.20%
│               │   └── yield_sem                                                                  16 0.20%
│               ├── timer.c                                                                        72 0.89%
│               │   ├── tdata                                                                      16 0.20%
│               │   └── timer0                                                                     56 0.69%
│               └── workq.c                                                                       704 8.68%
│                   ├── sync_sema                                                                  16 0.20%
│                   ├── workq                                                                     176 2.17%
│                   └── workq_stack                                                               512 6.31%
├── z_idle_threads                                                                                160 1.97%
├── z_interrupt_stacks                                                                           2048 25.25%
└── z_main_thread                                                                                 160 1.97%
==============================================================================================================
                                                                                                 8111

```