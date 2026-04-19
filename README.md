***Минимальная и изолированная схема запуска Tor-клиента в rootless Podman на Fedora с контейнером на базе Alpine. Tor работает внутри контейнера, на хосте доступен локальный SOCKS5-прокси 127.0.0.1:9050. Для обхода блокировок используется obfs4 через lyrebird.***

Цель — изолировать Tor от системы, сохранив привычный рабочий процесс:
- CLI через `torsocks`  
- приложения с поддержкой SOCKS5  
- браузеры через 127.0.0.1:9050

---

## Возможности
- Rootless Podman на Fedora  
- Контейнер с Tor на Alpine  
- Поддержка obfs4 через lyrebird  
- Доступ только с localhost (127.0.0.1:9050)  
- Совместимость с `torsocks`  
- Нет прозрачного проксирования всей системы

---

## Архитектура

Приложения на хосте  
├─ `torsocks`  
└─ SOCKS5 127.0.0.1:9050 → Контейнер (Tor + lyrebird) → obfs4 bridges → Tor сеть

---

## Требования
- Fedora  
- Установленный Podman  
- Интернет  
- Рабочие obfs4 мосты

---

## Быстрая инструкция

### 1. Установка Podman
```bash
sudo dnf install -y podman podman-compose
podman info
```

### 2. Структура проекта
```bash
mkdir -p ~/podman/tor
cd ~/podman/tor
# ожидаемая структура:
# ~/podman/tor/
# ├── Containerfile
# └── torrc
```

### 3. Containerfile
```dockerfile
FROM alpine:latest

RUN apk add --no-cache tor torsocks lyrebird && \
    mkdir -p /var/lib/tor /tmp && \
    chown -R tor:tor /var/lib/tor && \
    chmod 1777 /tmp

COPY torrc /etc/tor/torrc

USER tor
EXPOSE 9050
CMD ["tor", "-f", "/etc/tor/torrc"]
```

### 4. Пример torrc
```text
SocksPort 0.0.0.0:9050

UseBridges 1
ClientTransportPlugin obfs4 exec /usr/bin/lyrebird

# Замените на актуальные мосты
Bridge obfs4 51.3...UQ iat-mode=0
Bridge obfs4 57.29....UQ iat-mode=0
Bridge obfs4 86.1.../QA iat-mode=0

DataDirectory /var/lib/tor
Log notice stdout
```

### 5. Сборка
```bash
podman build --no-cache -t tor-client .
```

### 6. Запуск
```bash
podman rm -f tor-client 2>/dev/null || true

podman run -d \
  --name tor-client \
  -p 127.0.0.1:9050:9050 \
  tor-client
```

### 7. Логи
```bash
podman logs -f tor-client
# Ожидается: Bootstrapped 100% (done)
```

### 8. Проверка SOCKS
```bash
curl --proxy socks5h://127.0.0.1:9050 https://icanhazip.com
```

### 9. torsocks
```bash
sudo dnf install torsocks

# Примеры
torsocks curl https://icanhazip.com
torsocks wget https://example.com
torsocks git clone https://github.com/...
```

---

## Настройка браузеров

- Firefox: Settings → Network Settings → Manual proxy  
  - SOCKS Host: `127.0.0.1`  
  - Port: `9050`  
  - SOCKS v5, включить “Proxy DNS when using SOCKS v5”

- Chromium:
```bash
chromium --proxy-server="socks5://127.0.0.1:9050" \
  --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"
```

---

## Управление контейнером
```bash
podman start tor-client
podman stop tor-client
podman restart tor-client
podman logs -f tor-client
```

---

## Автозапуск (systemd user)
```bash
podman generate systemd --name tor-client --files --new
mkdir -p ~/.config/systemd/user
mv container-tor-client.service ~/.config/systemd/user/

systemctl --user daemon-reload
systemctl --user enable --now container-tor-client.service
loginctl enable-linger "$USER"
```

---

## Частые проблемы
- obfs4proxy not found — используйте `lyrebird`.  
- SOCKS не отвечает — проверьте `SocksPort` (должен быть `0.0.0.0:9050`) и отсутствие `SocksPolicy`.  
- Bootstrapped, но нет соединений — нормально; Tor может не достроить цепочку с первого раза.

---

## Безопасность — ключевые моменты
- Это НЕ VPN — только настроенные приложения идут через Tor.  
- Всегда использовать `socks5h://` (h = DNS через Tor).  
- Некоторые приложения могут игнорировать прокси — `torsocks` помогает частично, но не универсально.

---

## Практическое использование — варианты
1. torsocks (универсально, через LD_PRELOAD)  
   - Ограничения: не работает с setuid, UDP, некоторыми бинарями.  
2. SOCKS напрямую (браузеры) — см. секцию выше.  
3. Переменные окружения:
```bash
export ALL_PROXY=socks5h://127.0.0.1:9050
```
4. Для Python:
```python
# pip install requests[socks]
import requests
proxies = {"http":"socks5h://127.0.0.1:9050","https":"socks5h://127.0.0.1:9050"}
print(requests.get("https://icanhazip.com", proxies=proxies).text)
```
5. Алиасы:
```bash
alias torify="torsocks"
alias tor-browser="/usr/bin/chromium-browser --proxy-server='socks5://127.0.0.1:9050'"
```

---

## Что можно улучшить
- Смена IP через ControlPort (SIGNAL NEWNYM)  
- Несколько Tor-контейнеров для ротации цепочек  
- Изоляция приложений (clean/dirty профили)  
- Полный transparent proxy (iptables) — более сложная схема

---

## Итог
Контейнеризированный Tor-клиент с obfs4 и локальным SOCKS5, совместимый с `torsocks`, даёт изолированную и практичную схему для работы через Tor.
