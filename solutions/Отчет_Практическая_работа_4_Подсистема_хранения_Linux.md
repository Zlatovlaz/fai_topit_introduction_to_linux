<div align="center">

**Министерство науки и высшего образования Российской Федерации**

**Национальный исследовательский университет ИТМО**

<br><br><br>

# ОТЧЁТ

## по практической работе № 4

### «Подсистема хранения Linux: диски, файловые системы, LVM»

<br><br><br>

</div>

<div align="left">

**Выполнил:** [Иващенко Егор Олегович]  
**Группа:** [TIP 1.1]  

**Проверил:** [Береснев Артем Дмитриевич]

</div>

<br><br><br>

<div align="center">

Санкт-Петербург  
2026

</div>

---

# Цель работы

Освоить подсистему хранения Linux: блочные устройства, разделы, файловые системы, монтирование и автомонтирование, логические тома LVM (линейные, чередующиеся, зеркальные), снапшоты и восстановление после отказа диска. Развить навыки Bash, доработав скрипт инвентаризации так, чтобы он описывал дисковую подсистему системы.

# Ход работы

## Часть 1. Подключение диска и монтирование файловой системы


1. Обязательно сделайте снимок состояния виртуальной машины.
2. Выключите ВМ. В свойствах ВМ подключите новый диск объёмом 2 ГБ и запустите ВМ.
3. Определите имя нового диска (lsblk). Для диска выведите объём, размер сектора и количество секторов (lsblk, blockdev --getss, blockdev --getsz). Сохраните вывод для отчёта.
4. Утилитой fdisk создайте на новом диске таблицу GPT и один раздел объёмом 1 ГБ. Проверьте результат в lsblk и fdisk -l.
5. Создайте на разделе файловую систему ext4 (mkfs.ext4). Определите её UUID (blkid).
6. Создайте каталог /mnt/disk1 и смонтируйте в него новую ФС.
7. Скопируйте на новый диск любой файл и убедитесь, что он доступен.
8. Выведите свободное место на всех смонтированных ФС (df -h) и сохраните вывод для отчёта.
![alt text](lsblk.png)
![alt text](<blockdev commands.png>)
![alt text](<df -h.png>)

## Часть 2. Получение информации и изменение параметров файловой системы

1. Определите, на каком устройстве находится корневая ФС (findmnt -no SOURCE /).
2. Утилитой tune2fs -l для этого устройства определите и сохраните: магическое число ФС; состояние ФС (filesystem state); число inode; число блоков; число блоков, зарезервированных для суперпользователя; число свободных блоков; число свободных inode; время последней записи; число монтирований с последней проверки.
3. Утилитой df выведите информацию об inode и свободном месте для корневого раздела.
4. Для ФС на новом разделе (/mnt/disk1) выведите долю резервируемых блоков, затем утилитой tune2fs -m измените её на 1 %. Убедитесь, что число зарезервированных блоков изменилось (сохраните вывод до и после).
![alt text](<Снимок экрана 2026-12-23 094246.png>)
![alt text](<выделенное под рута место.png>)


## Часть 3. Изменение размера раздела и файловой системы
1. Размонтируйте ФС нового диска (umount). Запишите размер раздела и ФС (fdisk -l, df).
2. Утилитой fdisk сделайте так, чтобы раздел занимал весь диск. Для этого удалите раздел и создайте заново с тем же начальным сектором и до конца диска; на вопрос об удалении сигнатуры ФС ответьте «нет» (N). Сравните данные о разделе до и после.
3. Проверьте ФС (e2fsck -f) и узнайте доступный размер.
4. Увеличьте ФС до максимально доступного размера (resize2fs).
5. Смонтируйте ФС заново и убедитесь, что скопированный в Части 1 файл цел, а размер ФС вырос.
![alt text](image.png)
![alt text](<fdisk -l до.png>)

## Часть 4. Логические тома LVM

В этой части создаются три группы томов с разными типами отображения:

| Диски | Группа томов (VG) | Логический том (LV) | Тип | Точка монтирования |
|---|---|---|---|---|
| d1, d2 | `gr01` | `lv_linear` (3 ГБ, затем 4 ГБ) | Линейный | `/mnt/vol1` |
| d3, d4 | `gr02` | `lv_stripe` | Чередующийся | `/mnt/vol2` |
| d5, d6 | `gr03` | `lv_mirror` (1 ГБ) | Зеркальный | `/mnt/vol3` |
| d7 | `gr01` | Расширение `lv_linear` | — | `/mnt/vol1` |

