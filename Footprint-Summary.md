# Footprint summary

|  release | platfrom  | RAM (byte)| ROM (byte) |
|  ----    | ----  | ----  | ----  |
| v2.4.0  | frdm_k64f |8178 | 21888|
| v2.4.0  | mimxrt685_evk_cm33|8111 | 27564|
|v2.4.0 |mimxrt1064_evk |8746 |29448 |


# Benchmark

> benchmark application: tests/benchmark/footprint

> run command: 

ROM:
>> west build -b <board_name> -t rom_report

RAM
>>  west build -b <board_name> -t ram_report

# v2.4.0

## frdm_k64f

RAM : [RAM Report](https://github.com/hakehuang/zephyr_app_scm/wiki/footprint-report-ram-FRDM_K64F)

> total RAM: 8178

ROM : [ROM Report](https://github.com/hakehuang/zephyr_app_scm/wiki/Footprint-ROM-Report-FRDM_K64F)

> total ROM: 21888


## mimxrt685_evk_cm33

RAM: [RAM Report](https://github.com/hakehuang/zephyr_app_scm/wiki/Footprint-RAM-mimxrt685_evk_cm33)

> total RAM: 8111

ROM: [ROM Report](https://github.com/hakehuang/zephyr_app_scm/wiki/Footprint-report-for-ROM-mimxrt685_evk_cm33)

> total ROM: 27564

## mimxrt1064_evk

RAM: [RAM Report](https://github.com/hakehuang/zephyr_app_scm/wiki/Footprint-RAM-mimxrt1064_evk)

> total RAM: 8746

ROM: [ROm Report](https://github.com/hakehuang/zephyr_app_scm/wiki/Footprint-ROM-mimxrt1064_evk)

> total ROM: 29448