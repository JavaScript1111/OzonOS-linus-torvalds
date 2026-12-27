# ZenOS в эмуляторе v647

Эмулятор — репозиторий [v647](https://github.com/JavaScript1111/v647), ветка `arena/9cf486ad-v647` (последний успешный CI). Это форк v86 с JIT, в том числе 64-bit.

Готовый однофайловый эмулятор:  
https://github.com/JavaScript1111/v647/releases/download/latest/index.html

## Запуск ISO

1. Соберите `out/zenos-*-x86_64.iso` (`./build.sh`) или скачайте артефакт Actions.
2. Скачайте `index.html` релиза v647 (или возьмите `out/emulator/v86.html` из артефакта сборки ZenOS).
3. Откройте HTML в браузере (можно с диска, `file://`).
4. В поле CD/ISO выберите образ ZenOS.
5. RAM: **512–1024 МиБ** (2 ГиБ в браузере часто тяжело).
6. Старт. В меню GRUB выберите **ZenOS (v86 emulator)** — `nomodeset`, без ACPI/SMP, консоль VGA+COM.

Сеть в v86 — NE2000; NetworkManager может не поднять Wi-Fi (его нет). Гостевые qemu/spice агенты в эмуляторе не нужны.

## Почему не QEMU-профиль

v647 грузит образ как **IDE CD-ROM (El Torito)**, как SeaBIOS. Наш ISO уже BIOS+ISO9660 (`grub-mkrescue`). Отдельный диск не обязателен.