1. Установите пакет lvm2 (apt). Отредактируйте свойства ВМ: добавьте 7 дисков по 2 ГБ (динамические) и назовите их d1…d7. Запустите ВМ и определите имена новых дисков (lsblk).
2. Создайте на каждом из дисков d1–d7 раздел на 100 % места с типом Linux LVM.
3. Инициализируйте разделы как физические тома (pvcreate). Проверьте pvs.
4. Группа gr01: создайте VG из разделов d1 и d2, затем линейный том lv_linear объёмом 3 ГБ. Определите размер физического экстента (vgdisplay). Создайте ФС ext4 на весь том, смонтируйте в /mnt/vol1.
5. Группа gr02: создайте VG из d3 и d4 и чередующийся том lv_stripe на всё свободное место (-i 2 -I 64). Создайте ФС ext4, смонтируйте в /mnt/vol2.
6. Группа gr03: создайте VG из d5 и d6 и зеркальный том lv_mirror объёмом 1 ГБ (--type raid1 -m 1). Дождитесь синхронизации (lvs -a -o name,copy_percent,devices). Создайте ФС ext4, смонтируйте в /mnt/vol3.
7. Для каждого тома получите и сохраните: lsblk, vgs/vgdisplay, lvs/lvdisplay, df -hT.
8. Расширение тома: добавьте d7 (раздел с PV) в VG gr01 и увеличьте lv_linear на 1 ГБ вместе с файловой системой одной командой (lvextend -r). Не размонтируйте том. Сохраните вывод lsblk, lvs, df -h до и после.
9. Запишите в файл на /mnt/vol1 несколько строк, он понадобится в Части 6.

![alt text](<lsblk после монтирования.png>)
![alt text](<все vg.png>)
![alt text](<все lv.png>)
![alt text](<df -hT.png>)
## Часть 5. Автоматическое монтирование
Часть 5. Автоматическое монтирование
Отредактируйте /etc/fstab так, чтобы ФС на lv_linear, lv_stripe и lv_mirror монтировались при старте в /mnt/vol1, /mnt/vol2, /mnt/vol3. Используйте UUID или пути /dev/mapper, добавьте опцию nofail.
Проверьте запись без перезагрузки: umount всех трёх ФС, затем mount -a и findmnt --verify.
Перезагрузите ВМ и убедитесь, что тома смонтированы (findmnt, df -h). Сохраните содержимое fstab.
![alt text](<автозапуск монтирования.png>)
![alt text](findmnt.png)

## Часть 6. Отказоустойчивость и снапшоты

Сценарий А. Авария диска в зеркале

1. Создайте файл с любым текстом на зеркальном томе /mnt/vol3.
2. Сделайте снимок состояния ВМ.
3. Выключите ВМ. Удалите из ВМ диск d6 (один из дисков зеркала) и добавьте новый диск d8 такого же размера.
4. Запустите ВМ. Убедитесь, что том lv_mirror не смонтирован (благодаря nofail система загрузилась).
5. Найдите сообщения об ошибках (journalctl -b | grep gr03; dmesg).
6. Диагностируйте проблему (pvs, vgs, lvs -a -o+devices): найдите отсутствующий PV.
7. Активируйте том в аварийном режиме (vgchange -ay --activationmode degraded gr03), смонтируйте его и убедитесь, что данные сохранились.
8. Создайте на d8 раздел и PV, добавьте его в gr03 (vgextend), восстановите зеркало (lvconvert --repair gr03/lv_mirror), удалите потерянный PV из VG (vgreduce --removemissing gr03).
9. Убедитесь, что том снова избыточен: все копии синхронизированы (lvs -a -o name,copy_percent,devices). Сохраните последовательность команд.

![alt text](<part A 1.png>)
![alt text](<part A 2.png>)
![alt text](<part A 3.png>)
![alt text](<part A 4.png>)

Сценарий Б. Резервная копия активно изменяемых данных

1. Откройте вторую консоль и запустите непрерывную запись времени в файл на lv_linear раз в три секунды, например: while true; do date >> /mnt/vol1/live.txt; sleep 3; done. Убедитесь, что файл пополняется (tail -f).
2. Создайте снапшот тома lv_linear размером 1 ГБ (lvcreate -s -n snap1 …). Убедитесь, что в VG хватает свободного места.
3. Смонтируйте снапшот только для чтения в каталог /mnt/snap.
4. Остановите запись (Ctrl+C во второй консоли) и сравните файл из снапшота с файлом на исходном томе (wc -l, diff).
5. Отмонтируйте и удалите снапшот (lvremove). Сохраните команды.

