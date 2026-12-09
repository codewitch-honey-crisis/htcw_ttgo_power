cmake_minimum_required(VERSION 3.16)

# ESP-IDF component
# Component layout differs between IDF releases:
#  - esp_driver_gpio was split out of "driver" in IDF 5.3
#  - esp_hal_ana_conv (ADC HAL types) only exists in IDF 6.0+
set(TTGO_POWER_REQUIRES freertos driver esp_adc)
if(IDF_VERSION_MAJOR GREATER_EQUAL 6 OR
   (IDF_VERSION_MAJOR EQUAL 5 AND IDF_VERSION_MINOR GREATER_EQUAL 3))
    list(APPEND TTGO_POWER_REQUIRES esp_driver_gpio)
endif()
if(IDF_VERSION_MAJOR GREATER_EQUAL 6)
    list(APPEND TTGO_POWER_REQUIRES esp_hal_ana_conv)
endif()

idf_component_register(
    SRCS "./src/source/ttgo_power.c"
    INCLUDE_DIRS "." "./src"
    REQUIRES ${TTGO_POWER_REQUIRES}
)
