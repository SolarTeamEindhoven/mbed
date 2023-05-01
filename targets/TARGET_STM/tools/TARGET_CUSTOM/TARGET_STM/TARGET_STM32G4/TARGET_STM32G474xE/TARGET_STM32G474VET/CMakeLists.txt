# Copyright (c) 2023 ARM Limited. All rights reserved.
# SPDX-License-Identifier: Apache-2.0

add_library(mbed-stm32g474vet INTERFACE)

target_sources(mbed-stm32g474vet
    INTERFACE
        PeripheralPins.c
)

target_include_directories(mbed-stm32g474vet
    INTERFACE
        .
)

target_link_libraries(mbed-stm32g474vet INTERFACE mbed-stm32g474xe)