![alt text](<part B 1.png>)
![alt text](<part B 2.png>)
![alt text](<part B 3.png>)
![alt text](<part B 4.png>)



## Часть 7. Описание дисковой подсистемы в скрипте инвентаризации

Скопировать `script_passport_v3.sh` в `script_passport_v4.sh` и расширить его, сохранив архитектурное разделение на сбор сырых данных во временные файлы, формирование отчёта и логирование. Продолжить использовать функции `check_privileges`, `check_tool`, `write_section`, `log_run`, `usage`, `die`, `cleanup`. Отчёт по умолчанию — `PASSPORT/inventory.txt`, имя файла задаётся параметром. В логе указывать версию формата отчёта `v4`.

Добавить в отчёт пять разделов:

1. **Диски:** имя, объём, размер сектора, количество секторов, модель (если доступна). Источники: `lsblk -dn` с `-e7`, `blockdev --getss`, `blockdev --getsz`.
2. **Разделы:** имя, родительский диск, размер, тип таблицы разделов, PARTUUID. Источники: `lsblk`, `blkid`.
3. **Файловые системы:** устройство, тип, UUID, метка, размер, занятое место, процент использования. Источники: `lsblk -f`, `blkid`, `df -hT`.
4. **Точки монтирования:** источник, точка монтирования, тип, опции; сверка с `/etc/fstab` и отметка несмонтированных записей. Источник: `findmnt`.
5. **LVM:** таблицы PV, VG, LV с `-o` и разделителями; тип отображения и устройства каждого LV через `lvs -a -o+devices`. При отсутствии LVM, утилит или данных выводить `LVM не используется`.
```
#!/bin/bash

REPORT="PASSPORT/inventory.txt"
LOG="PASSPORT/log_v3/report.log"
TMP=""

die() {
    echo "Ошибка: $*" >&2
    exit 1
}

usage() {
    echo "Использование: $0 [-h] [файл_отчёта]"
    echo "По умолчанию: PASSPORT/inventory.txt"
}

cleanup() {
    if [ -n "$TMP" ] && [ -d "$TMP" ]; then
        rm -rf "$TMP"
    fi
}

check_privileges() {
    if [ "$EUID" -eq 0 ]; then
        PRIVILEGES="root"
        return 0
    fi

    if id -nG "$USER" 2>/dev/null | tr ' ' '\n' | grep -qx sudo; then
        if sudo -v; then
            PRIVILEGES="пользователь $USER с sudo"
            return 0
        fi
    fi

    die "запустите скрипт от root или пользователя с рабочим sudo"
}

check_tool() {
    local tool="$1"
    local package="$2"

    if ! command -v "$tool" >/dev/null 2>&1; then
        echo "Не найдена утилита $tool. Установите пакет: $package" >&2
        return 1
    fi
    return 0
}

as_root() {
    if [ "$EUID" -eq 0 ]; then
        "$@"
    else
        sudo "$@"
    fi
}

write_section() {
    local title="$1"
    local file="$2"

    {
        echo
        echo "=== $title ==="
        if [ -s "$file" ]; then
            cat "$file"
        else
            echo "Нет данных"
        fi
    } >> "$REPORT"
}
log_run() {
    mkdir -p "$(dirname "$LOG")"
    echo "Скрипт запущен: $(date '+%Y-%m-%d %H:%M:%S'); формат отчёта: v3" >> "$LOG"
}

get_last_login() {
    local username="$1"
    local result=""

    if command -v lastlog2 >/dev/null 2>&1; then
        result=$(as_root lastlog2 -u "$username" 2>/dev/null | tail -n 1)
    elif command -v lslogins >/dev/null 2>&1; then
        result=$(as_root lslogins -u -o LAST-LOGIN "$username" 2>/dev/null | tail -n 1)
    fi

    if [ -z "$result" ] || echo "$result" | grep -qiE 'never|unknown|нет данных'; then
        echo "Нет данных"
    else
        echo "$result"
    fi
}

get_password_date() {
    local username="$1"
    local result=""

    result=$(as_root chage -l "$username" 2>/dev/null |
        grep -i "Последнее изменение пароля" | sed 's/^[^:]*: *//')

    if [ -z "$result" ]; then
        echo "Нет данных"
    else
        echo "$result"
    fi
}

collect_users() {
    local output="$1"
    local username uid groups last_login password_date

    while IFS=: read -r username _ uid _ _ _ _; do
        if [ "$uid" -ge 1000 ] || [ "$uid" -eq 0 ]; then
            groups=$(id -nG "$username" 2>/dev/null)
            last_login=$(get_last_login "$username")
            password_date=$(get_password_date "$username")

            {
                echo "Пользователь: $username"
                echo "UID: $uid"
                echo "Группы: ${groups:-Нет данных}"
                echo "Последний вход: $last_login"
                echo "Последняя смена пароля: $password_date"
                echo
            } >> "$output"
        fi
    done < <(getent passwd)
}

collect_sshd() {
    local output="$1"
    local effective config_files parameter value found

    if ! check_tool sshd openssh-server; then
        echo "sshd не установлен" > "$output"
        return
    fi

    effective=$(as_root sshd -T 2>/dev/null)
    if [ -z "$effective" ]; then
        echo "Не удалось получить эффективную конфигурацию sshd" > "$output"
        return
    fi

    config_files=(/etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf)

    for parameter in permitrootlogin port logingracetime maxauthtries passwordauthentication pubkeyauthentication; do
        value=$(echo "$effective" | awk -v p="$parameter" '$1 == p {$1=""; sub(/^ /,""); print; exit}')
        found=$(grep -Ehi "^[[:space:]]*${parameter}[[:space:]]+" "${config_files[@]}" 2>/dev/null | head -n 1)

        if [ -n "$found" ]; then
            echo "$parameter: $value (явно указан в конфигурации: $found)" >> "$output"
        else
            echo "$parameter: $value (явное указание не найдено; вероятно, значение по умолчанию)" >> "$output"
        fi
    done
}

collect_top_processes() {
    ps -eo pid,ppid,user,%mem,comm --sort=-%mem | head -n 6
}

collect_suspicious() {
    local output="$1"

    echo "Пользователи с пустым полем пароля в /etc/shadow:" > "$output"
    as_root awk -F: '$2 == "" {print $1}' /etc/shadow >> "$output"

    echo >> "$output"
    echo "Пользователи с UID 0, кроме root:" >> "$output"
    getent passwd | awk -F: '$3 == 0 && $1 != "root" {print $1}' >> "$output"
}

collect_suid() {
    local output="$1"

    echo "Файлы с SUID в /usr/bin и /usr/sbin:" > "$output"
    find /usr/bin /usr/sbin -type f -perm -4000 -printf '%m %u:%g %p\n' 2>/dev/null >> "$output"
}

collect_disks() {
    local output="$1"
    local disk

    : > "$output"

    while IFS= read -r disk; do
        {
            echo "Диск: $disk"
            echo "Объём: $(lsblk -dn -e7 -o SIZE "$disk" 2>/dev/null)"
            echo "Размер сектора: $(as_root blockdev --getss "$disk" 2>/dev/null)"
            echo "Количество секторов: $(as_root blockdev --getsz "$disk" 2>/dev/null)"
            echo "Модель: $(lsblk -dn -e7 -o MODEL "$disk" 2>/dev/null)"
            echo
        } >> "$output"
    done < <(lsblk -dn -e7 -o NAME,TYPE | awk '$2 == "disk" {print "/dev/" $1}')
}

collect_partitions() {
    local output="$1"
    local partition
    local parent
    local size
    local pttype
    local partuuid

    : > "$output"

    while IFS= read -r partition; do
        read -r parent size pttype < <(
            lsblk -dn -o PKNAME,SIZE,PTTYPE "$partition" 2>/dev/null
        )

        partuuid=$(as_root blkid -s PARTUUID -o value "$partition" 2>/dev/null)

        {
            echo "Раздел: $partition"
            echo "Родительский диск: /dev/$parent"
            echo "Размер: $size"
            echo "Тип таблицы разделов: $pttype"
            echo "PARTUUID: $partuuid"
            echo
        } >> "$output"

    done < <(
        lsblk -rpn -o NAME,TYPE | awk '$2 == "part" {print $1}'
    )
}

collect_filesystems() {
    local output="$1"
    local device
    local fstype
    local uuid
    local label
    local df_info

    : > "$output"

    while IFS= read -r device; do
        fstype=$(as_root blkid -s TYPE -o value "$device" 2>/dev/null)
        uuid=$(as_root blkid -s UUID -o value "$device" 2>/dev/null)
        label=$(as_root blkid -s LABEL -o value "$device" 2>/dev/null)

        df_info=$(df -hT --output=size,used,pcent "$device" 2>/dev/null | awk 'NR == 2 {print $1 "|" $2 "|" $3}')

        {
            echo "Устройство: $device"
            echo "Тип ФС: $fstype"
            echo "UUID: $uuid"
            echo "Метка: $label"

            if [[ -n "$df_info" ]]; then
                IFS='|' read -r size used percent <<< "$df_info"
                echo "Размер: $size"
                echo "Занято: $used"
                echo "Использование: $percent"
            else
                echo "Размер: нет данных (ФС не смонтирована)"
                echo "Занято: нет данных"
                echo "Использование: нет данных"
            fi

            echo
        } >> "$output"

    done < <(
        lsblk -rpn -o NAME,FSTYPE | awk '$2 != "" {print $1}'
    )
}

collect_mounts() {
    local output="$1"
    local source
    local target
    local fstype
    local options
    local mounted

    : > "$output"

    echo "--- Смонтированные дисковые файловые системы ---" >> "$output"

    as_root findmnt -rn -o SOURCE,TARGET,FSTYPE,OPTIONS 2>/dev/null |
        awk '$1 ~ /^\/dev\// {print}' >> "$output"

    echo >> "$output"
    echo "--- Проверка записей /etc/fstab ---" >> "$output"

    while IFS='|' read -r source target fstype options; do
        mounted=$(findmnt -rn -M "$target" -o SOURCE,TARGET,FSTYPE,OPTIONS 2>/dev/null)

        if [[ -n "$mounted" ]]; then
            echo "Смонтировано: $source -> $target ($fstype)" >> "$output"
        else
            echo "НЕТ СМОНТИРОВАННОЙ ФС: $source -> $target ($fstype)" >> "$output"
        fi

    done < <(
        awk '
            /^[[:space:]]*#/ {next}
            NF >= 4 && ($1 ~ /^\/dev\// || $1 ~ /^(UUID|LABEL|PARTUUID)=/) {
                print $1 "|" $2 "|" $3 "|" $4
            }
        ' /etc/fstab
    )
}

collect_lvm() {
    local output="$1"
    local pv_data
    local vg_data
    local lv_data
    local lv_devices

    : > "$output"

    if ! command -v pvs >/dev/null 2>&1 ||
       ! command -v vgs >/dev/null 2>&1 ||
       ! command -v lvs >/dev/null 2>&1; then
        echo "LVM не используется" > "$output"
        return
    fi

    pv_data=$(as_root pvs --noheadings --separator '|' \
        -o pv_name,vg_name,pv_size,pv_free 2>/dev/null)

    vg_data=$(as_root vgs --noheadings --separator '|' \
        -o vg_name,pv_count,lv_count,vg_size,vg_free 2>/dev/null)

    lv_data=$(as_root lvs --noheadings --separator '|' \
        -o lv_name,vg_name,lv_size,segtype 2>/dev/null)

    lv_devices=$(as_root lvs -a --noheadings --separator '|' \
        -o+devices 2>/dev/null)

    if [[ -z "$pv_data" && -z "$vg_data" && -z "$lv_data" ]]; then
        echo "LVM не используется" > "$output"
        return
    fi

    {
        echo "--- Физические тома (PV) ---"
        echo "$pv_data"

        echo
        echo "--- Группы томов (VG) ---"
        echo "$vg_data"

        echo
        echo "--- Логические тома (LV) ---"
        echo "$lv_data"

        echo
        echo "--- Логические тома и используемые устройства (lvs -a -o+devices) ---"
        echo "$lv_devices"
    } > "$output"
}

while getopts ":h" option; do
    case "$option" in
        h)
            usage
            exit 0
            ;;
        \?)
            usage
            exit 1
            ;;
    esac
done
shift $((OPTIND - 1))

if [ "$#" -gt 1 ]; then
    usage
    exit 1
fi

if [ "$#" -eq 1 ]; then
    REPORT="$1"
fi

check_privileges

mkdir -p "$(dirname "$REPORT")" "$(dirname "$LOG")" || die "не удалось создать каталоги"
TMP=$(mktemp -d) || die "не удалось создать временный каталог"
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

check_tool free procps
check_tool lscpu util-linux
check_tool lspci pciutils

free -h > "$TMP/memory.tmp" 2>/dev/null
lscpu > "$TMP/lscpu.tmp" 2>/dev/null
if command -v lspci >/dev/null 2>&1; then
    lspci > "$TMP/lspci.tmp" 2>/dev/null
else
    : > "$TMP/lspci.tmp"
fi

name_os=$(grep '^PRETTY_NAME=' /etc/os-release | cut -d'=' -f2 | tr -d '"')
version_os=$(grep '^VERSION=' /etc/os-release | cut -d'=' -f2 | tr -d '"')
cpu_model=$(grep 'Model name:' "$TMP/lscpu.tmp" | head -n 1 | cut -d':' -f2 | sed 's/^ *//')

freq=$(grep -E 'CPU max MHz:|CPU MHz:' "$TMP/lscpu.tmp" | head -n 1 | cut -d':' -f2 | sed 's/^ *//')
if [ -z "$freq" ]; then
    freq=$(grep 'MHz' /proc/cpuinfo | head -n 1 | awk -F': ' '{print $2}')
fi
if [ -z "$freq" ]; then
    freq="недоступно (виртуальная машина)"
fi

cores=$(nproc 2>/dev/null || echo "Недоступно")
mem=$(grep '^Mem:' "$TMP/memory.tmp" | awk '{print $2}')

grep 'cache:' "$TMP/lscpu.tmp" > "$TMP/cache.tmp"

{
    echo "=== ИНФОРМАЦИЯ О ХОСТЕ ==="
    date
    hostname
    echo
    echo "=== ИНФОРМАЦИЯ О ПОЛЬЗОВАТЕЛЕ ==="
    whoami
    who
    echo
    echo "=== ПРАВА ЗАПУСКА ==="
    echo "$PRIVILEGES"
} > "$TMP/host.tmp"

if check_tool dmidecode dmidecode >/dev/null 2>&1; then
    as_root dmidecode -t baseboard > "$TMP/baseboard.tmp" 2>/dev/null
    as_root dmidecode -t bios > "$TMP/bios.tmp" 2>/dev/null
    product=$(grep 'Product Name:' "$TMP/baseboard.tmp" | head -n 1 | cut -d':' -f2 | sed 's/^ *//')
    bios_ver=$(grep 'Version:' "$TMP/bios.tmp" | head -n 1 | cut -d':' -f2 | sed 's/^ *//')
    bios_date=$(grep 'Release Date:' "$TMP/bios.tmp" | head -n 1 | cut -d':' -f2 | sed 's/^ *//')
else
    product="Недоступно"
    bios_ver="Недоступно"
    bios_date="Недоступно"
fi

{
    echo "Имя ядра: $(uname -s)"
    echo "Версия ядра: $(uname -r)"
    echo "Архитектура ядра: $(uname -m)"
} > "$TMP/core.tmp"

{
    echo "Название ОС: $name_os"
    echo "Версия ОС: $version_os"
} > "$TMP/os.tmp"

{
    echo "Модель процессора: ${cpu_model:-Недоступно}"
    echo "Частота процессора: $freq"
    echo "Количество логических ядер: $cores"
    echo "Кэш процессора:"
    cat "$TMP/cache.tmp"
} > "$TMP/cpu.tmp"

{
    echo "Вся память: ${mem:-Недоступно}"
} > "$TMP/memory_report.tmp"

echo "Название модели: ${product:-Недоступно}" > "$TMP/baseboard_report.tmp"
{
    echo "Версия BIOS: ${bios_ver:-Недоступно}"
    echo "Дата выпуска BIOS: ${bios_date:-Недоступно}"
} > "$TMP/bios_report.tmp"

cat "$TMP/lspci.tmp" > "$TMP/devices.tmp"

collect_users "$TMP/users.tmp"
collect_sshd "$TMP/sshd.tmp"
collect_top_processes > "$TMP/top.tmp"
collect_suspicious "$TMP/suspicious.tmp"
collect_suid "$TMP/suid.tmp"
collect_users "$TMP/users.tmp"
collect_sshd "$TMP/sshd.tmp"
collect_top_processes > "$TMP/top.tmp"
collect_suspicious "$TMP/suspicious.tmp"
collect_suid "$TMP/suid.tmp"
collect_disks "$TMP/disks.txt"
collect_partitions "$TMP/partitions.txt"
collect_filesystems "$TMP/filesystems.txt"
collect_mounts "$TMP/mounts.txt"
collect_lvm "$TMP/lvm.txt"

{
    echo "Отчёт об инвентаризации системы"
    echo "Дата формирования: $(date)"
    echo "Версия формата: v3"
    echo "Скрипт запущен с правами: $PRIVILEGES"
} > "$REPORT"

write_section "ИНФОРМАЦИЯ О ХОСТЕ И ПОЛЬЗОВАТЕЛЕ" "$TMP/host.tmp"
write_section "ИНФОРМАЦИЯ О ЯДРЕ" "$TMP/core.tmp"
write_section "ИНФОРМАЦИЯ ОБ ОС" "$TMP/os.tmp"
write_section "ИНФОРМАЦИЯ О ПРОЦЕССОРЕ" "$TMP/cpu.tmp"
write_section "ОБЪЁМ ФИЗИЧЕСКОЙ ПАМЯТИ" "$TMP/memory_report.tmp"
write_section "ИНФОРМАЦИЯ О МАТЕРИНСКОЙ ПЛАТЕ" "$TMP/baseboard_report.tmp"
write_section "ИНФОРМАЦИЯ О BIOS" "$TMP/bios_report.tmp"
write_section "ПОДКЛЮЧЁННЫЕ УСТРОЙСТВА" "$TMP/devices.tmp"
write_section "ПОЛЬЗОВАТЕЛИ" "$TMP/users.tmp"
write_section "ПАРАМЕТРЫ SSHD" "$TMP/sshd.tmp"
write_section "ТОП-5 ПРОЦЕССОВ ПО ПАМЯТИ" "$TMP/top.tmp"
write_section "ПОДОЗРИТЕЛЬНЫЕ УЧЁТНЫЕ ЗАПИСИ" "$TMP/suspicious.tmp"
write_section "ФАЙЛЫ С SUID" "$TMP/suid.tmp"
write_section "Физические диски" "$TMP/disks.txt"
write_section "Разделы дисков" "$TMP/partitions.txt"
write_section "Файловые системы" "$TMP/filesystems.txt"
write_section "Точки монтирования" "$TMP/mounts.txt"
write_section "LVM" "$TMP/lvm.txt"

log_run

echo "Отчёт сохранён: $REPORT"
echo "Лог сохранён: $LOG"
```
---

