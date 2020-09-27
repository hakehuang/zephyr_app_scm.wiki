# v2.4.0

```
Path                                                                                             Size    %
==============================================================================================================
root                                                                                             1244 4.51%
├── CSWTCH.18                                                                                      20 0.07%
├── __aeabi_idiv0                                                                                   2 0.01%
├── __udivmoddi4                                                                                  708 2.57%
├── _sw_isr_table                                                                                 480 1.74%
├── arch                                                                                         2560 9.29%
│   └── arm                                                                                      2560 9.29%
│       └── core                                                                                 2560 9.29%
│           └── aarch32                                                                          2560 9.29%
│               ├── cortex_m                                                                     2134 7.74%
│               │   ├── cmse                                                                       18 0.07%
│               │   │   └── arm_core_cmse.c                                                        18 0.07%
│               │   │       └── arm_cmse_mpu_region_get                                            18 0.07%
│               │   ├── fault.c                                                                  1128 4.09%
│               │   │   ├── bus_fault.isra.0                                                      180 0.65%
│               │   │   ├── mem_manage_fault.isra.0                                               168 0.61%
│               │   │   ├── secure_fault.isra.0                                                   164 0.59%
│               │   │   ├── usage_fault.isra.0                                                    168 0.61%
│               │   │   ├── z_arm_fault                                                           432 1.57%
│               │   │   └── z_arm_fault_init                                                       16 0.06%
│               │   ├── irq_init.c                                                                 24 0.09%
│               │   │   └── z_arm_interrupt_init                                                   24 0.09%
│               │   ├── mpu                                                                       876 3.18%
│               │   │   ├── arm_core_mpu.c                                                         92 0.33%
│               │   │   │   ├── log_const_mpu                                                       8 0.03%
│               │   │   │   └── z_arm_configure_static_mpu_regions                                 84 0.30%
│               │   │   ├── arm_mpu.c                                                             392 1.42%
│               │   │   │   ├── __init_sys_init_arm_mpu_init0                                       8 0.03%
│               │   │   │   ├── arm_core_mpu_configure_static_mpu_regions                          20 0.07%
│               │   │   │   ├── arm_core_mpu_disable                                               16 0.06%
│               │   │   │   ├── arm_core_mpu_enable                                                20 0.07%
│               │   │   │   ├── arm_core_mpu_mark_areas_for_dynamic_regions                       172 0.62%
│               │   │   │   ├── arm_mpu_init                                                       76 0.28%
│               │   │   │   └── mpu_configure_region                                               80 0.29%
│               │   │   └── arm_mpu_v8_internal.h                                                 392 1.42%
│               │   │       ├── mpu_configure_regions_and_partition.constprop.0                   344 1.25%
│               │   │       └── region_init                                                        48 0.17%
│               │   └── thread_abort.c                                                             88 0.32%
│               │       └── z_impl_k_thread_abort                                                  88 0.32%
│               ├── fatal.c                                                                       100 0.36%
│               │   ├── z_arm_fatal_error                                                          92 0.33%
│               │   └── z_do_kernel_oops                                                            8 0.03%
│               ├── irq_manage.c                                                                   84 0.30%
│               │   ├── arch_irq_enable                                                            32 0.12%
│               │   ├── z_arm_irq_priority_set                                                     44 0.16%
│               │   └── z_irq_spurious                                                              8 0.03%
│               ├── nmi.c                                                                          14 0.05%
│               │   └── z_arm_nmi                                                                  14 0.05%
│               ├── prep_c.c                                                                       68 0.25%
│               │   └── z_arm_prep_c                                                               68 0.25%
│               ├── swap.c                                                                         56 0.20%
│               │   └── arch_swap                                                                  56 0.20%
│               └── thread.c                                                                      104 0.38%
│                   ├── arch_new_thread                                                            56 0.20%
│                   └── arch_switch_to_main_thread                                                 48 0.17%
├── boards                                                                                         36 0.13%
│   └── arm                                                                                        36 0.13%
│       └── mimxrt685_evk                                                                          36 0.13%
│           └── pinmux.c                                                                           36 0.13%
│               ├── __init_sys_init_mimxrt685_evk_pinmux_init0                                      8 0.03%
│               └── mimxrt685_evk_pinmux_init                                                      28 0.10%
├── drivers                                                                                      2430 8.82%
│   ├── console                                                                                    92 0.33%
│   │   └── uart_console.c                                                                         92 0.33%
│   │       ├── __init_sys_init_uart_console_init0                                                  8 0.03%
│   │       ├── console_out                                                                        40 0.15%
│   │       └── uart_console_init                                                                  44 0.16%
│   ├── gpio                                                                                     1144 4.15%
│   │   └── gpio_mcux_lpc.c                                                                      1144 4.15%
│   │       ├── __device_gpio_mcux_lpc_port0                                                       16 0.06%
│   │       ├── __device_gpio_mcux_lpc_port1                                                       16 0.06%
│   │       ├── __init___device_gpio_mcux_lpc_port0                                                 8 0.03%
│   │       ├── __init___device_gpio_mcux_lpc_port1                                                 8 0.03%
│   │       ├── gpio_mcux_lpc_configure                                                           152 0.55%
│   │       ├── gpio_mcux_lpc_driver_api                                                           36 0.13%
│   │       ├── gpio_mcux_lpc_init                                                                 38 0.14%
│   │       ├── gpio_mcux_lpc_manage_cb                                                            86 0.31%
│   │       ├── gpio_mcux_lpc_pin_interrupt_configure                                             252 0.91%
│   │       ├── gpio_mcux_lpc_port0_config                                                         24 0.09%
│   │       ├── gpio_mcux_lpc_port1_config                                                         24 0.09%
│   │       ├── gpio_mcux_lpc_port_clear_bits_raw                                                  18 0.07%
│   │       ├── gpio_mcux_lpc_port_get_raw                                                         20 0.07%
│   │       ├── gpio_mcux_lpc_port_isr                                                            114 0.41%
│   │       ├── gpio_mcux_lpc_port_set_bits_raw                                                    18 0.07%
│   │       ├── gpio_mcux_lpc_port_set_masked_raw                                                  32 0.12%
│   │       ├── gpio_mcux_lpc_port_toggle_bits                                                     18 0.07%
│   │       ├── lpc_gpio_0_init                                                                   132 0.48%
│   │       └── lpc_gpio_1_init                                                                   132 0.48%
│   ├── pinmux                                                                                    136 0.49%
│   │   └── pinmux_mcux_lpc.c                                                                     136 0.49%
│   │       ├── __device_pinmux_port0                                                              16 0.06%
│   │       ├── __device_pinmux_port1                                                              16 0.06%
│   │       ├── __init___device_pinmux_port0                                                        8 0.03%
│   │       ├── __init___device_pinmux_port1                                                        8 0.03%
│   │       ├── pinmux_mcux_driver_api                                                             16 0.06%
│   │       ├── pinmux_mcux_lpc_get                                                                20 0.07%
│   │       ├── pinmux_mcux_lpc_init                                                                4 0.01%
│   │       ├── pinmux_mcux_lpc_port0_config                                                       12 0.04%
│   │       ├── pinmux_mcux_lpc_port1_config                                                       12 0.04%
│   │       ├── pinmux_mcux_lpc_pullup                                                              6 0.02%
│   │       └── pinmux_mcux_lpc_set                                                                18 0.07%
│   ├── serial                                                                                    546 1.98%
│   │   └── uart_mcux_flexcomm.c                                                                  546 1.98%
│   │       ├── __device_uart_0                                                                    16 0.06%
│   │       ├── __init___device_uart_0                                                              8 0.03%
│   │       ├── mcux_flexcomm_0_config                                                             16 0.06%
│   │       ├── mcux_flexcomm_config_func_0                                                        22 0.08%
│   │       ├── mcux_flexcomm_driver_api                                                           76 0.28%
│   │       ├── mcux_flexcomm_err_check                                                            54 0.20%
│   │       ├── mcux_flexcomm_fifo_fill                                                            36 0.13%
│   │       ├── mcux_flexcomm_fifo_read                                                            36 0.13%
│   │       ├── mcux_flexcomm_init                                                                 54 0.20%
│   │       ├── mcux_flexcomm_irq_callback_set                                                      8 0.03%
│   │       ├── mcux_flexcomm_irq_err_disable                                                      12 0.04%
│   │       ├── mcux_flexcomm_irq_err_enable                                                       12 0.04%
│   │       ├── mcux_flexcomm_irq_is_pending                                                       28 0.10%
│   │       ├── mcux_flexcomm_irq_rx_disable                                                       12 0.04%
│   │       ├── mcux_flexcomm_irq_rx_enable                                                        12 0.04%
│   │       ├── mcux_flexcomm_irq_rx_ready                                                         24 0.09%
│   │       ├── mcux_flexcomm_irq_tx_complete                                                      12 0.04%
│   │       ├── mcux_flexcomm_irq_tx_disable                                                       12 0.04%
│   │       ├── mcux_flexcomm_irq_tx_enable                                                        12 0.04%
│   │       ├── mcux_flexcomm_irq_tx_ready                                                         24 0.09%
│   │       ├── mcux_flexcomm_irq_update                                                            4 0.01%
│   │       ├── mcux_flexcomm_isr                                                                  12 0.04%
│   │       ├── mcux_flexcomm_poll_in                                                              26 0.09%
│   │       └── mcux_flexcomm_poll_out                                                             18 0.07%
│   └── timer                                                                                     512 1.86%
│       ├── cortex_m_systick.c                                                                    488 1.77%
│       │   ├── elapsed                                                                            60 0.22%
│       │   ├── z_clock_driver_init                                                                56 0.20%
│       │   ├── z_clock_elapsed                                                                    60 0.22%
│       │   ├── z_clock_isr                                                                        68 0.25%
│       │   ├── z_clock_set_timeout                                                               200 0.73%
│       │   └── z_timer_cycle_get_32                                                               44 0.16%
│       └── sys_clock_init.c                                                                       24 0.09%
│           ├── __device_sys_init_z_clock_driver_init0                                             16 0.06%
│           └── __init___device_sys_init_z_clock_driver_init0                                       8 0.03%
├── include                                                                                        40 0.15%
│   └── kernel.h                                                                                   40 0.15%
│       └── k_work_submit_to_queue                                                                 40 0.15%
├── kernel                                                                                       6770 24.56%
│   ├── device.c                                                                                  204 0.74%
│   │   ├── z_device_ready                                                                         44 0.16%
│   │   ├── z_impl_device_get_binding                                                              80 0.29%
│   │   └── z_sys_init_run_level                                                                   80 0.29%
│   ├── errno.c                                                                                     4 0.01%
│   │   └── _k_neg_eagain                                                                           4 0.01%
│   ├── fatal.c                                                                                   202 0.73%
│   │   ├── arch_system_halt                                                                       18 0.07%
│   │   ├── k_sys_fatal_error_handler                                                              24 0.09%
│   │   └── z_fatal_error                                                                         160 0.58%
│   ├── idle.c                                                                                     40 0.15%
│   │   └── idle                                                                                   40 0.15%
│   ├── include                                                                                    22 0.08%
│   │   ├── kernel_offsets.h                                                                        2 0.01%
│   │   │   └── _OffsetAbsSyms                                                                      2 0.01%
│   │   └── ksched.h                                                                               20 0.07%
│   │       └── z_reschedule_unlocked                                                              20 0.07%
│   ├── init.c                                                                                    432 1.57%
│   │   ├── bg_thread_main                                                                         72 0.26%
│   │   ├── log_const_os                                                                            8 0.03%
│   │   ├── z_bss_zero                                                                             20 0.07%
│   │   ├── z_cstart                                                                              280 1.02%
│   │   └── z_data_copy                                                                            52 0.19%
│   ├── kheap.c                                                                                   310 1.12%
│   │   ├── __init_sys_init_statics_init2                                                           8 0.03%
│   │   ├── k_heap_alloc                                                                          134 0.49%
│   │   ├── k_heap_free                                                                            58 0.21%
│   │   ├── k_heap_init                                                                            16 0.06%
│   │   ├── k_mem_pool_alloc                                                                       50 0.18%
│   │   ├── k_mem_pool_free_id                                                                      8 0.03%
│   │   └── statics_init                                                                           36 0.13%
│   ├── mempool.c                                                                                 142 0.52%
│   │   ├── _heap_mem_pool                                                                          4 0.01%
│   │   ├── k_free                                                                                 10 0.04%
│   │   ├── k_malloc                                                                               12 0.04%
│   │   ├── k_mem_pool_malloc                                                                      48 0.17%
│   │   ├── poolheap__heap_mem_pool                                                                20 0.07%
│   │   └── z_thread_malloc                                                                        48 0.17%
│   ├── mutex.c                                                                                   398 1.44%
│   │   ├── z_impl_k_mutex_init                                                                    14 0.05%
│   │   ├── z_impl_k_mutex_lock                                                                   240 0.87%
│   │   └── z_impl_k_mutex_unlock                                                                 144 0.52%
│   ├── queue.c                                                                                   340 1.23%
│   │   ├── k_queue_append                                                                         10 0.04%
│   │   ├── queue_insert                                                                          186 0.67%
│   │   ├── z_impl_k_queue_get                                                                    104 0.38%
│   │   ├── z_impl_k_queue_init                                                                    16 0.06%
│   │   └── z_queue_node_peek                                                                      24 0.09%
│   ├── sched.c                                                                                  2402 8.71%
│   │   ├── add_to_waitq_locked                                                                    86 0.31%
│   │   ├── k_sched_lock                                                                           40 0.15%
│   │   ├── k_sched_time_slice_set                                                                 64 0.23%
│   │   ├── k_sched_unlock                                                                         56 0.20%
│   │   ├── move_thread_to_end_of_prio_q                                                          116 0.42%
│   │   ├── pend                                                                                   76 0.28%
│   │   ├── ready_thread                                                                          104 0.38%
│   │   ├── unpend_thread_no_timeout                                                               24 0.09%
│   │   ├── unready_thread                                                                         52 0.19%
│   │   ├── update_cache                                                                           72 0.26%
│   │   ├── z_find_first_thread_to_unpend                                                          32 0.12%
│   │   ├── z_impl_k_current_get                                                                   12 0.04%
│   │   ├── z_impl_k_sleep                                                                         64 0.23%
│   │   ├── z_impl_k_thread_join                                                                  136 0.49%
│   │   ├── z_impl_k_thread_priority_get                                                            6 0.02%
│   │   ├── z_impl_k_thread_priority_set                                                            4 0.01%
│   │   ├── z_impl_k_thread_resume                                                                 48 0.17%
│   │   ├── z_impl_k_thread_suspend                                                               104 0.38%
│   │   ├── z_impl_k_yield                                                                        156 0.57%
│   │   ├── z_pend_curr                                                                            40 0.15%
│   │   ├── z_priq_dumb_best                                                                       20 0.07%
│   │   ├── z_priq_dumb_remove                                                                     44 0.16%
│   │   ├── z_ready_thread                                                                         32 0.12%
│   │   ├── z_reschedule                                                                           36 0.13%
│   │   ├── z_reschedule_irqlock                                                                   24 0.09%
│   │   ├── z_reset_time_slice                                                                     44 0.16%
│   │   ├── z_sched_init                                                                           24 0.09%
│   │   ├── z_sched_start                                                                          60 0.22%
│   │   ├── z_set_prio                                                                            136 0.49%
│   │   ├── z_thread_priority_set                                                                  32 0.12%
│   │   ├── z_thread_single_abort                                                                 188 0.68%
│   │   ├── z_thread_timeout                                                                       64 0.23%
│   │   ├── z_tick_sleep.part.0                                                                    92 0.33%
│   │   ├── z_time_slice                                                                          132 0.48%
│   │   ├── z_unpend_all                                                                           32 0.12%
│   │   ├── z_unpend_first_thread                                                                  74 0.27%
│   │   ├── z_unpend_thread                                                                        44 0.16%
│   │   └── z_unpend_thread_no_timeout                                                             32 0.12%
│   ├── sem.c                                                                                     176 0.64%
│   │   ├── z_impl_k_sem_give                                                                      68 0.25%
│   │   ├── z_impl_k_sem_init                                                                      24 0.09%
│   │   └── z_impl_k_sem_take                                                                      84 0.30%
│   ├── thread.c                                                                                  464 1.68%
│   │   ├── k_is_in_isr                                                                            12 0.04%
│   │   ├── k_thread_name_get                                                                       4 0.01%
│   │   ├── z_impl_k_busy_wait                                                                     44 0.16%
│   │   ├── z_impl_k_thread_create                                                                 88 0.32%
│   │   ├── z_impl_k_thread_name_set                                                               32 0.12%
│   │   ├── z_impl_k_thread_start                                                                   4 0.01%
│   │   ├── z_init_static_threads                                                                 152 0.55%
│   │   └── z_setup_new_thread                                                                    128 0.46%
│   ├── timeout.c                                                                                 918 3.33%
│   │   ├── elapsed                                                                                20 0.07%
│   │   ├── next_timeout                                                                           80 0.29%
│   │   ├── remove_timeout                                                                         52 0.19%
│   │   ├── timeout_list                                                                            8 0.03%
│   │   ├── z_abort_timeout                                                                        44 0.16%
│   │   ├── z_add_timeout                                                                         272 0.99%
│   │   ├── z_clock_announce                                                                      212 0.77%
│   │   ├── z_get_next_timeout_expiry                                                              32 0.12%
│   │   ├── z_impl_k_uptime_ticks                                                                   4 0.01%
│   │   ├── z_set_timeout_expiry                                                                   52 0.19%
│   │   ├── z_tick_get                                                                             52 0.19%
│   │   ├── z_tick_get_32                                                                           8 0.03%
│   │   └── z_timeout_end_calc                                                                     82 0.30%
│   ├── timer.c                                                                                   352 1.28%
│   │   ├── k_timer_init                                                                           24 0.09%
│   │   ├── z_impl_k_timer_start                                                                  184 0.67%
│   │   ├── z_impl_k_timer_stop                                                                    68 0.25%
│   │   └── z_timer_expiration_handler                                                             76 0.28%
│   └── work_q.c                                                                                  364 1.32%
│       ├── k_delayed_work_init                                                                    16 0.06%
│       ├── k_delayed_work_submit_to_queue                                                        128 0.46%
│       ├── k_work_q_start                                                                         76 0.28%
│       ├── work_cancel                                                                           134 0.49%
│       └── work_timeout                                                                           10 0.04%
├── levels.9827                                                                                    20 0.07%
├── lib                                                                                          2478 8.99%
│   ├── libc                                                                                      324 1.18%
│   │   └── minimal                                                                               324 1.18%
│   │       ├── include                                                                           302 1.10%
│   │       │   └── string.h                                                                      302 1.10%
│   │       │       ├── memcmp                                                                     32 0.12%
│   │       │       ├── memcpy                                                                     86 0.31%
│   │       │       ├── memset                                                                     70 0.25%
│   │       │       ├── strcmp                                                                     24 0.09%
│   │       │       ├── strcpy                                                                     20 0.07%
│   │       │       ├── strlen                                                                     14 0.05%
│   │       │       ├── strncpy                                                                    38 0.14%
│   │       │       └── strnlen                                                                    18 0.07%
│   │       └── source                                                                             22 0.08%
│   │           └── stdout                                                                         22 0.08%
│   │               └── stdout_console.c                                                           22 0.08%
│   │                   ├── __stdout_hook_install                                                  12 0.04%
│   │                   ├── _stdout_hook                                                            4 0.01%
│   │                   └── _stdout_hook_default                                                    6 0.02%
│   └── os                                                                                       2154 7.81%
│       ├── heap.c                                                                                984 3.57%
│       │   ├── alloc_chunk                                                                       130 0.47%
│       │   ├── free_list_add                                                                     138 0.50%
│       │   ├── free_list_remove                                                                   46 0.17%
│       │   ├── free_list_remove_bidx                                                              94 0.34%
│       │   ├── merge_chunks                                                                       60 0.22%
│       │   ├── split_chunks                                                                       78 0.28%
│       │   ├── sys_heap_alloc                                                                    104 0.38%
│       │   ├── sys_heap_free                                                                     170 0.62%
│       │   └── sys_heap_init                                                                     164 0.59%
│       ├── heap.h                                                                                138 0.50%
│       │   ├── bucket_idx                                                                         26 0.09%
│       │   ├── chunk_field                                                                        22 0.08%
│       │   ├── chunk_set                                                                          22 0.08%
│       │   ├── chunk_size                                                                         12 0.04%
│       │   ├── set_chunk_size                                                                      8 0.03%
│       │   └── set_chunk_used                                                                     48 0.17%
│       ├── printk.c                                                                              954 3.46%
│       │   ├── __printk_hook_install                                                              12 0.04%
│       │   ├── _char_out                                                                           4 0.01%
│       │   ├── arch_printk_char_out                                                                4 0.01%
│       │   ├── char_out                                                                           16 0.06%
│       │   ├── print_digits                                                                      156 0.57%
│       │   ├── printk                                                                             26 0.09%
│       │   ├── snprintk                                                                           26 0.09%
│       │   ├── str_out                                                                            38 0.14%
│       │   ├── vprintk                                                                            28 0.10%
│       │   ├── vsnprintk                                                                          40 0.15%
│       │   └── z_vprintk                                                                         604 2.19%
│       ├── thread_entry.c                                                                         20 0.07%
│       │   └── z_thread_entry                                                                     20 0.07%
│       └── work_q.c                                                                               58 0.21%
│           └── z_work_q_main                                                                      58 0.21%
├── modules                                                                                      3504 12.71%
│   └── hal                                                                                      3504 12.71%
│       └── nxp                                                                                  3504 12.71%
│           └── mcux                                                                             3504 12.71%
│               ├── boards                                                                        512 1.86%
│               │   └── evkmimxrt685                                                              512 1.86%
│               │       └── flash_config.c                                                        512 1.86%
│               │           └── flexspi_config                                                    512 1.86%
│               ├── devices                                                                      1890 6.86%
│               │   └── MIMXRT685S                                                               1890 6.86%
│               │       ├── fsl_clock.c                                                          1576 5.72%
│               │       │   ├── CLOCK_AttachClk                                                    60 0.22%
│               │       │   ├── CLOCK_EnableFfroClk                                               192 0.70%
│               │       │   ├── CLOCK_EnableSfroClk                                                76 0.28%
│               │       │   ├── CLOCK_EnableSysOscClk                                              40 0.15%
│               │       │   ├── CLOCK_GetAudioPfdFreq                                              92 0.33%
│               │       │   ├── CLOCK_GetAudioPllClkFreq                                           28 0.10%
│               │       │   ├── CLOCK_GetAudioPllFreq                                              92 0.33%
│               │       │   ├── CLOCK_GetFFroFreq                                                  40 0.15%
│               │       │   ├── CLOCK_GetFRGClock                                                 176 0.64%
│               │       │   ├── CLOCK_GetFlexCommClkFreq                                           96 0.35%
│               │       │   ├── CLOCK_GetMainClkFreq                                              104 0.38%
│               │       │   ├── CLOCK_GetMainPllClkFreq                                            28 0.10%
│               │       │   ├── CLOCK_GetSysPfdFreq                                                92 0.33%
│               │       │   ├── CLOCK_GetSysPllFreq                                                92 0.33%
│               │       │   ├── CLOCK_InitSysPfd                                                   68 0.25%
│               │       │   ├── CLOCK_InitSysPll                                                  248 0.90%
│               │       │   └── CLOCK_SetClkDiv                                                    52 0.19%
│               │       ├── fsl_clock.h                                                            68 0.25%
│               │       │   ├── CLOCK_GetOsc32KFreq                                                24 0.09%
│               │       │   └── CLOCK_GetXtalInClkFreq                                             44 0.16%
│               │       └── fsl_reset.c                                                           246 0.89%
│               │           ├── RESET_ClearPeripheralReset                                        120 0.44%
│               │           ├── RESET_PeripheralReset                                              18 0.07%
│               │           └── RESET_SetPeripheralReset                                          108 0.39%
│               └── drivers                                                                      1102 4.00%
│                   └── imxrt6xx                                                                 1102 4.00%
│                       ├── fsl_common.c                                                           32 0.12%
│                       │   └── SDK_DelayAtLeastUs                                                 32 0.12%
│                       ├── fsl_flexcomm.c                                                        292 1.06%
│                       │   ├── FLEXCOMM_GetInstance                                               28 0.10%
│                       │   ├── FLEXCOMM_Init                                                     204 0.74%
│                       │   ├── s_flexcommBaseAddrs                                                40 0.15%
│                       │   └── s_flexcommClocks                                                   20 0.07%
│                       ├── fsl_gpio.c                                                            140 0.51%
│                       │   ├── GPIO_PortInit                                                     124 0.45%
│                       │   └── s_gpioClockName                                                    16 0.06%
│                       ├── fsl_inputmux.c                                                         46 0.17%
│                       │   ├── INPUTMUX_AttachSignal                                              14 0.05%
│                       │   ├── INPUTMUX_Deinit                                                    16 0.06%
│                       │   └── INPUTMUX_Init                                                      16 0.06%
│                       ├── fsl_pint.c                                                            158 0.57%
│                       │   ├── PINT_Init                                                          72 0.26%
│                       │   ├── PINT_PinInterruptClrStatus                                         22 0.08%
│                       │   └── PINT_PinInterruptConfig                                            64 0.23%
│                       └── fsl_usart.c                                                           434 1.57%
│                           ├── USART_GetDefaultConfig                                             34 0.12%
│                           ├── USART_Init                                                        252 0.91%
│                           └── USART_SetBaudRate                                                 148 0.54%
├── mpu_config                                                                                      8 0.03%
├── pinmux_mcux_lpc_input                                                                           6 0.02%
├── soc                                                                                           436 1.58%
│   └── arm                                                                                       436 1.58%
│       ├── common                                                                                 32 0.12%
│       │   └── cortex_m                                                                           32 0.12%
│       │       └── arm_mpu_regions.c                                                              32 0.12%
│       │           └── mpu_regions                                                                32 0.12%
│       └── nxp_imx                                                                               404 1.47%
│           └── rt6xx                                                                             404 1.47%
│               └── soc.c                                                                         404 1.47%
│                   ├── __init_sys_init_nxp_rt600_init0                                             8 0.03%
│                   ├── g_sysPllConfig                                                             16 0.06%
│                   ├── image_vector_table                                                         64 0.23%
│                   └── nxp_rt600_init                                                            316 1.15%
└── tests                                                                                        1573 5.71%
    └── benchmarks                                                                               1573 5.71%
        └── footprints                                                                           1573 5.71%
            ├── build                                                                             242 0.88%
            │   └── zephyr                                                                        242 0.88%
            │       ├── isr_tables.c                                                              240 0.87%
            │       │   └── _irq_vector_table                                                     240 0.87%
            │       └── misc                                                                        2 0.01%
            │           └── generated                                                               2 0.01%
            │               └── configs.c                                                           2 0.01%
            │                   └── _ConfigAbsSyms                                                  2 0.01%
            └── src                                                                              1331 4.83%
                ├── heap.c                                                                         32 0.12%
                │   └── run_heap_malloc_free                                                       32 0.12%
                ├── libc.c                                                                         93 0.34%
                │   ├── const_string                                                                9 0.03%
                │   └── run_libc                                                                   84 0.30%
                ├── main.c                                                                         60 0.22%
                │   └── main                                                                       60 0.22%
                ├── mutex.c                                                                        34 0.12%
                │   └── run_mutex                                                                  34 0.12%
                ├── semaphore.c                                                                   144 0.52%
                │   ├── run_semaphore                                                              96 0.35%
                │   ├── semaphore0                                                                 16 0.06%
                │   └── thread_fn                                                                  32 0.12%
                ├── system_thread.c                                                               364 1.32%
                │   ├── run_thread_system                                                         272 0.99%
                │   ├── thread_suspend                                                             12 0.04%
                │   ├── thread_swap                                                                12 0.04%
                │   ├── thread_yield0                                                              32 0.12%
                │   ├── thread_yield1                                                              20 0.07%
                │   └── yield_sem                                                                  16 0.06%
                ├── timer.c                                                                       292 1.06%
                │   ├── run_timer                                                                  96 0.35%
                │   ├── thread_fn                                                                 164 0.59%
                │   ├── timer_expire                                                               16 0.06%
                │   └── timer_stop                                                                 16 0.06%
                └── workq.c                                                                       312 1.13%
                    ├── delayed_workq_thread                                                       60 0.22%
                    ├── run_workq                                                                 160 0.58%
                    ├── simple_workq_thread                                                        80 0.29%
                    └── workq_func                                                                 12 0.04%
==============================================================================================================
                                                                                                27564

```