zephyr_include_directories(include)
zephyr_library()

if(CONFIG_SHIELD_DONGLE_DISPLAY OR CONFIG_SHIELD_DONGLE_DISPLAY_096)

        add_subdirectory(${ZEPHYR_CURRENT_MODULE_DIR}/drivers/display)

endif()