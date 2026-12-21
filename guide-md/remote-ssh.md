# Подключение через SSH-туннель (Windows-сервер без веб-публикации)

> Руководство пользователя MCP:RSV Data Pro · версия 2.24.0
> Веб-версия раздела: https://prepod2003.github.io/rsv-data-pro/guide.html#remote-ssh
> Оглавление всех разделов для ИИ: https://prepod2003.github.io/rsv-data-pro/llms.txt

Пошаговый сценарий для частой ситуации: база 1С (файловая или клиент-серверная) лежит на сервере Windows, сотрудники подключаются к ней по RDP, публиковать базу на веб-сервере (IIS/Apache) с доменом и HTTPS нет возможности или желания, а ИИ-клиент (Codex, Claude Code, Cursor и др.) должен работать на личном компьютере пользователя — со своим VPN и без установки 1С.

**Как устроена цепочка:** `ИИ-клиент на ПК пользователя` → `127.0.0.1:8396` → **зашифрованный SSH-туннель по ключу** → `OpenSSH на сервере` → `программа подключения (127.0.0.1:8396)` → **связь «Напрямую»** → `база 1С на сервере`.

Привычная работа сотрудников в 1С и RDP не меняется; домены, веб-сервер и SSL-сертификаты не требуются; сама программа подключения наружу в интернет не открывается. Для работы нужен только один открытый TCP-порт для SSH на сервере (если сервер стоит в офисе за роутером — администратор пробрасывает этот порт на роутере).

### Шаг 1. Настройка на сервере Windows (где лежит база 1С)

