# v2.4.0

```
Path                                                                                             Size    %
==============================================================================================================
root                                                                                             5044 57.67%
├── _kernel                                                                                        44 0.50%
├── _sw_isr_table                                                                                1280 14.64%
├── arch                                                                                            1 0.01%
│   └── arm                                                                                         1 0.01%
│       └── core                                                                                    1 0.01%
│           └── aarch32                                                                             1 0.01%
│               └── cortex_m                                                                        1 0.01%
│                   └── mpu                                                                         1 0.01%
│                       └── arm_mpu.c                                                               1 0.01%
│                           └── static_regions_num                                                  1 0.01%
├── drivers                                                                                        80 0.91%
│   ├── console                                                                                     4 0.05%
│   │   └── uart_console.c                                                                          4 0.05%
│   │       └── uart_console_dev                                                                    4 0.05%
│   ├── gpio                                                                                       60 0.69%
│   │   └── gpio_mcux_igpio.c                                                                      60 0.69%
│   │       ├── mcux_igpio_0_data                                                                  12 0.14%
│   │       ├── mcux_igpio_1_data                                                                  12 0.14%
│   │       ├── mcux_igpio_2_data                                                                  12 0.14%
│   │       ├── mcux_igpio_3_data                                                                  12 0.14%
│   │       └── mcux_igpio_4_data                                                                  12 0.14%
│   └── timer                                                                                      16 0.18%
│       └── cortex_m_systick.c                                                                     16 0.18%
│           ├── announced_cycles                                                                    4 0.05%
│           ├── cycle_count                                                                         4 0.05%
│           ├── last_load                                                                           4 0.05%
│           └── overflow_cyc                                                                        4 0.05%
├── g_rtcXtalFreq                                                                                   4 0.05%
├── g_xtalFreq                                                                                      4 0.05%
├── kernel                                                                                       2773 31.71%
│   ├── init.c                                                                                   2369 27.09%
│   │   ├── z_idle_stacks                                                                         320 3.66%
│   │   ├── z_main_stack                                                                         2048 23.42%
│   │   └── z_sys_post_kernel                                                                       1 0.01%
│   ├── mempool.c                                                                                 372 4.25%
│   │   ├── _heap_mem_pool                                                                          4 0.05%
│   │   ├── kheap_poolheap__heap_mem_pool                                                         348 3.98%
│   │   └── poolheap__heap_mem_pool                                                                20 0.23%
│   ├── sched.c                                                                                    12 0.14%
│   │   ├── pending_current                                                                         4 0.05%
│   │   ├── slice_max_prio                                                                          4 0.05%
│   │   └── slice_time                                                                              4 0.05%
│   └── timeout.c                                                                                  20 0.23%
│       ├── announce_remaining                                                                      4 0.05%
│       ├── curr_tick                                                                               8 0.09%
│       └── timeout_list                                                                            8 0.09%
├── lib                                                                                             8 0.09%
│   ├── libc                                                                                        4 0.05%
│   │   └── minimal                                                                                 4 0.05%
│   │       └── source                                                                              4 0.05%
│   │           └── stdout                                                                          4 0.05%
│   │               └── stdout_console.c                                                            4 0.05%
│   │                   └── _stdout_hook                                                            4 0.05%
│   └── os                                                                                          4 0.05%
│       └── printk.c                                                                                4 0.05%
│           └── _char_out                                                                           4 0.05%
├── my_stack_area                                                                                 512 5.85%
├── my_stack_area_0                                                                               512 5.85%
├── my_thread                                                                                     160 1.83%
├── my_thread_0                                                                                   160 1.83%
├── tests                                                                                         840 9.60%
│   └── benchmarks                                                                                840 9.60%
│       └── footprints                                                                            840 9.60%
│           └── src                                                                               840 9.60%
│               ├── libc.c                                                                         32 0.37%
│               │   └── new_string                                                                 32 0.37%
│               ├── semaphore.c                                                                    16 0.18%
│               │   └── semaphore0                                                                 16 0.18%
│               ├── system_thread.c                                                                16 0.18%
│               │   └── yield_sem                                                                  16 0.18%
│               ├── timer.c                                                                        72 0.82%
│               │   ├── tdata                                                                      16 0.18%
│               │   └── timer0                                                                     56 0.64%
│               └── workq.c                                                                       704 8.05%
│                   ├── sync_sema                                                                  16 0.18%
│                   ├── workq                                                                     176 2.01%
│                   └── workq_stack                                                               512 5.85%
├── z_idle_threads                                                                                160 1.83%
├── z_interrupt_stacks                                                                           2048 23.42%
└── z_main_thread                                                                                 160 1.83%
==============================================================================================================
                                                                                                 8746

```