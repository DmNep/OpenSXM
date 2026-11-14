# V100 SXM2 pinout reference (внешний источник)

Скопировано из [pigeon-labs-stack/v100-sxm2-reference](https://github.com/pigeon-labs-stack/v100-sxm2-reference), коммит `main` на 2026-11-14.

Куратор — Pigeon Labs; оригинальная реверс-инженерная работа принадлежит авторам, указанным в `data/sources.csv` (Brian Benchoff, xinyuuliu, mtf electronics studio и др.) и в исходном `docs/sources.md` репозитория.

## Содержимое
- `data/pinout.csv` — все 800 канонических контактов (разъёмы A и B).
- `data/connector-a.csv`, `data/connector-b.csv` — то же самое отдельно по разъёмам.
- `data/nvlink-2gpu-connections.csv`, `data/nvlink-4gpu-connections.csv` — готовые таблицы соединений NVLink для 2х/4х GPU (TX↔RX, лейн, полярность).
- `data/nvlink-2gpu-groups.csv`, `data/nvlink-4gpu-groups.csv`, `data/nvlink-pad-groups.csv` — группировка линков NVHS.
- `data/sources.csv` — список первоисточников и их ограничения.
- `workbook/V100-SXM2-Pinout-and-NVLink.xlsx` — тот же материал в виде книги Excel.
- `LICENSE.md` — условия использования (см. ниже).

## Лицензия и статус

Оригинальный текст и курируемые таблицы — CC BY-SA 4.0, KiCad-материалы (сюда не копировались) — CERN-OHL-W-2.0. Электрические факты, имена пинов и физика сокета сами по себе не являются объектом авторского права — лицензии покрывают только куратороскую компиляцию и оформление. Подробности — в `LICENSE.md`. При дальнейшем распространении этих файлов сохраняйте указание источника выше.

Это **куратороский справочник, не аппаратно подтверждённый проект**. Физическая ориентация разъёмов A/B и соответствие footprint не установлены автором — перед использованием в своей плате проверять самостоятельно (см. `[README.md](../../../README.md)` этого репозитория: "угаданная распиновка убивает модуль").

Собственная прозвонка двойной карты в этом репозитории (`docs/probe-one-link.csv`, `docs/probe-12v.csv`) совпала 1:1 с данными `connector-a.csv` и `nvlink-2gpu-connections.csv` из этого набора (группа NVHS4↔NVHS5, ряды питания 21-36 разъёма A).