# Ответы на контрольные вопросы

## Вопрос 1. Что такое inode? Какие поля он содержит в ext4?

**Ответ:** inode (индексный дескриптор) — структура файловой системы, хранящая метаданные файла или каталога. В ext4 inode содержит тип объекта и права доступа, UID и GID владельца, размер, временные отметки (доступа, изменения содержимого, изменения метаданных и создания, если поддерживается), число жёстких ссылок, сведения о размещении данных, а также дополнительные атрибуты. Имя файла непосредственно в inode не хранится: имя находится в записи каталога, которая связывает имя с номером inode.

## Вопрос 2. Что такое блок в Части 2 и чем он отличается от сектора диска?

**Ответ:** блок в контексте `tune2fs` — единица размещения данных внутри файловой системы. В ext4 размер блока обычно равен 4096 байтам. Сектор — единица адресации блочного устройства на уровне диска; в нашей виртуальной машине логический сектор составлял 512 байт. Таким образом, один блок ext4 размером 4096 байт соответствует восьми секторам по 512 байт.

## Вопрос 3. Как был увеличен раздел в Части 3? Какие команды использовались и почему важен порядок?

**Ответ:** файловая система была сначала размонтирована. Затем с помощью `fdisk` раздел был удалён и создан заново с тем же начальным сектором, но с конечным сектором в конце диска. Сигнатуру файловой системы при этом сохраняли. После изменения таблицы разделов файловая система была проверена командой `e2fsck -f`, а затем расширена командой `resize2fs`. В конце файловая система была смонтирована повторно и проверен сохранённый файл. Порядок важен, потому что сначала увеличивается доступная разделу область диска, а уже затем файловая система расширяется в пределах этой области. Если изменить начальный сектор, прежние данные окажутся по неверным адресам.

