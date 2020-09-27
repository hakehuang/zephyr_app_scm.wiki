# v2.4.0

FRDM_K64F

```

Path                                                                                             Size    %
==============================================================================================================
root                                                                                             4452 54.44%
├── _kernel                                                                                        44 0.54%
├── _sw_isr_table                                                                                 688 8.41%
├── arch                                                                                            1 0.01%
│   └── arm                                                                                         1 0.01%
│       └── core                                                                                    1 0.01%
│           └── aarch32                                                                             1 0.01%
│               └── cortex_m                                                                        1 0.01%
│                   └── mpu                                                                         1 0.01%
│                       └── nxp_mpu.c                                                               1 0.01%
│                           └── static_regions_num                                                  1 0.01%
├── drivers                                                                                        96 1.17%
│   ├── console                                                                                     4 0.05%
│   │   └── uart_console.c                                                                          4 0.05%
│   │       └── uart_console_dev                                                                    4 0.05%
│   ├── gpio                                                                                       60 0.73%
│   │   └── gpio_mcux.c                                                                            60 0.73%
│   │       ├── gpio_mcux_port0_data                                                               12 0.15%
│   │       ├── gpio_mcux_port1_data                                                               12 0.15%
│   │       ├── gpio_mcux_port2_data                                                               12 0.15%
│   │       ├── gpio_mcux_port3_data                                                               12 0.15%
│   │       └── gpio_mcux_port4_data                                                               12 0.15%
│   ├── serial                                                                                     16 0.20%
│   │   └── uart_mcux.c                                                                            16 0.20%
│   │       ├── uart_mcux_0_data                                                                    8 0.10%
│   │       └── uart_mcux_1_data                                                                    8 0.10%
│   └── timer                                                                                      16 0.20%
│       └── cortex_m_systick.c                                                                     16 0.20%
│           ├── announced_cycles                                                                    4 0.05%
│           ├── cycle_count                                                                         4 0.05%
│           ├── last_load                                                                           4 0.05%
│           └── overflow_cyc                                                                        4 0.05%
├── g_xtal0Freq                                                                                     4 0.05%
├── g_xtal32Freq                                                                                    4 0.05%
├── kernel                                                                                       2773 33.91%
│   ├── init.c                                                                                   2369 28.97%
│   │   ├── z_idle_stacks                                                                         320 3.91%
│   │   ├── z_main_stack                                                                         2048 25.04%
│   │   └── z_sys_post_kernel                                                                       1 0.01%
│   ├── mempool.c                                                                                 372 4.55%
│   │   ├── _heap_mem_pool                                                                          4 0.05%
│   │   ├── kheap_poolheap__heap_mem_pool                                                         348 4.26%
│   │   └── poolheap__heap_mem_pool                                                                20 0.24%
│   ├── sched.c                                                                                    12 0.15%
│   │   ├── pending_current                                                                         4 0.05%
│   │   ├── slice_max_prio                                                                          4 0.05%
│   │   └── slice_time                                                                              4 0.05%
│   └── timeout.c                                                                                  20 0.24%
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
├── modules                                                                                         8 0.10%
│   └── hal                                                                                         8 0.10%
│       └── nxp                                                                                     8 0.10%
│           └── mcux                                                                                8 0.10%
│               └── devices                                                                         8 0.10%
│                   └── MK64F12                                                                     8 0.10%
│                       └── fsl_clock.c                                                             8 0.10%
│                           ├── s_fastIrcFreq                                                       4 0.05%
│                           └── s_slowIrcFreq                                                       4 0.05%
├── my_stack_area                                                                                 512 6.26%
├── my_stack_area_0                                                                               512 6.26%
├── my_thread                                                                                     160 1.96%
├── my_thread_0                                                                                   160 1.96%
├── tests                                                                                         840 10.27%
│   └── benchmarks                                                                                840 10.27%
│       └── footprints                                                                            840 10.27%
│           └── src                                                                               840 10.27%
│               ├── libc.c                                                                         32 0.39%
│               │   └── new_string                                                                 32 0.39%
│               ├── semaphore.c                                                                    16 0.20%
│               │   └── semaphore0                                                                 16 0.20%
│               ├── system_thread.c                                                                16 0.20%
│               │   └── yield_sem                                                                  16 0.20%
│               ├── timer.c                                                                        72 0.88%
│               │   ├── tdata                                                                      16 0.20%
│               │   └── timer0                                                                     56 0.68%
│               └── workq.c                                                                       704 8.61%
│                   ├── sync_sema                                                                  16 0.20%
│                   ├── workq                                                                     176 2.15%
│                   └── workq_stack                                                               512 6.26%
├── z_idle_threads                                                                                160 1.96%
├── z_interrupt_stacks                                                                           2048 25.04%
└── z_main_thread                                                                                 160 1.96%
==============================================================================================================

```