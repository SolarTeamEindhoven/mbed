add_library(mbed-stm32g474qet INTERFACE)

target_sources(mbed-stm32g474qet
        INTERFACE
        PeripheralPins.c
)

target_include_directories(mbed-stm32g474qet
        INTERFACE
        .
)

# Inherit from the generic G474xe MCU target
target_link_libraries(mbed-stm32g474qet INTERFACE mbed-stm32g474xe)
