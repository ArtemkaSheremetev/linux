# dm-racewarn

`dm-racewarn` — это target для Linux device-mapper, который обнаруживает
пересекающиеся незавершённые запросы чтения и записи к блочному устройству и
выводит предупреждения о гонках.

Решение реализовано на базе Linux kernel `6.8` (тэг `6.8`) 
- Ссылка: https://github.com/torvalds/linux/tree/v6.8

Данная ветка `dm-racewarn-tree` содержит реализацию `dm-racewarn`,
в которой для хранения и поиска пересекающихся диапазонов
используется `interval_tree`.

Исходники ядра можно загрузить вот так:

```bash
git clone --depth 1 --branch v6.8 https://github.com/torvalds/linux.git
```

## Состав решения

- `drivers/md/dm-racewarn.c` — реализация target'а
- `drivers/md/Kconfig` — добавление опции `CONFIG_DM_RACEWARN`
- `drivers/md/Makefile` — подключение target'а к сборке

## Сборка

Сначала нужно включить поддержку device-mapper и нового target'а:

```bash
make menuconfig
```

Необходимо включить:

- `BLK_DEV_DM`
- `DM_RACEWARN`

После этого можно собрать модуль:

```bash
make -j"$(nproc)" M=drivers/md
```

После сборки модуль будет находиться здесь:

```bash
drivers/md/dm-racewarn.ko
```

## Загрузка модуля

Сначала загружается базовый модуль device-mapper и затем сам target:

```bash
sudo modprobe dm-mod
sudo insmod drivers/md/dm-racewarn.ko
```

Проверить, что target зарегистрирован:

```bash
dmsetup targets | grep racewarn
```

## Использование

Создание виртуального устройства поверх существующего backend-устройства:

```bash
SIZE=2097152
DEV=/dev/mapper/bar
echo "0 $SIZE racewarn $DEV" | sudo dmsetup create my0
```

Если требуется смещение на backend-устройстве:

```bash
echo "0 $SIZE racewarn $DEV 0" | sudo dmsetup create my0
```

После этого устройство будет доступно по пути:

```bash
/dev/mapper/my0
```

## Правила обнаружения гонок

Target сообщает о нарушениях следующего контракта:

- если запись блока `X` ещё не завершена, никакая другая операция для `X`
  не должна быть отправлена на устройство
- если чтение блока `X` ещё не завершено, запись блока `X`
  не должна быть отправлена на устройство

Текущая реализация отслеживает запросы `REQ_OP_READ` и `REQ_OP_WRITE`

## Тестирование

Пример, который должен вызвать предупреждение:

```bash
dd oflag=direct if=/dev/urandom of=/dev/mapper/my0 bs=32k count=1 seek=4 &
dd oflag=direct if=/dev/urandom of=/dev/mapper/my0 bs=8k count=1 seek=17
```

Первый запрос записывает диапазон секторов `[256, 320)`
Второй запрос записывает диапазон `[272, 288)`
Эти диапазоны пересекаются, поэтому если первый запрос ещё не завершён, target
должен вывести предупреждение о гонке

Проверить сообщения ядра:

```bash
dmesg | tail
```

Также можно посмотреть статус target'a:

```bash
sudo dmsetup status my0
```

В статусе отображается накопленное количество обнаруженных гонок

## Bash-скрипт для тестирования

Для упрощения проверки добавлен bash-скрипт:

- `tests/test-racewarn.sh`

Что делает этот скрипт:

- загружает `dm-mod` и `dm-racewarn.ko`
- создаёт временный файл `/tmp/racewarn.img`
- привязывает этот файл к `loop`-устройству
- создаёт виртуальное устройство `my0` через `dmsetup`
- запускает два пересекающихся запроса записи
- показывает `dmsetup status my0`
- показывает последние сообщения ядра через `dmesg`
- удаляет созданное устройство и временный backend

Как запустить:

```bash
chmod +x tests/test-racewarn.sh
sudo ./tests/test-racewarn.sh
```

## Очистка

Удаление виртуального устройства и выгрузка модуля:

```bash
sudo dmsetup remove my0
sudo rmmod dm_racewarn
```
## На что опирался при выполнении задания

- Разобрался с фреймворком `device-mapper` и его моделью работы.
- Выяснил что `LVM` использует `device-mapper` как низкоуровневый механизм отображения блочных устройств.
- Разобрался что `device-mapper` использует управляющее устройство
  `/dev/mapper/control` для взаимодействия с userspace.
- Понял, что команды управления передаются из userspace в kernel через
  системный вызов `ioctl()`.
- Посмотрел, как устроены стандартные target'ы `dm-zero` и `dm-linear`
  в каталоге `drivers/md/`.
- Основным ориентиром по интерфейсу был
  `include/linux/device-mapper.h`, потому что именно там описаны:
  - Структуры `device-mapper`
  - Интерфейсы target'а
  - Описание `struct target_type`
  - Выданный интерфейс для регистрации target'а и работы с backend-устройством
- Изучил имеющуюся в Linux структуру данных interval_tree и использовал её для ускорения поиска пересечений диапазонов активных I/O.
- Использовал `spinlock` для синхронизации чтения из линкед листа
