# v2.4.0

```
Path                                                                                             Size    %
==============================================================================================================
root                                                                                             2040 6.93%
├── CSWTCH.18                                                                                      20 0.07%
├── __aeabi_ldiv0                                                                                   2 0.01%
├── __udivmoddi4                                                                                  706 2.40%
├── _sw_isr_table                                                                                1280 4.35%
├── arch                                                                                         1778 6.04%
│   └── arm                                                                                      1778 6.04%
│       └── core                                                                                 1778 6.04%
│           └── aarch32                                                                          1778 6.04%
│               ├── cortex_m                                                                     1360 4.62%
│               │   ├── fault.c                                                                   868 2.95%
│               │   │   ├── bus_fault.isra.0                                                      180 0.61%
│               │   │   ├── mem_manage_fault.isra.0                                               168 0.57%
│               │   │   ├── usage_fault.isra.0                                                    152 0.52%
│               │   │   ├── z_arm_fault                                                           352 1.20%
│               │   │   └── z_arm_fault_init                                                       16 0.05%
│               │   ├── irq_init.c                                                                 24 0.08%
│               │   │   └── z_arm_interrupt_init                                                   24 0.08%
│               │   ├── mpu                                                                       380 1.29%
│               │   │   ├── arm_core_mpu.c                                                         64 0.22%
│               │   │   │   ├── log_const_mpu                                                       8 0.03%
│               │   │   │   └── z_arm_configure_static_mpu_regions                                 56 0.19%
│               │   │   └── arm_mpu.c                                                             316 1.07%
│               │   │       ├── __init_sys_init_arm_mpu_init0                                       8 0.03%
│               │   │       ├── arm_core_mpu_configure_static_mpu_regions                          20 0.07%
│               │   │       ├── arm_core_mpu_disable                                               16 0.05%
│               │   │       ├── arm_core_mpu_enable                                                20 0.07%
│               │   │       ├── arm_mpu_init                                                       92 0.31%
│               │   │       └── mpu_configure_regions                                             160 0.54%
│               │   └── thread_abort.c                                                             88 0.30%
│               │       └── z_impl_k_thread_abort                                                  88 0.30%
│               ├── fatal.c                                                                       100 0.34%
│               │   ├── z_arm_fatal_error                                                          92 0.31%
│               │   └── z_do_kernel_oops                                                            8 0.03%
│               ├── irq_manage.c                                                                   84 0.29%
│               │   ├── arch_irq_enable                                                            32 0.11%
│               │   ├── z_arm_irq_priority_set                                                     44 0.15%
│               │   └── z_irq_spurious                                                              8 0.03%
│               ├── nmi.c                                                                          14 0.05%
│               │   └── z_arm_nmi                                                                  14 0.05%
│               ├── prep_c.c                                                                       68 0.23%
│               │   └── z_arm_prep_c                                                               68 0.23%
│               ├── swap.c                                                                         56 0.19%
│               │   └── arch_swap                                                                  56 0.19%
│               └── thread.c                                                                       96 0.33%
│                   ├── arch_new_thread                                                            48 0.16%
│                   └── arch_switch_to_main_thread                                                 48 0.16%
├── boards                                                                                        112 0.38%
│   └── arm                                                                                       112 0.38%
│       └── mimxrt1064_evk                                                                        112 0.38%
│           └── pinmux.c                                                                          112 0.38%
│               ├── __init_sys_init_mimxrt1064_evk_init0                                            8 0.03%
│               ├── log_const_mimxrt1064_evk                                                        8 0.03%
│               └── mimxrt1064_evk_init                                                            96 0.33%
├── drivers                                                                                      1888 6.41%
│   ├── clock_control                                                                             164 0.56%
│   │   └── clock_control_mcux_ccm.c                                                              164 0.56%
│   │       ├── __device_mcux_ccm                                                                  16 0.05%
│   │       ├── __init___device_mcux_ccm                                                            8 0.03%
│   │       ├── log_const_clock_control                                                             8 0.03%
│   │       ├── mcux_ccm_driver_api                                                                20 0.07%
│   │       ├── mcux_ccm_get_subsys_rate                                                          104 0.35%
│   │       ├── mcux_ccm_init                                                                       4 0.01%
│   │       └── mcux_ccm_on                                                                         4 0.01%
│   ├── console                                                                                    92 0.31%
│   │   └── uart_console.c                                                                         92 0.31%
│   │       ├── __init_sys_init_uart_console_init0                                                  8 0.03%
│   │       ├── console_out                                                                        40 0.14%
│   │       └── uart_console_init                                                                  44 0.15%
│   ├── gpio                                                                                      864 2.93%
│   │   └── gpio_mcux_igpio.c                                                                     864 2.93%
│   │       ├── __device_mcux_igpio_0                                                              16 0.05%
│   │       ├── __device_mcux_igpio_1                                                              16 0.05%
│   │       ├── __device_mcux_igpio_2                                                              16 0.05%
│   │       ├── __device_mcux_igpio_3                                                              16 0.05%
│   │       ├── __device_mcux_igpio_4                                                              16 0.05%
│   │       ├── __init___device_mcux_igpio_0                                                        8 0.03%
│   │       ├── __init___device_mcux_igpio_1                                                        8 0.03%
│   │       ├── __init___device_mcux_igpio_2                                                        8 0.03%
│   │       ├── __init___device_mcux_igpio_3                                                        8 0.03%
│   │       ├── __init___device_mcux_igpio_4                                                        8 0.03%
│   │       ├── mcux_igpio_0_config                                                                 8 0.03%
│   │       ├── mcux_igpio_0_init                                                                  38 0.13%
│   │       ├── mcux_igpio_1_config                                                                 8 0.03%
│   │       ├── mcux_igpio_1_init                                                                  38 0.13%
│   │       ├── mcux_igpio_2_config                                                                 8 0.03%
│   │       ├── mcux_igpio_2_init                                                                  38 0.13%
│   │       ├── mcux_igpio_3_config                                                                 8 0.03%
│   │       ├── mcux_igpio_3_init                                                                  38 0.13%
│   │       ├── mcux_igpio_4_config                                                                 8 0.03%
│   │       ├── mcux_igpio_4_init                                                                  38 0.13%
│   │       ├── mcux_igpio_configure                                                               66 0.22%
│   │       ├── mcux_igpio_driver_api                                                              36 0.12%
│   │       ├── mcux_igpio_manage_callback                                                         86 0.29%
│   │       ├── mcux_igpio_pin_interrupt_configure                                                204 0.69%
│   │       ├── mcux_igpio_port_clear_bits_raw                                                     12 0.04%
│   │       ├── mcux_igpio_port_get_raw                                                            12 0.04%
│   │       ├── mcux_igpio_port_isr                                                                56 0.19%
│   │       ├── mcux_igpio_port_set_bits_raw                                                       12 0.04%
│   │       ├── mcux_igpio_port_set_masked_raw                                                     18 0.06%
│   │       └── mcux_igpio_port_toggle_bits                                                        12 0.04%
│   ├── serial                                                                                    260 0.88%
│   │   └── uart_mcux_lpuart.c                                                                    260 0.88%
│   │       ├── __device_uart_0                                                                    16 0.05%
│   │       ├── __init___device_uart_0                                                              8 0.03%
│   │       ├── mcux_lpuart_0_config                                                               16 0.05%
│   │       ├── mcux_lpuart_driver_api                                                             20 0.07%
│   │       ├── mcux_lpuart_err_check                                                              44 0.15%
│   │       ├── mcux_lpuart_init                                                                   70 0.24%
│   │       ├── mcux_lpuart_poll_in                                                                64 0.22%
│   │       └── mcux_lpuart_poll_out                                                               22 0.07%
│   └── timer                                                                                     508 1.73%
│       ├── cortex_m_systick.c                                                                    484 1.64%
│       │   ├── elapsed                                                                            60 0.20%
│       │   ├── z_clock_driver_init                                                                56 0.19%
│       │   ├── z_clock_elapsed                                                                    60 0.20%
│       │   ├── z_clock_isr                                                                        68 0.23%
│       │   ├── z_clock_set_timeout                                                               196 0.67%
│       │   └── z_timer_cycle_get_32                                                               44 0.15%
│       └── sys_clock_init.c                                                                       24 0.08%
│           ├── __device_sys_init_z_clock_driver_init0                                             16 0.05%
│           └── __init___device_sys_init_z_clock_driver_init0                                       8 0.03%
├── include                                                                                        48 0.16%
│   └── kernel.h                                                                                   48 0.16%
│       └── k_work_submit_to_queue                                                                 48 0.16%
├── kernel                                                                                       6780 23.02%
│   ├── device.c                                                                                  204 0.69%
│   │   ├── z_device_ready                                                                         44 0.15%
│   │   ├── z_impl_device_get_binding                                                              80 0.27%
│   │   └── z_sys_init_run_level                                                                   80 0.27%
│   ├── errno.c                                                                                     4 0.01%
│   │   └── _k_neg_eagain                                                                           4 0.01%
│   ├── fatal.c                                                                                   206 0.70%
│   │   ├── arch_system_halt                                                                       18 0.06%
│   │   ├── k_sys_fatal_error_handler                                                              24 0.08%
│   │   └── z_fatal_error                                                                         164 0.56%
│   ├── idle.c                                                                                     40 0.14%
│   │   └── idle                                                                                   40 0.14%
│   ├── include                                                                                    22 0.07%
│   │   ├── kernel_offsets.h                                                                        2 0.01%
│   │   │   └── _OffsetAbsSyms                                                                      2 0.01%
│   │   └── ksched.h                                                                               20 0.07%
│   │       └── z_reschedule_unlocked                                                              20 0.07%
│   ├── init.c                                                                                    420 1.43%
│   │   ├── bg_thread_main                                                                         72 0.24%
│   │   ├── log_const_os                                                                            8 0.03%
│   │   ├── z_bss_zero                                                                             20 0.07%
│   │   ├── z_cstart                                                                              268 0.91%
│   │   └── z_data_copy                                                                            52 0.18%
│   ├── kheap.c                                                                                   310 1.05%
│   │   ├── __init_sys_init_statics_init2                                                           8 0.03%
│   │   ├── k_heap_alloc                                                                          134 0.46%
│   │   ├── k_heap_free                                                                            58 0.20%
│   │   ├── k_heap_init                                                                            16 0.05%
│   │   ├── k_mem_pool_alloc                                                                       50 0.17%
│   │   ├── k_mem_pool_free_id                                                                      8 0.03%
│   │   └── statics_init                                                                           36 0.12%
│   ├── mempool.c                                                                                 142 0.48%
│   │   ├── _heap_mem_pool                                                                          4 0.01%
│   │   ├── k_free                                                                                 10 0.03%
│   │   ├── k_malloc                                                                               12 0.04%
│   │   ├── k_mem_pool_malloc                                                                      48 0.16%
│   │   ├── poolheap__heap_mem_pool                                                                20 0.07%
│   │   └── z_thread_malloc                                                                        48 0.16%
│   ├── mutex.c                                                                                   398 1.35%
│   │   ├── z_impl_k_mutex_init                                                                    14 0.05%
│   │   ├── z_impl_k_mutex_lock                                                                   240 0.81%
│   │   └── z_impl_k_mutex_unlock                                                                 144 0.49%
│   ├── queue.c                                                                                   340 1.15%
│   │   ├── k_queue_append                                                                         10 0.03%
│   │   ├── queue_insert                                                                          186 0.63%
│   │   ├── z_impl_k_queue_get                                                                    104 0.35%
│   │   ├── z_impl_k_queue_init                                                                    16 0.05%
│   │   └── z_queue_node_peek                                                                      24 0.08%
│   ├── sched.c                                                                                  2402 8.16%
│   │   ├── add_to_waitq_locked                                                                    86 0.29%
│   │   ├── k_sched_lock                                                                           40 0.14%
│   │   ├── k_sched_time_slice_set                                                                 64 0.22%
│   │   ├── k_sched_unlock                                                                         56 0.19%
│   │   ├── move_thread_to_end_of_prio_q                                                          116 0.39%
│   │   ├── pend                                                                                   76 0.26%
│   │   ├── ready_thread                                                                          104 0.35%
│   │   ├── unpend_thread_no_timeout                                                               24 0.08%
│   │   ├── unready_thread                                                                         52 0.18%
│   │   ├── update_cache                                                                           72 0.24%
│   │   ├── z_find_first_thread_to_unpend                                                          32 0.11%
│   │   ├── z_impl_k_current_get                                                                   12 0.04%
│   │   ├── z_impl_k_sleep                                                                         64 0.22%
│   │   ├── z_impl_k_thread_join                                                                  136 0.46%
│   │   ├── z_impl_k_thread_priority_get                                                            6 0.02%
│   │   ├── z_impl_k_thread_priority_set                                                            4 0.01%
│   │   ├── z_impl_k_thread_resume                                                                 48 0.16%
│   │   ├── z_impl_k_thread_suspend                                                               104 0.35%
│   │   ├── z_impl_k_yield                                                                        156 0.53%
│   │   ├── z_pend_curr                                                                            40 0.14%
│   │   ├── z_priq_dumb_best                                                                       20 0.07%
│   │   ├── z_priq_dumb_remove                                                                     44 0.15%
│   │   ├── z_ready_thread                                                                         32 0.11%
│   │   ├── z_reschedule                                                                           36 0.12%
│   │   ├── z_reschedule_irqlock                                                                   24 0.08%
│   │   ├── z_reset_time_slice                                                                     44 0.15%
│   │   ├── z_sched_init                                                                           24 0.08%
│   │   ├── z_sched_start                                                                          60 0.20%
│   │   ├── z_set_prio                                                                            136 0.46%
│   │   ├── z_thread_priority_set                                                                  32 0.11%
│   │   ├── z_thread_single_abort                                                                 188 0.64%
│   │   ├── z_thread_timeout                                                                       64 0.22%
│   │   ├── z_tick_sleep.part.0                                                                    92 0.31%
│   │   ├── z_time_slice                                                                          132 0.45%
│   │   ├── z_unpend_all                                                                           32 0.11%
│   │   ├── z_unpend_first_thread                                                                  74 0.25%
│   │   ├── z_unpend_thread                                                                        44 0.15%
│   │   └── z_unpend_thread_no_timeout                                                             32 0.11%
│   ├── sem.c                                                                                     176 0.60%
│   │   ├── z_impl_k_sem_give                                                                      68 0.23%
│   │   ├── z_impl_k_sem_init                                                                      24 0.08%
│   │   └── z_impl_k_sem_take                                                                      84 0.29%
│   ├── thread.c                                                                                  464 1.58%
│   │   ├── k_is_in_isr                                                                            12 0.04%
│   │   ├── k_thread_name_get                                                                       4 0.01%
│   │   ├── z_impl_k_busy_wait                                                                     44 0.15%
│   │   ├── z_impl_k_thread_create                                                                 88 0.30%
│   │   ├── z_impl_k_thread_name_set                                                               32 0.11%
│   │   ├── z_impl_k_thread_start                                                                   4 0.01%
│   │   ├── z_init_static_threads                                                                 152 0.52%
│   │   └── z_setup_new_thread                                                                    128 0.43%
│   ├── timeout.c                                                                                 922 3.13%
│   │   ├── elapsed                                                                                20 0.07%
│   │   ├── next_timeout                                                                           80 0.27%
│   │   ├── remove_timeout                                                                         52 0.18%
│   │   ├── timeout_list                                                                            8 0.03%
│   │   ├── z_abort_timeout                                                                        44 0.15%
│   │   ├── z_add_timeout                                                                         272 0.92%
│   │   ├── z_clock_announce                                                                      216 0.73%
│   │   ├── z_get_next_timeout_expiry                                                              32 0.11%
│   │   ├── z_impl_k_uptime_ticks                                                                   4 0.01%
│   │   ├── z_set_timeout_expiry                                                                   52 0.18%
│   │   ├── z_tick_get                                                                             52 0.18%
│   │   ├── z_tick_get_32                                                                           8 0.03%
│   │   └── z_timeout_end_calc                                                                     82 0.28%
│   ├── timer.c                                                                                   352 1.20%
│   │   ├── k_timer_init                                                                           24 0.08%
│   │   ├── z_impl_k_timer_start                                                                  184 0.62%
│   │   ├── z_impl_k_timer_stop                                                                    68 0.23%
│   │   └── z_timer_expiration_handler                                                             76 0.26%
│   └── work_q.c                                                                                  378 1.28%
│       ├── k_delayed_work_init                                                                    16 0.05%
│       ├── k_delayed_work_submit_to_queue                                                        128 0.43%
│       ├── k_work_q_start                                                                         76 0.26%
│       ├── work_cancel                                                                           148 0.50%
│       └── work_timeout                                                                           10 0.03%
├── levels.10948                                                                                   20 0.07%
├── lib                                                                                          2480 8.42%
│   ├── libc                                                                                      324 1.10%
│   │   └── minimal                                                                               324 1.10%
│   │       ├── include                                                                           302 1.03%
│   │       │   └── string.h                                                                      302 1.03%
│   │       │       ├── memcmp                                                                     32 0.11%
│   │       │       ├── memcpy                                                                     86 0.29%
│   │       │       ├── memset                                                                     70 0.24%
│   │       │       ├── strcmp                                                                     24 0.08%
│   │       │       ├── strcpy                                                                     20 0.07%
│   │       │       ├── strlen                                                                     14 0.05%
│   │       │       ├── strncpy                                                                    38 0.13%
│   │       │       └── strnlen                                                                    18 0.06%
│   │       └── source                                                                             22 0.07%
│   │           └── stdout                                                                         22 0.07%
│   │               └── stdout_console.c                                                           22 0.07%
│   │                   ├── __stdout_hook_install                                                  12 0.04%
│   │                   ├── _stdout_hook                                                            4 0.01%
│   │                   └── _stdout_hook_default                                                    6 0.02%
│   └── os                                                                                       2156 7.32%
│       ├── heap.c                                                                                984 3.34%
│       │   ├── alloc_chunk                                                                       130 0.44%
│       │   ├── free_list_add                                                                     138 0.47%
│       │   ├── free_list_remove                                                                   46 0.16%
│       │   ├── free_list_remove_bidx                                                              94 0.32%
│       │   ├── merge_chunks                                                                       60 0.20%
│       │   ├── split_chunks                                                                       78 0.26%
│       │   ├── sys_heap_alloc                                                                    104 0.35%
│       │   ├── sys_heap_free                                                                     170 0.58%
│       │   └── sys_heap_init                                                                     164 0.56%
│       ├── heap.h                                                                                138 0.47%
│       │   ├── bucket_idx                                                                         26 0.09%
│       │   ├── chunk_field                                                                        22 0.07%
│       │   ├── chunk_set                                                                          22 0.07%
│       │   ├── chunk_size                                                                         12 0.04%
│       │   ├── set_chunk_size                                                                      8 0.03%
│       │   └── set_chunk_used                                                                     48 0.16%
│       ├── printk.c                                                                              948 3.22%
│       │   ├── __printk_hook_install                                                              12 0.04%
│       │   ├── _char_out                                                                           4 0.01%
│       │   ├── arch_printk_char_out                                                                4 0.01%
│       │   ├── char_out                                                                           16 0.05%
│       │   ├── print_digits                                                                      152 0.52%
│       │   ├── printk                                                                             26 0.09%
│       │   ├── snprintk                                                                           26 0.09%
│       │   ├── str_out                                                                            36 0.12%
│       │   ├── vprintk                                                                            28 0.10%
│       │   ├── vsnprintk                                                                          40 0.14%
│       │   └── z_vprintk                                                                         604 2.05%
│       ├── thread_entry.c                                                                         20 0.07%
│       │   └── z_thread_entry                                                                     20 0.07%
│       └── work_q.c                                                                               66 0.22%
│           └── z_work_q_main                                                                      66 0.22%
├── mcux_ccm_off                                                                                    4 0.01%
├── modules                                                                                      3032 10.30%
│   └── hal                                                                                      3032 10.30%
│       └── nxp                                                                                  3032 10.30%
│           └── mcux                                                                             3032 10.30%
│               ├── boards                                                                       1584 5.38%
│               │   └── evkmimxrt1064                                                            1584 5.38%
│               │       ├── evkmimxrt1064_flexspi_nor_config.c                                    512 1.74%
│               │       │   └── qspiflash_config                                                  512 1.74%
│               │       └── evkmimxrt1064_sdram_ini_dcd.c                                        1072 3.64%
│               │           └── dcd_data                                                         1072 3.64%
│               ├── devices                                                                       820 2.78%
│               │   └── MIMXRT1064                                                                820 2.78%
│               │       ├── fsl_clock.c                                                           684 2.32%
│               │       │   ├── CLOCK_GetPllFreq                                                  444 1.51%
│               │       │   ├── CLOCK_InitArmPll                                                   68 0.23%
│               │       │   ├── CLOCK_InitSysPll                                                  104 0.35%
│               │       │   └── CLOCK_InitUsb1Pll                                                  68 0.23%
│               │       └── fsl_clock.h                                                           136 0.46%
│               │           ├── CLOCK_ControlGate                                                  36 0.12%
│               │           ├── CLOCK_GetOscFreq                                                   32 0.11%
│               │           └── CLOCK_SetMux                                                       68 0.23%
│               └── drivers                                                                       628 2.13%
│                   └── imx                                                                       628 2.13%
│                       ├── fsl_flexspi_nor_boot.h                                                 16 0.05%
│                       │   └── boot_data                                                          16 0.05%
│                       └── fsl_lpuart.c                                                          612 2.08%
│                           ├── LPUART_ClearStatusFlags                                            72 0.24%
│                           ├── LPUART_GetDefaultConfig                                            30 0.10%
│                           ├── LPUART_GetInstance                                                 28 0.10%
│                           ├── LPUART_GetStatusFlags                                              16 0.05%
│                           ├── LPUART_Init                                                       412 1.40%
│                           ├── s_lpuartBases                                                      36 0.12%
│                           └── s_lpuartClock                                                      18 0.06%
├── mpu_config                                                                                      8 0.03%
├── soc                                                                                           586 1.99%
│   └── arm                                                                                       586 1.99%
│       ├── common                                                                                 24 0.08%
│       │   └── cortex_m                                                                           24 0.08%
│       │       └── arm_mpu_regions.c                                                              24 0.08%
│       │           └── mpu_regions                                                                24 0.08%
│       └── nxp_imx                                                                               562 1.91%
│           └── rt                                                                                562 1.91%
│               └── soc.c                                                                         562 1.91%
│                   ├── __init_sys_init_imxrt_init0                                                 8 0.03%
│                   ├── armPllConfig                                                                8 0.03%
│                   ├── image_vector_table                                                         32 0.11%
│                   ├── imxrt_init                                                                492 1.67%
│                   ├── sysPllConfig                                                               20 0.07%
│                   └── usb1PllConfig                                                               2 0.01%
└── tests                                                                                        1981 6.73%
    └── benchmarks                                                                               1981 6.73%
        └── footprints                                                                           1981 6.73%
            ├── build                                                                             642 2.18%
            │   └── zephyr                                                                        642 2.18%
            │       ├── isr_tables.c                                                              640 2.17%
            │       │   └── _irq_vector_table                                                     640 2.17%
            │       └── misc                                                                        2 0.01%
            │           └── generated                                                               2 0.01%
            │               └── configs.c                                                           2 0.01%
            │                   └── _ConfigAbsSyms                                                  2 0.01%
            └── src                                                                              1339 4.55%
                ├── heap.c                                                                         32 0.11%
                │   └── run_heap_malloc_free                                                       32 0.11%
                ├── libc.c                                                                         93 0.32%
                │   ├── const_string                                                                9 0.03%
                │   └── run_libc                                                                   84 0.29%
                ├── main.c                                                                         60 0.20%
                │   └── main                                                                       60 0.20%
                ├── mutex.c                                                                        34 0.12%
                │   └── run_mutex                                                                  34 0.12%
                ├── semaphore.c                                                                   144 0.49%
                │   ├── run_semaphore                                                              96 0.33%
                │   ├── semaphore0                                                                 16 0.05%
                │   └── thread_fn                                                                  32 0.11%
                ├── system_thread.c                                                               364 1.24%
                │   ├── run_thread_system                                                         272 0.92%
                │   ├── thread_suspend                                                             12 0.04%
                │   ├── thread_swap                                                                12 0.04%
                │   ├── thread_yield0                                                              32 0.11%
                │   ├── thread_yield1                                                              20 0.07%
                │   └── yield_sem                                                                  16 0.05%
                ├── timer.c                                                                       292 0.99%
                │   ├── run_timer                                                                  96 0.33%
                │   ├── thread_fn                                                                 164 0.56%
                │   ├── timer_expire                                                               16 0.05%
                │   └── timer_stop                                                                 16 0.05%
                └── workq.c                                                                       320 1.09%
                    ├── delayed_workq_thread                                                       60 0.20%
                    ├── run_workq                                                                 160 0.54%
                    ├── simple_workq_thread                                                        88 0.30%
                    └── workq_func                                                                 12 0.04%
==============================================================================================================
                                                                                                29448

```