**1.1. Подключите базу в программе подключения.** Установите расширение MCP:RSV Data Pro в базу 1С на сервере ([раздел 5](https://prepod2003.github.io/rsv-data-pro/guide-md/install-ext.md)) и откройте **MCP:RSV Data Pro → Подключение ИИ**:

- на закладке **«Связь с базой»** выберите **«Напрямую (на этом компьютере)»** — веб-публикация в этой схеме не используется;
- на закладке **«Подключение ИИ»** выберите режим **«Постоянный адрес на этом компьютере (HTTP)»** (порт по умолчанию — `8396`, виден в разделе **«Дополнительно»**), включите галочку **«Включать при входе в Windows»** и запустите подключение;
- откройте **MCP:RSV Data Pro → Настройки → Лицензии пользователей**, выберите **«Программа на этом компьютере»** и **«ИИ-клиент на другом компьютере»**, укажите имя сотрудника (например, «Руководитель») и закрепите его код активации ([подробнее о лицензиях](https://prepod2003.github.io/rsv-data-pro/guide-md/remote-net.md)). Если подключаются несколько человек, закрепите отдельный код для каждого.

**1.2. Включите встроенный OpenSSH Server** (PowerShell на сервере от имени администратора):

```powershell
# Установка встроенного OpenSSH Server и включение автозапуска службы
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

**1.3. Переведите SSH на нестандартный порт и оставьте вход только по ключу.** Откройте файл настроек `%ProgramData%\ssh\sshd_config` (в Блокноте от имени администратора) и добавьте в **верхнюю часть файла** (выше любых блоков `Match`) следующие строки:

```
Port 22222
PubkeyAuthentication yes
PasswordAuthentication no
AllowTcpForwarding local
```

Откройте выбранный порт в брандмауэре Windows и перезапустите службу (PowerShell от имени администратора):

```powershell
New-NetFirewallRule -Name "OpenSSH-Server-22222" `
  -DisplayName "OpenSSH Server (TCP 22222)" `
  -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22222
Restart-Service sshd
```

> **Если сервер находится в офисе за роутером** (а не на арендованном сервере с прямым внешним IP), дополнительно настройте на роутере проброс внешнего TCP-порта `22222` на порт `22222` этого сервера. Номер порта можно выбрать любой свободный (например, из диапазона `20000–50000`).

### Шаг 2. Создайте пару SSH-ключей и пропишите открытый ключ на сервере

Вход по ключу работает без пароля и защищён от подбора. Создаются два файла: **закрытый ключ** остаётся только на компьютере пользователя, а **открытый ключ** (одна текстовая строка) копируется на сервер.

**2.1. На компьютере пользователя** (обычный PowerShell; на Mac/Linux — терминал, заменив путь на `~/.ssh/rsv_1c_ed25519`):

```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\.ssh" -Force | Out-Null
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\rsv_1c_ed25519" -N '""' -C "rsv-data-pro"
Get-Content "$env:USERPROFILE\.ssh\rsv_1c_ed25519.pub"
```

Скопируйте выведенную строку вида `ssh-ed25519 AAAA... rsv-data-pro`.

**2.2. На сервере Windows** (PowerShell от имени администратора). Рекомендуется завести отдельного бесправного пользователя Windows только для туннеля и ограничить его ключ исключительно пробросом порта `127.0.0.1:8396` — без доступа к консоли и файлам сервера:

```powershell
# 1) Отдельный пользователь Windows без прав администратора (выполняется один раз)
$pwd = ConvertTo-SecureString "ПридумайтеДлинныйСложныйПароль123!" -AsPlainText -Force
New-LocalUser -Name "rsvtunnel" -Password $pwd -PasswordNeverExpires -UserMayNotChangePassword

# 2) Запись открытого ключа с жёстким ограничением только на порт 127.0.0.1:8396
$sshDir = "$env:SystemDrive\Users\rsvtunnel\.ssh"
New-Item -ItemType Directory -Path $sshDir -Force | Out-Null
$pubLine = 'restrict,port-forwarding,permitopen="127.0.0.1:8396" ssh-ed25519 AAAA...ВСТАВЬТЕ_ВАШ_КЛЮЧ... rsv-data-pro'
Set-Content -Path "$sshDir\authorized_keys" -Value $pubLine -Encoding ascii

# 3) Строгие права на папку и файл ключей (иначе OpenSSH отклонит ключ)
icacls $sshDir /inheritance:r /grant "rsvtunnel:(RX)" /grant "SYSTEM:(F)" /grant "Administrators:(F)"
icacls "$sshDir\authorized_keys" /inheritance:r /grant "rsvtunnel:(R)" /grant "SYSTEM:(F)" /grant "Administrators:(F)"
```

Если к серверу подключаются несколько сотрудников, сгенерируйте на каждом компьютере свою пару ключей и добавьте каждую строку с префиксом `restrict,port-forwarding,permitopen="127.0.0.1:8396"` новой строкой в тот же файл `authorized_keys` (командой `Add-Content`).

> **Особенность Windows для учётных записей администраторов.** Если вы подключаетесь по SSH не под отдельным пользователем `rsvtunnel`, а под учётной записью из группы «Администраторы», OpenSSH на Windows читает ключи из другого файла — `%ProgramData%\ssh\administrators_authorized_keys`, с правами только для `SYSTEM` и `Administrators`.

### Шаг 3. Проверьте туннель вручную с компьютера пользователя

Запустите туннель в PowerShell на компьютере пользователя (подставьте внешний IP или адрес вашего сервера):

```powershell
ssh -N -p 22222 -i "$env:USERPROFILE\.ssh\rsv_1c_ed25519" `
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes `
  -L 127.0.0.1:8396:127.0.0.1:8396 rsvtunnel@ВНЕШНИЙ_IP_СЕРВЕРА
```

При первом подключении SSH попросит подтвердить отпечаток сервера (`Are you sure you want to continue connecting?`) — введите `yes` и нажмите Enter. Окно останется пустым и активным: туннель работает. Не закрывая его, откройте второе окно PowerShell и проверьте ответ программы на сервере:

```powershell
Invoke-RestMethod http://127.0.0.1:8396/health
```

Пришёл ответ с `"ok": true`, номером версии и числом подключённых баз — туннель работает. После проверки тестовое окно можно закрыть нажатием `Ctrl+C` и перевести запуск в фоновый режим.

### Шаг 4. Фоновый автозапуск после перезагрузки и сна (Планировщик Windows)

Чтобы пользователь ничего не запускал вручную, не видел консольного окна, а туннель сам восстанавливался после сна ноутбука или смены Wi-Fi, создайте на компьютере пользователя небольшой скрипт-сторож и задачу в Планировщике заданий Windows (обычный PowerShell, права администратора не требуются).

**4.1. Создайте скрипт автопереподключения** (замените `ВНЕШНИЙ_IP_СЕРВЕРА` на адрес вашего сервера):

```powershell
$dir = "$env:LOCALAPPDATA\MCP-RSV-Data-Pro"
New-Item -ItemType Directory -Path $dir -Force | Out-Null

@'
$ErrorActionPreference = 'SilentlyContinue'
$key = "$env:USERPROFILE\.ssh\rsv_1c_ed25519"
$sshArgs = @(
  '-N', '-p', '22222',
  '-i', $key,
  '-o', 'BatchMode=yes',
  '-o', 'StrictHostKeyChecking=accept-new',
  '-o', 'ServerAliveInterval=30',
  '-o', 'ServerAliveCountMax=3',
  '-o', 'ExitOnForwardFailure=yes',
  '-L', '127.0.0.1:8396:127.0.0.1:8396',
  'rsvtunnel@ВНЕШНИЙ_IP_СЕРВЕРА'
)
while ($true) {
  & ssh.exe @sshArgs
  Start-Sleep -Seconds 5
}
'@ | Set-Content -Path "$dir\ssh-tunnel.ps1" -Encoding utf8
```

**4.2. Поставьте скрипт в Планировщик заданий Windows и сразу запустите его:**

```powershell
$script = "$env:LOCALAPPDATA\MCP-RSV-Data-Pro\ssh-tunnel.ps1"
$action = New-ScheduledTaskAction -Execute "powershell.exe" `
  -Argument "-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File `"$script`""
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$settings = New-ScheduledTaskSettingsSet `
  -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
  -ExecutionTimeLimit ([TimeSpan]::Zero) `
  -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1)

Register-ScheduledTask -TaskName "MCP-RSV-SSH-Tunnel" `
  -Action $action -Trigger $trigger -Settings $settings -Force
Start-ScheduledTask -TaskName "MCP-RSV-SSH-Tunnel"
```

Через 3–5 секунд проверьте `Invoke-RestMethod http://127.0.0.1:8396/health` — туннель уже работает в фоне. При каждой перезагрузке компьютера или выходе из сна он будет подниматься автоматически. Остановить или удалить задачу при необходимости можно командами `Stop-ScheduledTask -TaskName "MCP-RSV-SSH-Tunnel"` и `Unregister-ScheduledTask -TaskName "MCP-RSV-SSH-Tunnel"`.

### Шаг 5. Настройка Codex и других ИИ-клиентов

Адрес в ИИ-клиенте остаётся локальным (`http://127.0.0.1:8396/mcp`), но **обязательно передаётся закреплённый код активации пользователя** из окна **«Лицензии пользователей»** на сервере (замените `ACT-AST-XXXXXXXX` на ваш код).

**Пример JSON** — подходит для Claude Code, Claude Desktop, VS Code, Antigravity, а также для передачи самому ИИ-агенту (в том числе Codex), чтобы он записал настройку самостоятельно:

```json
{
  "mcpServers": {
    "1c_data": {
      "type": "http",
      "url": "http://127.0.0.1:8396/mcp",
      "headers": {
        "X-RSV-Activation-Code": "ACT-AST-XXXXXXXX"
      }
    }
  }
}
```

Для Cursor укажите `"type": "streamable-http"`, для Cline — `"type": "streamableHttp"`. Если клиент не умеет передавать заголовки, передайте код прямо в адресе и уберите блок `"headers"`:

```json
{
  "mcpServers": {
    "1c_data": {
      "type": "http",
      "url": "http://127.0.0.1:8396/mcp/key/ACT-AST-XXXXXXXX"
    }
  }
}
```

**Пример для файла настроек Codex (`~/.codex/config.toml`).** При ручной правке файла `%USERPROFILE%\.codex\config.toml` (на Mac/Linux — `~/.codex/config.toml`) Codex использует формат TOML:

```toml
[mcp_servers.1c_data]
url = "http://127.0.0.1:8396/mcp"
http_headers = { "X-RSV-Activation-Code" = "ACT-AST-XXXXXXXX" }
```

Вариант с кодом в адресе для `config.toml` (без `http_headers`):

```toml
[mcp_servers.1c_data]
url = "http://127.0.0.1:8396/mcp/key/ACT-AST-XXXXXXXX"
```

Перезапустите Codex (или ваш ИИ-клиент) и задайте проверочный вопрос: *«Проверь подключение к 1С и назови подключённые базы»*.

> **Пробный период через SSH-туннель не работает.** Как и при любом сетевом подключении к программе на другой машине, каждому подключающемуся пользователю нужен собственный закреплённый код активации (1 код — 1 активное подключение одновременно). Чтобы проверить работу компании по этой схеме, достаточно приобрести лицензию на 1 месяц ([тарифы на главной](https://prepod2003.github.io/rsv-data-pro/index.html#pricing)). Бесплатный пробный период на 14 дней работает, когда ИИ-клиент запущен на том же компьютере, что и программа подключения (например, прямо на сервере или на личном ПК через веб-публикацию базы).

> **Что помнить про сервер после перезагрузки.** Служба OpenSSH Server поднимается сама при старте Windows, а программа подключения Data Pro работает в сеансе пользователя Windows (отключение окна RDP её не останавливает, [раздел 31](https://prepod2003.github.io/rsv-data-pro/guide-md/lifecycle.md)). После полной перезагрузки сервера зайдите один раз в сеанс того пользователя Windows, под которым настраивалась программа подключения, — с включённой галочкой **«Включать при входе в Windows»** она запустится автоматически.
