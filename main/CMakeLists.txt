idf_component_register(SRCS "main.c"
                    INCLUDE_DIRS "."
                    REQUIRES esp_hosted esp_http_server esp_wifi esp_event esp_netif esp_driver_gpio led_toggle)