## Вопрос 4. Почему в fstab лучше указывать UUID или имя LVM-тома, а не /dev/sdX? Для чего нужна nofail?

**Ответ:** имена `/dev/sdX` назначаются в порядке обнаружения устройств и могут измениться после добавления или переподключения дисков. UUID файловой системы и имя логического тома LVM устойчивее к таким изменениям, поэтому снижают риск монтирования не того устройства. Опция `nofail` позволяет системе продолжить загрузку, если необязательное устройство недоступно. В работе она позволила загрузить систему при отключённом диске зеркала, несмотря на недоступность `/mnt/vol3`.

## Вопрос 5. Чем различаются линейный, чередующийся и зеркальный тома? Что произойдёт при отказе одного диска?

**Ответ:**
- **Линейный (linear):** логические экстенты размещаются последовательно на физических томах; общий объём складывается. Если отказавший диск содержит часть данных тома, соответствующая часть тома становится недоступной, и целостность всего тома может быть нарушена.
- **Чередующийся (striped):** данные распределяются полосами между несколькими дисками. Это может повысить производительность, но отказ любого диска обычно делает весь том недоступным.
- **Зеркальный (RAID1):** одинаковые данные хранятся на двух копиях. При отказе одного диска том может продолжить работу на оставшейся копии; затем зеркало можно восстановить на новом диске.

