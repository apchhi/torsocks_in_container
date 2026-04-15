Tor клиент в Podman на Fedora (Alpine + obfs4 bridges)

Минимальная и изолированная настройка Tor-клиента для Fedora с использованием Podman и контейнера на базе Alpine.

В этой схеме Tor работает внутри контейнера, а на хосте доступен локальный SOCKS5-прокси по адресу 127.0.0.1:9050. Для обхода блокировок используются obfs4 bridges через Lyrebird.

Цель — изолировать Tor от системы, но использовать его так же, как при классической установке:

CLI через torsocks

приложения с поддержкой SOCKS5

браузеры через 127.0.0.1:9050



---

Возможности

Rootless Podman на Fedora

Контейнер с Tor на Alpine

Поддержка obfs4 через lyrebird

Доступ только с localhost (127.0.0.1:9050)

Совместимость с torsocks

Без прозрачного прокси всей системы



---

Архитектура

[ Приложения на хосте ]
        │
        ├── torsocks
        └── SOCKS5 (127.0.0.1:9050)
                │
                ▼
[ Контейнер Podman: Tor + Lyrebird ]
                │
                ▼
         [ obfs4 bridges ]
                │
                ▼
            [ Tor сеть ]


---

Требования

Fedora

Установленный Podman

Интернет

Рабочие obfs4 мосты



---

1. Установка Podman

sudo dnf install -y podman podman-compose

Проверка:

podman info


---

2. Структура проекта

mkdir -p ~/podman/tor
cd ~/podman/tor

~/podman/tor/
├── Containerfile
└── torrc


---

3. Containerfile

FROM alpine:latest

RUN apk add --no-cache tor torsocks lyrebird && \
    mkdir -p /var/lib/tor /tmp && \
    chown -R tor:tor /var/lib/tor && \
    chmod 1777 /tmp

COPY torrc /etc/tor/torrc

USER tor

EXPOSE 9050

CMD ["tor", "-f", "/etc/tor/torrc"]


---

4. Конфигурация Tor

SocksPort 0.0.0.0:9050

UseBridges 1
ClientTransportPlugin obfs4 exec /usr/bin/lyrebird

Bridge obfs4 51.38.220.35:42954 B84BDFE3724928B06FC178FF50D5852E5AB7942A cert=6tpTDdnOaRl2elQqdxSmrJ5Gt9JkWcbquznpxx/lqVjRKv/bVecFnXie96KoblCWfvVjYA iat-mode=0
Bridge obfs4 57.129.117.251:61919 85F9547D13078145C9D894AFB981BA6E4B880B61 cert=TZc+BzJg7PNIxRt0uXt3aYVmALDwV3y0UeYAioxrPfjS3Fz9lE5oTOzoX2ShaCxVtuA+UQ iat-mode=0
Bridge obfs4 86.119.0.151:25262 CDA13CF52FFF3A70AEFB3A793B16DC2A63406531 cert=veuTKH5BmSqP3Lbashf8DiprMXxenwTryXRVNKMqMJ+vL2lyC3rzQQQlVwaGgjv6UUU/QA iat-mode=0

DataDirectory /var/lib/tor
Log notice stdout


---

5. Сборка

podman build --no-cache -t tor-client .


---

6. Запуск

podman rm -f tor-client 2>/dev/null || true

podman run -d \
  --name tor-client \
  -p 127.0.0.1:9050:9050 \
  tor-client


---

7. Проверка логов

podman logs -f tor-client

Ожидается:

Bootstrapped 100% (done)


---

8. Проверка SOCKS

curl --proxy socks5h://127.0.0.1:9050 https://icanhazip.com


---

9. Использование torsocks

sudo dnf install torsocks

# примеры
torsocks curl https://icanhazip.com
torsocks wget https://example.com
torsocks git clone https://github.com/...


---

10. Браузеры

Firefox

SOCKS: 127.0.0.1

Порт: 9050

SOCKS v5

Proxy DNS включить


Chromium

chromium --proxy-server="socks5://127.0.0.1:9050" \
--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"


---

11. Управление контейнером

podman start tor-client
podman stop tor-client
podman restart tor-client
podman logs -f tor-client


---

12. Автозапуск

podman generate systemd --name tor-client --files --new
mkdir -p ~/.config/systemd/user
mv container-tor-client.service ~/.config/systemd/user/

systemctl --user daemon-reload
systemctl --user enable --now container-tor-client.service

loginctl enable-linger "$USER"


---

13. Частые проблемы

