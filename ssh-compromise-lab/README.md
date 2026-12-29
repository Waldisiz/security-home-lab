# Incident Report — SSH Compromise (linuxubuntu)

## 1. Summary
Обнаружена успешная атака: hydra, поднятие прав и закрепление в authorized_keys. Атакующий сначала использовал сканер nmap, чтобы выяснить, какой порт открыт, и после этого начал успешную атаку брутфорсом, которая подобрала пароль пользователя victim. Были подняты права, закрепление — созданным ssh-ключом. **True Positive.**

## 2. Timeline
- 19:41–19:47 — шквал Failed password for victim (брутфорс)
- 19:47:32 — Accepted password for victim → брут пробил
- 19:56:06 — victim … sudo find . -exec /bin/sh → root
- 20:04:00 — Accepted publickey for root → вход по бэкдор-ключу

## 3. Findings
атакующий сканировал порты и нашёл открытый ssh 22 == после этого начал атаку брутфорсом (hydra), которая всё-таки приняла атакующего в сервер == дальше права root были получены с помощью find (GTFOBins) == после этого атакующий закрепился созданным ssh-ключом, подменённым в authorized_keys.

- 19:31:54, plain connection closed с 127.0.0.1 = скан нашёл открытый
- 19:41:24, Failed password for victim from 127.0.0.1 port 41072 = начало брутфорса
- 19:47:34, Failed password for victim from 127.0.0.1 port 53754 = конец брутфорса
- 19:47:32, Accepted password for victim from 127.0.0.1 port 53782 ssh2 = атакующий принят в систему
- 19:56:06, sudo: victim … COMMAND=/usr/bin/find . -exec /bin/sh = атакующий поднял права (find)
- 19:56:06, session opened for user root by victim = атакующий получил права
- 20:04:00, accepted publickey for root from 127.0.0.1 port 50946 = атакующий сделал вход по ключу

sudo cat /root/.ssh/authorized_keys = показал что ключ был подложен

## 4. IOCs
- Скомпрометированная учётка: victim
- Бэкдор-ключ: ED25519 SHA256:Ouf0nz…
- Вредоносная команда: find . -exec /bin/sh
- 127.0.0.1 (да да, знаю, это я)

## 5. Impact / Severity
Атакующий получил доступ к правам root + подмена ssh-ключа. **Severity: Critical.**

## 6. Recommendations
- удалить чужой ключ /root/.ssh/authorized_keys
- снести sudo-правило /etc/sudoers.d/victim
- выключить password auth → key-only
- сбросить пароль victim, забанить источник
- проверить хост на другие следы
- проверить целостность файлов