## Вопрос 6. Можно ли расширить lv_stripe ещё одним диском с единственным разделом? Почему?

**Ответ:** напрямую добавить один диск к существующему двухполосному striped-томy нельзя, потому что для расширения такого тома требуется сохранить число полос. В нашей конфигурации `-i 2`, то есть две полосы. Для расширения нужно предоставить место на количестве PV, соответствующем числу полос, то есть добавить ещё два подходящих физических тома, а не один.

## Вопрос 7. Почему при расширении тома в Части 4 не потребовалось размонтировать ФС, а при изменении раздела в Части 3 потребовалось?

**Ответ:** LVM поддерживает расширение логического тома на лету, а ext4 поддерживает онлайн-увеличение. Поэтому команда `lvextend -r` смогла увеличить LV и файловую систему без размонтирования. Изменение таблицы разделов затрагивает геометрию блочного устройства и границы раздела; чтобы избежать конфликтов с активной файловой системой и обеспечить безопасное изменение её контейнера, в Части 3 ФС предварительно размонтировали.

## Вопрос 8. Почему снапшота размером 1 ГБ хватило для тома большего объёма? Что будет, если снапшот заполнится?

**Ответ:** классический снапшот LVM использует механизм copy-on-write и хранит не полную копию исходного тома, а блоки, которые изменились после момента создания снапшота. Поэтому размер области снапшота может быть значительно меньше исходного LV, если объём изменений невелик. Если область снапшота заполнится, он станет непригодным и перестанет обеспечивать корректный доступ к зафиксированному состоянию. Поэтому необходимо контролировать `Data%` и выделять размер с учётом ожидаемых изменений.

