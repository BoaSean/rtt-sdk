
### PR 1

    stm32/libraries/HAL_Drivers/drv_spi.c
    
    line:314   update

        if (message_length > 65535)
        {
            send_length = 65535;
            message_length = message_length - 65535;
        }

        ->
        
        if (message_length > 65532)
        {
            send_length = 65532;
            message_length = message_length - 65532;
        }

### PR 2

    stm32/libraries/STM32H7xx_HAL/SConscript

    line:107   add

        if GetDepend(['BSP_USING_DCMI']):
        src += ['STM32H7xx_HAL_Driver/Src/stm32h7xx_hal_dcmi.c']
