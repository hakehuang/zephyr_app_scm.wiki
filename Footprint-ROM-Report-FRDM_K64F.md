# V2.4.0

FRDM_K64F


```
Path                                                                                             Size    %
==============================================================================================================
root                                                                                             1474 6.73%
├── CSWTCH.18                                                                                      20 0.09%
├── __aeabi_ldiv0                                                                                   2 0.01%
├── __udivmoddi4                                                                                  706 3.23%
├── _sw_isr_table                                                                                 688 3.14%
├── arch                                                                                         1990 9.09%
│   └── arm                                                                                      1990 9.09%
│       └── core                                                                                 1990 9.09%
│           └── aarch32                                                                          1990 9.09%
│               ├── cortex_m                                                                     1560 7.13%
│               │   ├── fault.c                                                                  1064 4.86%
│               │   │   ├── bus_fault.isra.0                                                      376 1.72%
│               │   │   ├── mem_manage_fault.isra.0                                               168 0.77%
│               │   │   ├── usage_fault.isra.0                                                    152 0.69%
│               │   │   ├── z_arm_fault                                                           352 1.61%
│               │   │   └── z_arm_fault_init                                                       16 0.07%
│               │   ├── irq_init.c                                                                 24 0.11%
│               │   │   └── z_arm_interrupt_init                                                   24 0.11%
│               │   ├── mpu                                                                       384 1.75%
│               │   │   ├── arm_core_mpu.c                                                         64 0.29%
│               │   │   │   ├── log_const_mpu                                                       8 0.04%
│               │   │   │   └── z_arm_configure_static_mpu_regions                                 56 0.26%
│               │   │   └── nxp_mpu.c                                                             320 1.46%
│               │   │       ├── __init_sys_init_nxp_mpu_init0                                       8 0.04%
│               │   │       ├── arm_core_mpu_configure_static_mpu_regions                          20 0.09%
│               │   │       ├── arm_core_mpu_disable                                               28 0.13%
│               │   │       ├── arm_core_mpu_enable                                                24 0.11%
│               │   │       ├── mpu_configure_regions                                             112 0.51%
│               │   │       ├── nxp_mpu_init                                                       76 0.35%
│               │   │       └── region_init                                                        52 0.24%
│               │   └── thread_abort.c                                                             88 0.40%
│               │       └── z_impl_k_thread_abort                                                  88 0.40%
│               ├── fatal.c                                                                       100 0.46%
│               │   ├── z_arm_fatal_error                                                          92 0.42%
│               │   └── z_do_kernel_oops                                                            8 0.04%
│               ├── irq_manage.c                                                                   88 0.40%
│               │   ├── arch_irq_enable                                                            32 0.15%
│               │   ├── z_arm_irq_priority_set                                                     48 0.22%
│               │   └── z_irq_spurious                                                              8 0.04%
│               ├── nmi.c                                                                          14 0.06%
│               │   └── z_arm_nmi                                                                  14 0.06%
│               ├── prep_c.c                                                                       68 0.31%
│               │   └── z_arm_prep_c                                                               68 0.31%
│               ├── swap.c                                                                         56 0.26%
│               │   └── arch_swap                                                                  56 0.26%
│               └── thread.c                                                                      104 0.48%
│                   ├── arch_new_thread                                                            56 0.26%
│                   └── arch_switch_to_main_thread                                                 48 0.22%
├── boards                                                                                        184 0.84%
│   └── arm                                                                                       184 0.84%
│       └── frdm_k64f                                                                             184 0.84%
│           └── pinmux.c                                                                          184 0.84%
│               ├── __init_sys_init_frdm_k64f_pinmux_init0                                          8 0.04%
│               └── frdm_k64f_pinmux_init                                                         176 0.80%
├── drivers                                                                                      2220 10.14%
│   ├── clock_control                                                                             236 1.08%
│   │   ├── clock_control_mcux_mcg.c                                                              100 0.46%
│   │   │   ├── __device_mcux_mcg                                                                  16 0.07%
│   │   │   ├── __init___device_mcux_mcg                                                            8 0.04%
│   │   │   ├── log_const_clock_control_mcg                                                         8 0.04%
│   │   │   ├── mcux_mcg_driver_api                                                                20 0.09%
│   │   │   ├── mcux_mcg_get_rate                                                                  40 0.18%
│   │   │   ├── mcux_mcg_init                                                                       4 0.02%
│   │   │   └── mcux_mcg_on                                                                         4 0.02%
│   │   └── clock_control_mcux_sim.c                                                              136 0.62%
│   │       ├── __device_mcux_sim                                                                  16 0.07%
│   │       ├── __init___device_mcux_sim                                                            8 0.04%
│   │       ├── log_const_clock_control                                                             8 0.04%
│   │       ├── mcux_sim_driver_api                                                                20 0.09%
│   │       ├── mcux_sim_get_subsys_rate                                                           22 0.10%
│   │       ├── mcux_sim_init                                                                       4 0.02%
│   │       ├── mcux_sim_off                                                                       30 0.14%
│   │       └── mcux_sim_on                                                                        28 0.13%
│   ├── console                                                                                    92 0.42%
│   │   └── uart_console.c                                                                         92 0.42%
│   │       ├── __init_sys_init_uart_console_init0                                                  8 0.04%
│   │       ├── console_out                                                                        40 0.18%
│   │       └── uart_console_init                                                                  44 0.20%
│   ├── gpio                                                                                      794 3.63%
│   │   └── gpio_mcux.c                                                                           794 3.63%
│   │       ├── __device_gpio_mcux_port0                                                           16 0.07%
│   │       ├── __device_gpio_mcux_port1                                                           16 0.07%
│   │       ├── __device_gpio_mcux_port2                                                           16 0.07%
│   │       ├── __device_gpio_mcux_port3                                                           16 0.07%
│   │       ├── __device_gpio_mcux_port4                                                           16 0.07%
│   │       ├── __init___device_gpio_mcux_port0                                                     8 0.04%
│   │       ├── __init___device_gpio_mcux_port1                                                     8 0.04%
│   │       ├── __init___device_gpio_mcux_port2                                                     8 0.04%
│   │       ├── __init___device_gpio_mcux_port3                                                     8 0.04%
│   │       ├── __init___device_gpio_mcux_port4                                                     8 0.04%
│   │       ├── gpio_mcux_configure                                                               124 0.57%
│   │       ├── gpio_mcux_driver_api                                                               36 0.16%
│   │       ├── gpio_mcux_manage_callback                                                          86 0.39%
│   │       ├── gpio_mcux_pin_interrupt_configure                                                 118 0.54%
│   │       ├── gpio_mcux_port0_config                                                             16 0.07%
│   │       ├── gpio_mcux_port0_init                                                               22 0.10%
│   │       ├── gpio_mcux_port1_config                                                             16 0.07%
│   │       ├── gpio_mcux_port1_init                                                               22 0.10%
│   │       ├── gpio_mcux_port2_config                                                             16 0.07%
│   │       ├── gpio_mcux_port2_init                                                               22 0.10%
│   │       ├── gpio_mcux_port3_config                                                             16 0.07%
│   │       ├── gpio_mcux_port3_init                                                               22 0.10%
│   │       ├── gpio_mcux_port4_config                                                             16 0.07%
│   │       ├── gpio_mcux_port4_init                                                               22 0.10%
│   │       ├── gpio_mcux_port_clear_bits_raw                                                      10 0.05%
│   │       ├── gpio_mcux_port_get_raw                                                             12 0.05%
│   │       ├── gpio_mcux_port_isr                                                                 60 0.27%
│   │       ├── gpio_mcux_port_set_bits_raw                                                        10 0.05%
│   │       ├── gpio_mcux_port_set_masked_raw                                                      18 0.08%
│   │       └── gpio_mcux_port_toggle_bits                                                         10 0.05%
│   ├── pinmux                                                                                    206 0.94%
│   │   └── pinmux_mcux.c                                                                         206 0.94%
│   │       ├── __device_pinmux_porta                                                              16 0.07%
│   │       ├── __device_pinmux_portb                                                              16 0.07%
│   │       ├── __device_pinmux_portc                                                              16 0.07%
│   │       ├── __device_pinmux_porte                                                              16 0.07%
│   │       ├── __init___device_pinmux_porta                                                        8 0.04%
│   │       ├── __init___device_pinmux_portb                                                        8 0.04%
│   │       ├── __init___device_pinmux_portc                                                        8 0.04%
│   │       ├── __init___device_pinmux_porte                                                        8 0.04%
│   │       ├── pinmux_mcux_driver_api                                                             16 0.07%
│   │       ├── pinmux_mcux_get                                                                    14 0.06%
│   │       ├── pinmux_mcux_init                                                                   30 0.14%
│   │       ├── pinmux_mcux_porta_config                                                            8 0.04%
│   │       ├── pinmux_mcux_portb_config                                                            8 0.04%
│   │       ├── pinmux_mcux_portc_config                                                            8 0.04%
│   │       ├── pinmux_mcux_porte_config                                                            8 0.04%
│   │       ├── pinmux_mcux_pullup                                                                  6 0.03%
│   │       └── pinmux_mcux_set                                                                    12 0.05%
│   ├── serial                                                                                    380 1.74%
│   │   └── uart_mcux.c                                                                           380 1.74%
│   │       ├── __device_uart_0                                                                    16 0.07%
│   │       ├── __device_uart_1                                                                    16 0.07%
│   │       ├── __init___device_uart_0                                                              8 0.04%
│   │       ├── __init___device_uart_1                                                              8 0.04%
│   │       ├── uart_mcux_0_config                                                                 12 0.05%
│   │       ├── uart_mcux_0_data                                                                    8 0.04%
│   │       ├── uart_mcux_1_config                                                                 12 0.05%
│   │       ├── uart_mcux_1_data                                                                    8 0.04%
│   │       ├── uart_mcux_config_get                                                               16 0.07%
│   │       ├── uart_mcux_configure                                                               154 0.70%
│   │       ├── uart_mcux_driver_api                                                               20 0.09%
│   │       ├── uart_mcux_err_check                                                                42 0.19%
│   │       ├── uart_mcux_init                                                                      6 0.03%
│   │       ├── uart_mcux_poll_in                                                                  32 0.15%
│   │       └── uart_mcux_poll_out                                                                 22 0.10%
│   └── timer                                                                                     512 2.34%
│       ├── cortex_m_systick.c                                                                    488 2.23%
│       │   ├── elapsed                                                                            60 0.27%
│       │   ├── z_clock_driver_init                                                                56 0.26%
│       │   ├── z_clock_elapsed                                                                    60 0.27%
│       │   ├── z_clock_isr                                                                        68 0.31%
│       │   ├── z_clock_set_timeout                                                               200 0.91%
│       │   └── z_timer_cycle_get_32                                                               44 0.20%
│       └── sys_clock_init.c                                                                       24 0.11%
│           ├── __device_sys_init_z_clock_driver_init0                                             16 0.07%
│           └── __init___device_sys_init_z_clock_driver_init0                                       8 0.04%
├── fllFactorTable.6300                                                                            16 0.07%
├── include                                                                                        54 0.25%
│   ├── drivers                                                                                     6 0.03%
│   │   └── pinmux.h                                                                                6 0.03%
│   │       └── pinmux_pin_set                                                                      6 0.03%
│   └── kernel.h                                                                                   48 0.22%
│       └── k_work_submit_to_queue                                                                 48 0.22%
├── kernel                                                                                       6782 30.99%
│   ├── device.c                                                                                  204 0.93%
│   │   ├── z_device_ready                                                                         44 0.20%
│   │   ├── z_impl_device_get_binding                                                              80 0.37%
│   │   └── z_sys_init_run_level                                                                   80 0.37%
│   ├── errno.c                                                                                     4 0.02%
│   │   └── _k_neg_eagain                                                                           4 0.02%
│   ├── fatal.c                                                                                   202 0.92%
│   │   ├── arch_system_halt                                                                       18 0.08%
│   │   ├── k_sys_fatal_error_handler                                                              24 0.11%
│   │   └── z_fatal_error                                                                         160 0.73%
│   ├── idle.c                                                                                     40 0.18%
│   │   └── idle                                                                                   40 0.18%
│   ├── include                                                                                    22 0.10%
│   │   ├── kernel_offsets.h                                                                        2 0.01%
│   │   │   └── _OffsetAbsSyms                                                                      2 0.01%
│   │   └── ksched.h                                                                               20 0.09%
│   │       └── z_reschedule_unlocked                                                              20 0.09%
│   ├── init.c                                                                                    428 1.96%
│   │   ├── bg_thread_main                                                                         72 0.33%
│   │   ├── log_const_os                                                                            8 0.04%
│   │   ├── z_bss_zero                                                                             20 0.09%
│   │   ├── z_cstart                                                                              276 1.26%
│   │   └── z_data_copy                                                                            52 0.24%
│   ├── kheap.c                                                                                   310 1.42%
│   │   ├── __init_sys_init_statics_init2                                                           8 0.04%
│   │   ├── k_heap_alloc                                                                          134 0.61%
│   │   ├── k_heap_free                                                                            58 0.26%
│   │   ├── k_heap_init                                                                            16 0.07%
│   │   ├── k_mem_pool_alloc                                                                       50 0.23%
│   │   ├── k_mem_pool_free_id                                                                      8 0.04%
│   │   └── statics_init                                                                           36 0.16%
│   ├── mempool.c                                                                                 142 0.65%
│   │   ├── _heap_mem_pool                                                                          4 0.02%
│   │   ├── k_free                                                                                 10 0.05%
│   │   ├── k_malloc                                                                               12 0.05%
│   │   ├── k_mem_pool_malloc                                                                      48 0.22%
│   │   ├── poolheap__heap_mem_pool                                                                20 0.09%
│   │   └── z_thread_malloc                                                                        48 0.22%
│   ├── mutex.c                                                                                   398 1.82%
│   │   ├── z_impl_k_mutex_init                                                                    14 0.06%
│   │   ├── z_impl_k_mutex_lock                                                                   240 1.10%
│   │   └── z_impl_k_mutex_unlock                                                                 144 0.66%
│   ├── queue.c                                                                                   340 1.55%
│   │   ├── k_queue_append                                                                         10 0.05%
│   │   ├── queue_insert                                                                          186 0.85%
│   │   ├── z_impl_k_queue_get                                                                    104 0.48%
│   │   ├── z_impl_k_queue_init                                                                    16 0.07%
│   │   └── z_queue_node_peek                                                                      24 0.11%
│   ├── sched.c                                                                                  2402 10.97%
│   │   ├── add_to_waitq_locked                                                                    86 0.39%
│   │   ├── k_sched_lock                                                                           40 0.18%
│   │   ├── k_sched_time_slice_set                                                                 64 0.29%
│   │   ├── k_sched_unlock                                                                         56 0.26%
│   │   ├── move_thread_to_end_of_prio_q                                                          116 0.53%
│   │   ├── pend                                                                                   76 0.35%
│   │   ├── ready_thread                                                                          104 0.48%
│   │   ├── unpend_thread_no_timeout                                                               24 0.11%
│   │   ├── unready_thread                                                                         52 0.24%
│   │   ├── update_cache                                                                           72 0.33%
│   │   ├── z_find_first_thread_to_unpend                                                          32 0.15%
│   │   ├── z_impl_k_current_get                                                                   12 0.05%
│   │   ├── z_impl_k_sleep                                                                         64 0.29%
│   │   ├── z_impl_k_thread_join                                                                  136 0.62%
│   │   ├── z_impl_k_thread_priority_get                                                            6 0.03%
│   │   ├── z_impl_k_thread_priority_set                                                            4 0.02%
│   │   ├── z_impl_k_thread_resume                                                                 48 0.22%
│   │   ├── z_impl_k_thread_suspend                                                               104 0.48%
│   │   ├── z_impl_k_yield                                                                        156 0.71%
│   │   ├── z_pend_curr                                                                            40 0.18%
│   │   ├── z_priq_dumb_best                                                                       20 0.09%
│   │   ├── z_priq_dumb_remove                                                                     44 0.20%
│   │   ├── z_ready_thread                                                                         32 0.15%
│   │   ├── z_reschedule                                                                           36 0.16%
│   │   ├── z_reschedule_irqlock                                                                   24 0.11%
│   │   ├── z_reset_time_slice                                                                     44 0.20%
│   │   ├── z_sched_init                                                                           24 0.11%
│   │   ├── z_sched_start                                                                          60 0.27%
│   │   ├── z_set_prio                                                                            136 0.62%
│   │   ├── z_thread_priority_set                                                                  32 0.15%
│   │   ├── z_thread_single_abort                                                                 188 0.86%
│   │   ├── z_thread_timeout                                                                       64 0.29%
│   │   ├── z_tick_sleep.part.0                                                                    92 0.42%
│   │   ├── z_time_slice                                                                          132 0.60%
│   │   ├── z_unpend_all                                                                           32 0.15%
│   │   ├── z_unpend_first_thread                                                                  74 0.34%
│   │   ├── z_unpend_thread                                                                        44 0.20%
│   │   └── z_unpend_thread_no_timeout                                                             32 0.15%
│   ├── sem.c                                                                                     176 0.80%
│   │   ├── z_impl_k_sem_give                                                                      68 0.31%
│   │   ├── z_impl_k_sem_init                                                                      24 0.11%
│   │   └── z_impl_k_sem_take                                                                      84 0.38%
│   ├── thread.c                                                                                  464 2.12%
│   │   ├── k_is_in_isr                                                                            12 0.05%
│   │   ├── k_thread_name_get                                                                       4 0.02%
│   │   ├── z_impl_k_busy_wait                                                                     44 0.20%
│   │   ├── z_impl_k_thread_create                                                                 88 0.40%
│   │   ├── z_impl_k_thread_name_set                                                               32 0.15%
│   │   ├── z_impl_k_thread_start                                                                   4 0.02%
│   │   ├── z_init_static_threads                                                                 152 0.69%
│   │   └── z_setup_new_thread                                                                    128 0.58%
│   ├── timeout.c                                                                                 922 4.21%
│   │   ├── elapsed                                                                                20 0.09%
│   │   ├── next_timeout                                                                           80 0.37%
│   │   ├── remove_timeout                                                                         52 0.24%
│   │   ├── timeout_list                                                                            8 0.04%
│   │   ├── z_abort_timeout                                                                        44 0.20%
│   │   ├── z_add_timeout                                                                         272 1.24%
│   │   ├── z_clock_announce                                                                      216 0.99%
│   │   ├── z_get_next_timeout_expiry                                                              32 0.15%
│   │   ├── z_impl_k_uptime_ticks                                                                   4 0.02%
│   │   ├── z_set_timeout_expiry                                                                   52 0.24%
│   │   ├── z_tick_get                                                                             52 0.24%
│   │   ├── z_tick_get_32                                                                           8 0.04%
│   │   └── z_timeout_end_calc                                                                     82 0.37%
│   ├── timer.c                                                                                   352 1.61%
│   │   ├── k_timer_init                                                                           24 0.11%
│   │   ├── z_impl_k_timer_start                                                                  184 0.84%
│   │   ├── z_impl_k_timer_stop                                                                    68 0.31%
│   │   └── z_timer_expiration_handler                                                             76 0.35%
│   └── work_q.c                                                                                  376 1.72%
│       ├── k_delayed_work_init                                                                    16 0.07%
│       ├── k_delayed_work_submit_to_queue                                                        128 0.58%
│       ├── k_work_q_start                                                                         76 0.35%
│       ├── work_cancel                                                                           146 0.67%
│       └── work_timeout                                                                           10 0.05%
├── levels.8846                                                                                    20 0.09%
├── lib                                                                                          2482 11.34%
│   ├── libc                                                                                      324 1.48%
│   │   └── minimal                                                                               324 1.48%
│   │       ├── include                                                                           302 1.38%
│   │       │   └── string.h                                                                      302 1.38%
│   │       │       ├── memcmp                                                                     32 0.15%
│   │       │       ├── memcpy                                                                     86 0.39%
│   │       │       ├── memset                                                                     70 0.32%
│   │       │       ├── strcmp                                                                     24 0.11%
│   │       │       ├── strcpy                                                                     20 0.09%
│   │       │       ├── strlen                                                                     14 0.06%
│   │       │       ├── strncpy                                                                    38 0.17%
│   │       │       └── strnlen                                                                    18 0.08%
│   │       └── source                                                                             22 0.10%
│   │           └── stdout                                                                         22 0.10%
│   │               └── stdout_console.c                                                           22 0.10%
│   │                   ├── __stdout_hook_install                                                  12 0.05%
│   │                   ├── _stdout_hook                                                            4 0.02%
│   │                   └── _stdout_hook_default                                                    6 0.03%
│   └── os                                                                                       2158 9.86%
│       ├── heap.c                                                                                984 4.50%
│       │   ├── alloc_chunk                                                                       130 0.59%
│       │   ├── free_list_add                                                                     138 0.63%
│       │   ├── free_list_remove                                                                   46 0.21%
│       │   ├── free_list_remove_bidx                                                              94 0.43%
│       │   ├── merge_chunks                                                                       60 0.27%
│       │   ├── split_chunks                                                                       78 0.36%
│       │   ├── sys_heap_alloc                                                                    104 0.48%
│       │   ├── sys_heap_free                                                                     170 0.78%
│       │   └── sys_heap_init                                                                     164 0.75%
│       ├── heap.h                                                                                138 0.63%
│       │   ├── bucket_idx                                                                         26 0.12%
│       │   ├── chunk_field                                                                        22 0.10%
│       │   ├── chunk_set                                                                          22 0.10%
│       │   ├── chunk_size                                                                         12 0.05%
│       │   ├── set_chunk_size                                                                      8 0.04%
│       │   └── set_chunk_used                                                                     48 0.22%
│       ├── printk.c                                                                              950 4.34%
│       │   ├── __printk_hook_install                                                              12 0.05%
│       │   ├── _char_out                                                                           4 0.02%
│       │   ├── arch_printk_char_out                                                                4 0.02%
│       │   ├── char_out                                                                           16 0.07%
│       │   ├── print_digits                                                                      152 0.69%
│       │   ├── printk                                                                             26 0.12%
│       │   ├── snprintk                                                                           26 0.12%
│       │   ├── str_out                                                                            38 0.17%
│       │   ├── vprintk                                                                            28 0.13%
│       │   ├── vsnprintk                                                                          40 0.18%
│       │   └── z_vprintk                                                                         604 2.76%
│       ├── thread_entry.c                                                                         20 0.09%
│       │   └── z_thread_entry                                                                     20 0.09%
│       └── work_q.c                                                                               66 0.30%
│           └── z_work_q_main                                                                      66 0.30%
├── mcux_mcg_off                                                                                    4 0.02%
├── modules                                                                                      1710 7.81%
│   └── hal                                                                                      1710 7.81%
│       └── nxp                                                                                  1710 7.81%
│           └── mcux                                                                             1710 7.81%
│               ├── devices                                                                      1232 5.63%
│               │   └── MK64F12                                                                  1232 5.63%
│               │       └── fsl_clock.c                                                          1232 5.63%
│               │           ├── CLOCK_BootToPeeMode                                                48 0.22%
│               │           ├── CLOCK_EnablePll0                                                   52 0.24%
│               │           ├── CLOCK_GetEr32kClkFreq                                              60 0.27%
│               │           ├── CLOCK_GetFixedFreqClkFreq                                          48 0.22%
│               │           ├── CLOCK_GetFllExtRefClkFreq                                          68 0.31%
│               │           ├── CLOCK_GetFllFreq                                                   80 0.37%
│               │           ├── CLOCK_GetFreq                                                     184 0.84%
│               │           ├── CLOCK_GetInternalRefClkFreq                                        20 0.09%
│               │           ├── CLOCK_GetInternalRefClkSelectFreq                                  40 0.18%
│               │           ├── CLOCK_GetMcgExtClkFreq                                             52 0.24%
│               │           ├── CLOCK_GetOsc0ErClkFreq                                             24 0.11%
│               │           ├── CLOCK_GetOutClkFreq                                                40 0.18%
│               │           ├── CLOCK_GetPll0Freq                                                  44 0.20%
│               │           ├── CLOCK_GetPllFllSelClkFreq                                          48 0.22%
│               │           ├── CLOCK_InitOsc0                                                    100 0.46%
│               │           ├── CLOCK_SetExternalRefClkConfig                                      52 0.24%
│               │           ├── CLOCK_SetInternalRefClkConfig                                     124 0.57%
│               │           ├── CLOCK_SetPbeMode                                                   80 0.37%
│               │           ├── CLOCK_SetSimConfig                                                 60 0.27%
│               │           ├── s_fastIrcFreq                                                       4 0.02%
│               │           └── s_slowIrcFreq                                                       4 0.02%
│               └── drivers                                                                       478 2.18%
│                   └── kinetis                                                                   478 2.18%
│                       └── fsl_uart.c                                                            478 2.18%
│                           ├── UART_ClearStatusFlags                                              64 0.29%
│                           ├── UART_GetDefaultConfig                                              32 0.15%
│                           ├── UART_GetInstance                                                   76 0.35%
│                           ├── UART_GetStatusFlags                                                22 0.10%
│                           ├── UART_Init                                                         260 1.19%
│                           └── s_uartClock                                                        24 0.11%
├── mpu_config                                                                                     12 0.05%
├── pinmux_mcux_input                                                                               6 0.03%
├── soc                                                                                           239 1.09%
│   └── arm                                                                                       239 1.09%
│       └── nxp_kinetis                                                                           239 1.09%
│           ├── flash_configuration.c                                                              16 0.07%
│           │   └── __kinetis_flash_config                                                         16 0.07%
│           └── k6x                                                                               223 1.02%
│               ├── nxp_mpu_regions.c                                                              80 0.37%
│               │   └── mpu_regions                                                                80 0.37%
│               └── soc.c                                                                         143 0.65%
│                   ├── __init_sys_init_k6x_init0                                                   8 0.04%
│                   ├── k6x_init                                                                  116 0.53%
│                   ├── oscConfig                                                                   8 0.04%
│                   ├── pll0Config                                                                  3 0.01%
│                   └── simConfig                                                                   8 0.04%
└── tests                                                                                        1685 7.70%
    └── benchmarks                                                                               1685 7.70%
        └── footprints                                                                           1685 7.70%
            ├── build                                                                             346 1.58%
            │   └── zephyr                                                                        346 1.58%
            │       ├── isr_tables.c                                                              344 1.57%
            │       │   └── _irq_vector_table                                                     344 1.57%
            │       └── misc                                                                        2 0.01%
            │           └── generated                                                               2 0.01%
            │               └── configs.c                                                           2 0.01%
            │                   └── _ConfigAbsSyms                                                  2 0.01%
            └── src                                                                              1339 6.12%
                ├── heap.c                                                                         32 0.15%
                │   └── run_heap_malloc_free                                                       32 0.15%
                ├── libc.c                                                                         93 0.42%
                │   ├── const_string                                                                9 0.04%
                │   └── run_libc                                                                   84 0.38%
                ├── main.c                                                                         60 0.27%
                │   └── main                                                                       60 0.27%
                ├── mutex.c                                                                        34 0.16%
                │   └── run_mutex                                                                  34 0.16%
                ├── semaphore.c                                                                   144 0.66%
                │   ├── run_semaphore                                                              96 0.44%
                │   ├── semaphore0                                                                 16 0.07%
                │   └── thread_fn                                                                  32 0.15%
                ├── system_thread.c                                                               364 1.66%
                │   ├── run_thread_system                                                         272 1.24%
                │   ├── thread_suspend                                                             12 0.05%
                │   ├── thread_swap                                                                12 0.05%
                │   ├── thread_yield0                                                              32 0.15%
                │   ├── thread_yield1                                                              20 0.09%
                │   └── yield_sem                                                                  16 0.07%
                ├── timer.c                                                                       292 1.33%
                │   ├── run_timer                                                                  96 0.44%
                │   ├── thread_fn                                                                 164 0.75%
                │   ├── timer_expire                                                               16 0.07%
                │   └── timer_stop                                                                 16 0.07%
                └── workq.c                                                                       320 1.46%
                    ├── delayed_workq_thread                                                       60 0.27%
                    ├── run_workq                                                                 160 0.73%
                    ├── simple_workq_thread                                                        88 0.40%
                    └── workq_func                                                                 12 0.05%
==============================================================================================================
                                                                                                21888

```