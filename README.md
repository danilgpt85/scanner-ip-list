# Списки адресов сканеров

Адреса, которые сканируют интернет: перебирают подсети, порты, ищут сайты и сервисы. Собираются автоматически ловушкой: это адрес, который нигде не опубликован и ни одному сайту не принадлежит. Кто на него пришёл, тот сканирует. Обновление раз в сутки.

Файлы (одна сеть на строку, строки с `#` это комментарии):

- `ru-gov-scanners.txt` — сканеры госорганов РФ и их подрядчиков (ГРЧЦ, Киберок, ФСО). Проверены вручную, можно закрывать для всех сервисов.
- `scanners-ru.txt` — пойманные ловушкой адреса из российских сетей.
- `scanners.txt` — все пойманные ловушкой адреса (в основном мировые сканеры: Shodan, Censys и подобные).
- `scanners.csv` — то же с подробностями: AS, страна, первое и последнее появление, число попаданий, порты.

Правила отбора: адрес приходил за последние 30 дней, стучался минимум на 2 порта или минимум 5 раз. Домашние и мобильные сети операторов отбрасываются, чтобы не заблокировать обычных людей. Через 30 дней тишины адрес выпадает из списка сам.

Постоянные ссылки:

```
https://raw.githubusercontent.com/danilgpt85/scanner-ip-list/main/ru-gov-scanners.txt
https://raw.githubusercontent.com/danilgpt85/scanner-ip-list/main/scanners-ru.txt
https://raw.githubusercontent.com/danilgpt85/scanner-ip-list/main/scanners.txt
https://raw.githubusercontent.com/danilgpt85/scanner-ip-list/main/scanners.csv
```

Формат совместим с `acl src -f` в HAProxy, ipset/nftables и traffic-guard.

---

Scanner IP lists collected by an unpublished honeypot address, updated daily. `ru-gov-scanners.txt` is a manually verified list of Russian state scanners; the rest is automatic (last 30 days, ≥2 ports or ≥5 hits, residential/mobile ranges excluded). Use at your own risk.
