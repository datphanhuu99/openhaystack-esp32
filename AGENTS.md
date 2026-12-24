# AGENTS.md — openhaystack

## Mục đích
Fork OpenHaystack (seemoo-lab) để tự tạo tag BLE được mạng Find My của Apple theo dõi; trọng tâm của fork: firmware ESP32 (`openhaystack-esp32`).

## Stack
Firmware: C, ESP-IDF 4.2 (ESP32, không S2). App macOS: Swift (Xcode). Mobile: Flutter (`openhaystack-mobile`). Micro:bit v1, Linux HCI (Python).

## Build/test
Không có target trong `_docker/build.sh`. Firmware ESP32: `cd Firmware/ESP32 && idf.py build` (hoặc `./flash_esp32.sh <port>` để nạp). Bản ESP-IDF mới hơn: dùng image `builder-esp` (xem `embedded/cyd-tools/AGENTS.md`, lệnh `idf -C Firmware/ESP32 -B Firmware/ESP32/build build`). App macOS chỉ build được trên Mac. Không có test tự động.

## Chạy để test UI/UX
Fork chỉ cần firmware: nạp rồi xem log `idf.py monitor`. App macOS/mobile không chạy được trên máy Linux này.

## Bản đồ thư mục
- `Firmware/ESP32/main/openhaystack_main.c`: quảng bá BLE với 1 khoá tĩnh. `sdkconfig`, `partitions.csv`, `flash_esp32.sh`.
- `Firmware/Linux_HCI/HCI.py`, `Firmware/Microbit_v1/`: firmware khác.
- `OpenHaystack/`: app macOS (+ plugin Mail). `openhaystack-mobile/`: app Flutter.
- `CVE-2020-9986/`, `Resources/`: PoC và tài nguyên.

## Bỏ qua khi đọc
`Firmware/ESP32/build/`, `Firmware/Microbit_v1/blessed` (submodule), `*.xcodeproj`, `Resources/`.

## Lệch chuẩn
Fork: upstream `seemoo-lab/openhaystack`, origin `datphanhuu99/openhaystack-esp32`. Giữ style upstream; chỉ áp chuẩn cho phần thêm. `Firmware/ESP32/sdkconfig` hay bị sửa cục bộ, đừng commit lẫn.