obfs4proxy not found

Используй lyrebird, а не obfs4proxy.


---

SOCKS не отвечает

Причины:

SocksPort не 0.0.0.0

есть SocksPolicy



---

Bootstrap есть, но нет соединений

Нормально — Tor иногда не может построить цепочку с первого раза.


---

14. Безопасность

Это НЕ VPN

Только настроенные приложения идут через Tor

Всегда используй socks5h://



---

15. Итог

Tor в контейнере
обход блокировок через obfs4
локальный SOCKS5
совместимость с torsocks
Полноценная изолированная Tor-среда.



p.s.

***ИСПОЛЬЗОВАНИЕ***

Отлично — у тебя теперь полностью рабочая схема:

Tor в контейнере → ✅

obfs4 bridges → ✅

SOCKS доступен на 127.0.0.1:9050 → ✅

curl уже проходит → ✅


Теперь вопрос — как это использовать на практике.


---

🧠 Общая логика

Ты построил SOCKS5-прокси:

127.0.0.1:9050 → Tor → bridges → интернет

Любое приложение должно:

👉 либо уметь SOCKS
👉 либо запускаться через torsocks


---

🔹 Вариант 1 — torsocks (универсально)

Это самый близкий к "классической установке" способ.

Установка (если ещё нет)

sudo dnf install torsocks


---

Использование

torsocks curl https://icanhazip.com
torsocks wget https://example.com


---

Любые CLI-программы

torsocks git clone https://github.com/...
torsocks ssh user@host
torsocks python script.py

👉 Работает через LD_PRELOAD, перехватывает сетевые вызовы


---

Ограничения torsocks

❗ НЕ работает с:

setuid программами

некоторыми бинарями с нестандартной сетью

UDP



---

🔹 Вариант 2 — через SOCKS напрямую (лучше для браузеров)


---

🌐 Firefox

Открываешь:

Settings → Network Settings → Manual proxy

Ставишь:

SOCKS Host: 127.0.0.1

Port: 9050

✔ SOCKS v5

✔ Proxy DNS when using SOCKS v5



---

🌐 Chromium / Chrome

Запуск:

chromium --proxy-server="socks5://127.0.0.1:9050"

или твой путь:

/usr/bin/chromium-browser --proxy-server="socks5://127.0.0.1:9050"


---

🔐 Важно для браузеров

Добавь:

--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"

Иначе DNS может утекать.


---

🔹 Вариант 3 — через переменные окружения

Работает для многих программ:

export ALL_PROXY=socks5h://127.0.0.1:9050

Теперь:

curl https://icanhazip.com


---

🔹 Вариант 4 — для Python / скриптов

requests + socks

pip install requests[socks]

import requests

proxies = {
    "http": "socks5h://127.0.0.1:9050",
    "https": "socks5h://127.0.0.1:9050"
}

print(requests.get("https://icanhazip.com", proxies=proxies).text)


---

🔹 Вариант 5 — твоя архитектура (лучший вариант)

Ты уже делал алиасы (identity, dirty и т.д.)

Сделай так:


---

alias для Tor-прокси

alias torify="torsocks"


---

alias для браузера через Tor

alias tor-browser="/usr/bin/chromium-browser --proxy-server='socks5://127.0.0.1:9050'"


---

🔥 Важные моменты безопасности

1. DNS

Всегда используй:

socks5h://

НЕ:

socks5://

👉 h = DNS через Tor


---

2. IP не один

Tor меняет цепочки → IP может прыгать


---

3. Это НЕ VPN

часть трафика может уйти мимо (если приложение игнорирует прокси)

torsocks решает это частично



---

🚀 Что можно сделать дальше (по желанию)

Теперь у тебя база готова. Можно улучшить:

1. 🔁 смена IP (ControlPort)

→ SIGNAL NEWNYM

2. 🧱 несколько Tor контейнеров

→ ротация / разные цепочки

3. 🔐 изоляция приложений

→ как ты планировал (clean / dirty профили)

4. 🌐 полный transparent proxy

→ через iptables (но тебе сейчас не нужно)


---

Итог

Ты сделал:

✔ контейнеризированный Tor клиент
✔ с obfs4 обходом DPI
✔ с SOCKS интерфейсом
✔ совместимый с torsocks

Это практически production-ready схема.


---

Если хочешь — дальше можно:

👉 встроить это в систему профилей (identity, dirty, dev)
👉 или сделать автоматическую ротацию IP и мульти-Tor архитектуру
