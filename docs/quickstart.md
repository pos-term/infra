# Запуск POS Term с нуля

Этот сценарий запускает серверный стенд, терминал и Android-приложение на одном компьютере. Терминал отправляет тестовый платёж в Kafka, процессор сохраняет результат, а Android показывает его в истории. Для терминала на Raspberry Pi или в QEMU используйте адреса из [отдельного раздела](#терминал-на-raspberry-pi-или-в-qemu).

## Подготовка

Понадобятся Git, `curl`, запущенный Docker с Compose, Go 1.26 или новее и Android Studio с SDK 37, Android Emulator и Platform-Tools (`adb`). Склонируйте три репозитория в одну папку.

```bash
mkdir pos-term-demo
cd pos-term-demo
git clone https://github.com/pos-term/infra.git
git clone https://github.com/pos-term/term-emulator.git
git clone https://github.com/pos-term/mobile-dashboard.git
```

## 1. Запустить серверный стенд

В каталоге `infra` выполните команды ниже. Копируйте `.env.example` при первом запуске. Compose скачивает публичный образ процессора из GHCR. Стандартной конфигурации нужны свободные порты `5432`, `6379`, `8080`, `8088`, `8089` и `9094`.

```bash
cp .env.example .env
docker compose pull payment-processor
docker compose up -d
curl -fsS --retry 20 --retry-all-errors --retry-delay 2 --max-time 5 http://localhost:8080/readyz
```

Когда стенд готов, API вернёт `{"status":"ready"}`. Swagger UI доступен на [localhost:8089](http://localhost:8089), Kafka UI — на [localhost:8088](http://localhost:8088). Для запросов истории и статусов используйте `API_TOKEN` из `.env`. В стандартном локальном стенде это `dev-token`.

## 2. Подключить Android

Откройте каталог `mobile-dashboard` в Android Studio и запустите эмулятор через **Device Manager**. В терминале с `adb` из Android SDK Platform-Tools проверьте, что эмулятор появился в списке, и пробросьте порт API.

```bash
adb devices
adb reverse tcp:8080 tcp:8080
```

Если подключено несколько устройств, добавьте `-s <серийный-номер>` после `adb`, используя значение из `adb devices`. В `mobile-dashboard/local.properties` сохраните строку `sdk.dir`, которую создала Android Studio, и добавьте:

```properties
payment.api.url=http://127.0.0.1:8080/
payment.api.token=dev-token
payment.demo=false
```

Выберите эмулятор и нажмите **Run app** в Android Studio. Из командной строки на macOS или Linux укажите JDK в `JAVA_HOME` и выполните из `mobile-dashboard`:

```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.posterm.mobiledashboard/.ui.MainActivity
```

Дождитесь загрузки истории и оставьте приложение открытым. На пустом стенде появится пустой список. Адрес и токен встраиваются в debug APK, поэтому после изменения `local.properties` пересоберите приложение и установите его снова. Вместо проброса стандартный Android Emulator может обращаться к хосту по `http://10.0.2.2:8080/`. Для телефона в локальной сети укажите IP компьютера со стендом и порт `8080`.

## 3. Отправить платёж с терминала

В первом терминале откройте каталог `term-emulator` и запустите воркер. Он отправляет операции из SQLite в Kafka и сохраняет финальные решения. Оставьте его запущенным.

```bash
go run ./cmd/terminal -terminal-id term-demo -db .terminal/demo.db -brokers localhost:9094 run
```

Во втором терминале откройте тот же каталог и выберите способ ввода. Оба способа сохраняют платёж в ту же SQLite-очередь, откуда его забирает воркер `run`.

### Виртуальные кнопки

```bash
go run ./cmd/terminal -terminal-id term-demo -db .terminal/demo.db \
  -gpio-chip console -gpio-step 5000001 gpio
```

Введите `+`, затем `ok`, каждый раз нажимая Enter. В строке `Last` появится платёж на 50 000,01 ₽, дождитесь `success`. Сумма остаётся выбранной. Введите `+` и `ok` ещё раз. Платёж на 100 000,02 ₽ должен получить `failed LIMIT_EXCEEDED`. Кнопка `-` уменьшает сумму на шаг, `q` закрывает виртуальную панель.

### Ввод суммы напрямую

Команда `submit` позволяет сразу ввести точную сумму. Введите `150.50` и подтвердите через `y`.

```bash
go run ./cmd/terminal -terminal-id term-demo -db .terminal/demo.db submit
```

Ожидаемый итог — `success`. Повторите команду с суммой `100000.01`, чтобы при стандартном лимите получить `failed LIMIT_EXCEEDED`.

## 4. Сверить результат

На терминале команда `list` показывает сохранённые платежи. Найдите у каждой операции поле `result`, появляющееся после ответа процессора.

```bash
go run ./cmd/terminal -terminal-id term-demo -db .terminal/demo.db list
```

В Android обе операции должны появиться в открытой истории без ручного обновления благодаря SSE. Сверьте `transaction_id` и финальные статусы со списком терминала. Тот же платёж можно открыть через REST, подставив UUID и токен своего стенда.

```bash
TX_ID='вставьте-transaction_id'
curl -fsS -H 'Authorization: Bearer dev-token' \
  "http://localhost:8080/v1/transactions/$TX_ID"
```

Если Android показывает ошибку подключения, проверьте `/readyz`, совпадение токена и вывод `adb reverse --list`. После перезапуска эмулятора заново выполните проброс порта. Если на терминале заполнено только поле `sent_at`, проверьте `docker compose logs payment-processor` из `infra`. Поле `sent_at` означает подтверждение Kafka, а итоговый статус находится в `result`.

## Терминал на Raspberry Pi или в QEMU

Kafka сообщает терминалу адрес для последующих подключений. Укажите в `infra/.env` значение `KAFKA_EXTERNAL_HOST`, которое доступно устройству, и выполните `docker compose up -d` из `infra`.

| Где запущен терминал | `KAFKA_EXTERNAL_HOST` | Флаг `-brokers` терминала |
|---|---|---|
| На том же компьютере, что и Compose | `localhost` | `localhost:9094` |
| В Raspberry Pi OS под QEMU с пользовательской сетью | `10.0.2.2` | `10.0.2.2:9094` |
| На Raspberry Pi в той же локальной сети | IP компьютера со стендом | `<IP компьютера>:9094` |

Соберите ARM64-бинарник и запустите воркер с адресом из таблицы. Ниже пример для QEMU. Сборка, загрузка гостевой системы и копирование бинарника описаны в [инструкции терминала для Pi и QEMU](https://github.com/pos-term/term-emulator#проверка-платежа-в-raspberry-pi-os-под-qemu).

```bash
BROKER=10.0.2.2:9094
./terminal -terminal-id term-demo -db .terminal/demo.db -brokers "$BROKER" run
```

Для физических кнопок на Raspberry Pi 4 используйте [схему подключения и параметры GPIO](https://github.com/pos-term/term-emulator#проверка-gpio-линий-в-госте). Определите имя контроллера через `gpiodetect` и запустите панель во второй консоли. В примере контроллер называется `gpiochip0`.

```bash
./terminal -terminal-id term-demo -db .terminal/demo.db \
  -gpio-chip gpiochip0 -gpio-step 5000001 gpio
```

Нажмите **+**, затем **OK**. Повторите для второго платежа и сверяйте статусы в консоли терминала и Android. В QEMU можно использовать `-gpio-chip console` для виртуальных кнопок или [`gpio-mockup`](https://github.com/pos-term/term-emulator#проверка-gpio-линий-в-госте) для проверки GPIO-линий. Android подключается к HTTP API процессора по адресу из шага 2.

## Остановка

Остановите воркер терминала через **Ctrl+C**. В каталоге `infra` выполните `docker compose down`. Данные Kafka и PostgreSQL сохранятся в именованных томах, очередь терминала — в его SQLite-файле.
