<p align="center">
  <img src="assets/readme/Frame%2024.png" alt="Guardian — Контроль подключения AI-приложений" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-x64-343746?style=flat-square" alt="Windows x64">
  <img src="https://img.shields.io/badge/Статус-Экспериментальная%20бета-398563?style=flat-square" alt="Экспериментальная бета">
</p>

<p align="center">
  <a href="#возможности">Возможности</a> ·
  <a href="#установка">Установка</a> ·
  <a href="https://github.com/ThicSeraphim/Guardian-Beta/releases">Релизы</a> ·
  <a href="https://github.com/ThicSeraphim/Guardian-Beta/issues">Обратная связь</a>
</p>

Guardian — приложение для Windows, предназначенное для контроля сетевого подключения AI-приложений и ограничения их доступа к сети при небезопасном состоянии подключения. Guardian не заменяет VPN.

## Возможности

- Проверка IPv4, IPv6 и страны подключения.
- Управление доверием к IP.
- Поиск и выбор приложений для защиты.
- Сетевая диагностика и журнал событий.
- Компактный виджет.
- Блокировка сетевого доступа через службу Windows и WFP (проходит тестирование).

## Установка

<p align="center">
  <a href="https://github.com/ThicSeraphim/Guardian-Beta/releases/download/v0.1.0-beta.1/Guardian-Setup-v0.1.0-beta.1-x64.exe">
    <img src="https://img.shields.io/badge/Скачать-Guardian%20для%20Windows-398563?style=for-the-badge&logo=windows" alt="Скачать Guardian для Windows">
  </a>
</p>

**Windows 10 / 11 x64** · 4,57 МБ · Microsoft Edge WebView2 Runtime · требуется подтверждение UAC для установки службы. [Все файлы релиза и SHA256](https://github.com/ThicSeraphim/Guardian-Beta/releases/tag/v0.1.0-beta.1).

1. В разделе «Релизы» скачай `Guardian-Setup-v0.1.0-beta.1-x64.exe`.
2. Открой установщик, выбери папку и при необходимости ярлык на рабочем столе.
3. Подтверди установку службы Windows. После запуска Guardian выбери нужные приложения и проверь состояние защиты.

Не добавляй VPN-клиенты и системные сетевые компоненты в список защиты. Если ранее установлена портативная версия Guardian, сначала удали её службу штатным `Remove-Guardian.cmd` из прежнего пакета. Для новой установки используется стандартное удаление через «Установленные приложения». При ошибке удаления не удаляй файлы службы вручную.

> [!IMPORTANT]
> Это экспериментальная бета, а не подтверждённое средство защиты от утечек. Реальные испытания обрыва VPN, аварийного завершения службы, перезагрузки Windows, UDP/QUIC и уже открытых соединений ещё не завершены. Guardian не гарантирует отсутствие утечек или блокировок аккаунта.
> 
> Установщик пока без цифровой подписи. Проверяй SHA256 из релиза; не отключай защиту Windows или антивирус.

## Обратная связь

Если заметишь ошибку, [создай Issue](https://github.com/ThicSeraphim/Guardian-Beta/issues/new). Укажи версию Guardian, версию Windows, ожидаемое и фактическое поведение. Не публикуй свои IP-адреса, ключи VPN, токены или персональные данные.

В этом репозитории публикуются готовые сборки и документация; исходный код приложения не открыт.