## Вопрос 9. Отличались ли файлы в снапшоте и оригинале в Части 6? Почему?

**Ответ:** да. В проверке было 17 строк в файле снапшота и 187 строк в исходном файле. Снапшот сохранил состояние файла на момент своего создания, а исходный файл продолжал пополняться новыми строками каждые три секунды. Поэтому `diff` показал строки, добавленные в оригинал после создания снапшота.

## Вопрос 10. Почему зеркало RAID1 не заменяет резервное копирование?

**Ответ:** зеркало поддерживает две копии одних и тех же данных и помогает пережить отказ одного диска. Однако оно синхронно повторяет изменения: случайное удаление файла, повреждение данных или ошибочная запись могут попасть на обе копии. Снапшоты и резервные копии решают другие задачи и позволяют вернуться к более раннему состоянию или восстановить данные независимо от текущего состояния зеркала.

## Вопрос 11. Как скрипт определяет, что в системе нет LVM? Как он ведёт себя без прав root?

**Ответ:** скрипт должен проверить наличие утилит LVM (`pvs`, `vgs`, `lvs`) и наличие данных, возвращаемых этими командами. Если утилиты отсутствуют или ни одна из команд не возвращает сведения о PV, VG и LV, в разделе отчёта должна быть строка `LVM не используется`, а не сообщение об аварийном завершении. Команды, которым требуются права root, должны выполняться через механизм повышения привилегий после проверки `check_privileges`. Если пользователь не имеет необходимых прав и не может использовать `sudo`, скрипт должен сообщить об отсутствии прав и завершиться с ненулевым кодом. Проверку трёх сценариев ещё необходимо выполнить при завершении Части 7.

