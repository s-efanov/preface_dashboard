[← К обзору](../README.md) · [Устройство ECMC1](../HARDWARE/README.md) · [Словарь](../TRANSLATION/README.md)

# Где хранятся переводы в других Geely

В исследованных проектах встречаются как минимум три способа хранения надписей. Тексты бывают внутри программы микроконтроллера, в ресурсах графического приложения и в составе общей системы нескольких экранов. Для Preface FS11-A3 место хранения ещё предстоит определить.

## Coolray SX11-A5 — программа и внешняя графика

В [проекте kuzya2k12](https://github.com/kuzya2k12/geely-coolray-dashboard-translation) показаны Infineon TRAVEO T2G CYT3DL и две внешние NOR по 64 МиБ. Во внешней памяти нашли изображения, анимацию и шрифты. Внутренний образ Code Flash объёмом 4 160 КиБ содержит в том числе программу, тексты и наборы с кириллицей. Следовательно, даже полный комплект картинок может не содержать переводимых сообщений.

При разборе образа нашли 41 DID основного приложения A5. Сравнение со значениями Preface получилось таким.

| Поле | Coolray SX11-A5, статический анализ | Preface FS11-A3, реальный ответ |
|---|---|---|
| F18A | `511049` | `511049` |
| F180 | `V010002Rel03` | `02.01.05` |
| F189 | `0007211C20/AA` | `0007211D10/AA` |
| F195 | `V010012` | `V10026` |
| F113 | `04 04 04 04` | `04 04 01 0A` |
| FDC0 | `V010012` и `20 24 09 15` | Отказ `31` |

Для F180 в образе A5 проверены 16 байт, которые использует обработчик идентификатора. Другая строка версии в заголовке приложения к этому полю не относится. [Разбор образа A5](https://github.com/kuzya2k12/geely-coolray-dashboard-translation/blob/836b86d05004e52b0c0628996ccad0cca9f68d3c/FLASH/whats_in_dump.md) и [отчёт по памяти](https://github.com/kuzya2k12/geely-coolray-dashboard-translation/blob/836b86d05004e52b0c0628996ccad0cca9f68d3c/FLASH/reports/cm_report.md).

Результаты работы программы в SRAM и восстановления A5 относятся к исследованному контроллеру. В описании экспериментов A5 фигурируют потеря изображения и последующее восстановление заголовка приложения. Даже если сама программа работает в ОЗУ, это ещё не гарантирует отсутствие изменений во флеш-памяти на остальных этапах. У Preface другая версия загрузчика, карта памяти неизвестна. Проверенного способа восстановить изображение после неудачной записи у нас нет.

## Coolray SX11-A3 — QNX и Kanzi

В [Uranus DIM OS](https://github.com/ssharkexe/uranus-dim-os) локализована цветная панель Coolray. Сравнили `stock_app.sv` и `app.sv` из [версии 2.06.2](https://github.com/ssharkexe/uranus-dim-os/releases/tag/v2.06.2) без установки. Вариант с сервисным меню в сравнение не входил.

| Объект | Результат сравнения |
|---|---|
| `base/app/rc_hmi/` | В каждом пакете 268 файлов. Совпали 241, отличаются 27. |
| `sx11.kzb` | 1 769 записей в исходном пакете и 1 793 в изменённом |
| Китайская таблица CN | 253 изменения существующих ключей. Из них 252 текстовые ссылки и одна ссылка на стиль. В 245 случаях иероглифы заменили кириллицей. |
| Русская таблица ru | Присутствовала и в исходном варианте. Среди существовавших ключей изменены только `Unit_M` и `Unit_KM`. |
| Остальные файлы | Менялись `rc_hmi.exe`, `GeneralData.xml` и 24 фона. Все девять TTF совпали. |
| `RcAppVersion` | В обоих пакетах `HMI_RC:D140` |

В этом примере поиск только файлов с пометкой `ru` пропустил бы почти весь перевод. Поля MCU и SoC в интерфейсе Coolray не устанавливают значение AC и GC у Preface. Происхождение `stock_app.sv` как полного дампа не подтверждено. USB-установка пакета для SX11-A3 ничего не говорит о чтении файлов ECMC1.

<details>
<summary>Контрольные суммы сравниваемых файлов (SHA-256)</summary>

```text
9d806f5340668bc38996d1d546e1d70a16e06d65c674ccb8f37288e6f5a034ce  stock_app.sv
6add2c92823a156d94280bcc341b03efeb71ac93bde8131a8ed81d1ed1d97c27  app.sv
778802b967c3063151a91eadee53fa9d2ac119b1300710f8db6531aebca2af5f  ipk_full_dump.bin (A5)
```

</details>

## Почему встречается FS11 в чужих образах

- **Monjaro 2025, KX11-A2.** В разобранном комплекте пять файлов Kanzi передаются через Android и общее сетевое хранилище для QNX, профиль `GLY_KX11_A2`. Среди ресурсов `ClusterHMI` и `ParkingAssist` нашлись [похожие надписи](../TRANSLATION/README.md#что-дал-словарь-monjaro). Отдельного ADB на приборке для этого не требовалось.
- **Boyue L и Cityray.** В образе Boyue L есть настройки NFS для `/shared`, ресурсы `ClusterHMI` и отдельный файл дисплея Desay SV. В изученном установщике замена ресурсов приборки не подтверждена. В [отчёте AtlasDim](https://github.com/mmwtl/AtlasDim/blob/main/notes/RESEARCH.md) описана платформа SA8155 с QNX и гостевым Android. [Путь из Cityray](https://github.com/mmwtl/AtlasDim/blob/main/docs/cityray-kzb-fonts.md#L1-L10) содержит `GLY_FS11-A2J1/ClusterHMI/resource.kzb`.
- **Xingrui L и экспортный Preface.** Семейство [AutoLink AL-C1](https://www.auto-link.com.cn/product/details_496_715.html) упоминает Xingrui L, а [английская страница](https://en.auto-link.com.cn/product/details_545_1014.html) — экспортный Preface. В [спецификации гибрида Xingrui L](https://www.geely.com/-/media/project/web-portal/parallel-car/xingruil/geely-xingrui-l-zhiqing-specification-table.pdf) указан 8155. В [российской карте ТО для Preface](https://www.uservice.ru/service/regulations/geely/preface/) указан код FS11-A2J1. По этим сведениям нельзя определить процессор китайской FS11-A3.

В прежних образах встречались `GLY_FS11-A2` и `FS11ClusterAnimation.mp4` рядом с профилями других машин. Совпадения `FS11_A3` или `FS11-A3` тогда не нашли. Название профиля может сохраняться при повторном использовании ресурсов.

## Atlas и Galaxy — Linux и Unity

| Комплект | Что исследовали |
|---|---|
| [Atlas 2025 GMCustoms](https://t.me/Devblog_Atlas2025/49) | Установщик OTA 2.0.0 проверяет модель DHU649G и передаёт `dashboard.img` на две цели ГУ. В этой ветке нет чтения памяти IPK или подтверждённой проверки записанной копии. |
| Starship 7 2026 и Starshine 7 | В шести исследованных образах ECARX Linux 1.12.0 и Unity 2021.3.17f1 нашли `cluster-hmi-e245`. Меняли таблицы в `resources.assets`, строки в `global-metadata.dat` и расположение элементов. Установщики ссылаются на семейство `cp_rootfs`. |
| [Starship 7 2025 до рестайлинга](https://t.me/snickerspro/190/45356) | Есть демонстрация отдельного DIM Flasher. Само приложение для этой версии не исследовано. По видео нельзя установить транспорт, смысл разделов или восстановление после обрыва. |

В таблицах Galaxy проверяли `NotificationCSV`, `NavTBT`, `NavLane` и `XCLang-ZH`. Из 402 ключей предупреждений Monjaro для 338 нашёлся тот же номер у обеих Galaxy. В 90 случаях китайские строки совпадали буквально, в 244, включая эти 90, — после удаления пробелов и переносов. Совпадение номера предупреждения недостаточно для переноса перевода.

[Разбор разделов IHU623G](../IHU/README.md) не содержит ожидаемых целей этих установщиков. Профиль FS11-A3 в самих приложениях приборки не обнаружен.

## Версии о движке ECMC1

| Версия | Откуда она взялась | Что проверять в пакете Preface |
|---|---|---|
| Kanzi | XinTongda указала `KANZI 图像引擎开发软件` в [перечне приобретённого ПО, стр. 174](https://reportdocs.static.szse.cn/UpFiles/rasinfodisc1/202403/RAS_202403_2921056F91822E30824D3AB860A45469AAA71F.pdf#page=174). В [раннем README проекта Coolray](https://github.com/kuzya2k12/geely-coolray-dashboard-translation/blob/b5cdfa5d1ab9011d79fb482d235f232f50e2381d/README.md#L175-L176) есть упоминание дампа Preface около 8 ГБ с Linux и Kanzi. Сам образ и его привязка к ECMC1 V02 отсутствуют. | Ресурсы `.kzb` вместе с приложением, которое их загружает. [Kanzi поддерживает несколько ОС](https://docs.kanzi.com/3.9.16/en/working-with/deploying-applications/deploying-kanzi-applications.html). |
| AWTK | ZLG демонстрирует [приборку с RTOS и AWTK](https://www.zlgmcu.com/carbcontrol/carbcontrol/article/id/80.html). В [исходниках конца 2024 года](https://github.com/zlgopen/awtk/blob/5da24c1ada2434a563e77fc9ff9f4a5392061844/src/awtk_version.h#L24-L33) версия 1.7.1. Префикс GC `1.00.00` движок не идентифицирует. | [Таблицы строк](https://github.com/zlgopen/awtk/blob/5da24c1ada2434a563e77fc9ff9f4a5392061844/docs/locale.md#L32-L44) вроде `assets/default/raw/strings/zh_CN.bin`, соседние `ui` и `styles`. Ресурсы могут быть встроены. |
| Инструменты XinTongda | [Производитель описывает](https://vip.stock.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?id=12749268&stockid=301106) адаптацию ОС и собственную среду разработки интерфейса. В [профиле компании](https://www.zhaopin.com/companydetail/CZ505429120.htm) фигурирует платформа TDP. | Формат ресурсов, приложение и библиотечные зависимости именно для `6608211628`. |

Пока нет оснований выбрать для ECMC1 какую-либо из этих технологий или назвать ОС. Показанная в меню строка `FS11_A3-1.042` идентифицирует проект.
