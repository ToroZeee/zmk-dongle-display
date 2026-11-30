zephyr_include_directories(include)
zephyr_library()
zephyr_library_sources(src/custom_status_screen.c)
zephyr_library_sources(src/screen_rotate_init.c)
if(CONFIG_SHIELD_DONGLE_DISPLAY OR CONFIG_SHIELD_DONGLE_DISPLAY_096)

        add_subdirectory(${ZEPHYR_CURRENT_MODULE_DIR}/drivers/display)

endif()