## Вопрос 12. Для желающих: чем LVM отличается от программного RAID mdadm? В каких случаях выбрать каждый из них?

**Ответ:** LVM — менеджер логических томов, который объединяет физические тома в группы и позволяет гибко создавать, изменять размеры и размещение логических томов, а также делать снапшоты. `mdadm` управляет программными RAID-массивами на уровне блочных устройств: например, RAID0, RAID1, RAID5 и RAID10. LVM выбирают, когда важны гибкое распределение пространства, изменение размеров томов и снапшоты. `mdadm` выбирают, когда требуется отдельный RAID-слой с конкретным уровнем избыточности или производительности. Эти технологии могут использоваться вместе: например, RAID-массив `mdadm` может быть физической основой для LVM.

# Заключение

В ходе практической работы были изучены операции с дисками, разделами и файловыми системами ext4, изменение параметров файловой системы, расширение раздела и файловой системы, создание линейных, чередующихся и зеркальных логических томов LVM, автоматическое монтирование через `/etc/fstab`, восстановление зеркала после отказа диска и создание снапшота активно изменяемых данных.

В Части 7 выполняется доработка скрипта инвентаризации `script_passport_v4.sh`. После завершения реализации и проверки всех трёх сценариев в отчёт следует добавить итоговый скрипт, сформированный им отчёт и лог.
