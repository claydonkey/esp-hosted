# The following lines of boilerplate have to be in your project's CMakeLists
# in this exact order for cmake to work correctly
cmake_minimum_required(VERSION 3.5)

set(PROJECT_VERSION_MAJOR_1 "0")
set(PROJECT_VERSION_MAJOR_2 "0")
set(PROJECT_VERSION_MINOR "6")
message(*************************************************************************************)
message("                    Building ESP-Hosted-MCU FW :: ${PROJECT_VERSION_MAJOR_1}.${PROJECT_VERSION_MAJOR_2}.${PROJECT_VERSION_MINOR} ")
message(*************************************************************************************)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
set(APPEND EXCLUDE_COMPONENTS lwip esp_netif)
#set(COMPONENTS main nvs_flash protocomm esp_rom)
set(COMPONENTS esp_timer esptool_py bootloader main nvs_flash esp_rom esp_wifi protocomm )
#set(COMPONENTS main nvs_flash protocomm esp_gdbstub) # incase gdbsub needed
project(network_adapter)
idf_build_set_property(COMPILE_OPTIONS "-fdiagnostics-color=always" APPEND)

# Vectrx2020: copy network_adapter.bin (the file the Studio's Update ESP32 Firmware
# sends) to vectrx2020_Resources/Firmware/ESP32 (git-ignored in the framework repo)
# once ESP-IDF has generated it. Skipped when this tree is not inside the framework.
set(VECTRX_FIRMWARE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../vectrx2020_Resources/Firmware/ESP32")
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../../vectrx2020_Resources")
    add_custom_target(vectrx_stage_firmware ALL
        COMMAND ${CMAKE_COMMAND} -E make_directory "${VECTRX_FIRMWARE_DIR}"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${CMAKE_BINARY_DIR}/${CMAKE_PROJECT_NAME}.bin" "${VECTRX_FIRMWARE_DIR}"
        DEPENDS gen_project_binary
        COMMENT "Copying the ESP32 firmware to ${VECTRX_FIRMWARE_DIR}"
        VERBATIM)
endif()
