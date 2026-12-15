<div align="center">

<img src="assets/banner.svg" width="100%" alt="Alexander Nikolaev — Infrastructure, DevOps, Homelab"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=1100&color=F75C31&center=true&vCenter=true&width=780&height=46&lines=Windows+sysadmin+%E2%86%92+Linux+infra;MikroTik+%2B+WireGuard+%2B+Docker+Compose;Grafana+%2B+Prometheus%2C+everything+self-hosted;Python+%2F+.NET+%2F+Node+%E2%80%94+both+at+work+and+at+home" alt="Typing lines: Windows sysadmin to Linux infra; MikroTik + WireGuard + Docker Compose; Grafana + Prometheus, everything self-hosted; Python / .NET / Node, both at work and at home"/>

<img src="https://komarev.com/ghpvc/?username=rastamdva&label=views&style=flat-square&color=orange" alt="Profile views"/>

</div>

## 🧑‍💻 Обо мне

- 🐧 **Из Windows в Linux.** Начинал сисадмином в Windows-контуре, сейчас основная работа — Linux-инфраструктура и DevOps.
- 🌐 **Сеть на MikroTik.** RB5009UG+S+ как основной роутер с PPPoE-аплинком, рядом отдельный CCR1016: firewall, экспорты и бэкапы RouterOS.
- 🏠 **Self-hosted по умолчанию.** ubu1 / ubu2 / ubu3 под Docker Compose, Synology как вторая нода: Git-хостинг, Grafana + Prometheus, Portainer, Plex, Docmost, ntfy.
- ☸️ **Часть продовых сервисов живёт в Kubernetes** и раскатывается Ansible-плейбуками, логи собираются в ELK.
- 🧩 **И пишу код.** Python/Django, Node 22, React 19, C#/.NET, PHP/Bitrix — от парсеров и внутренних модулей до корпоративного сайта.
- 📷 **Вторая профессия** — фотография, дизайн и UX/UI. Отсюда привычка к аккуратным интерфейсам и в админках.

💬 Спрашивайте меня про MikroTik и WireGuard, переезд с Windows на Linux, self-hosted-стек и docker-compose-проекты.

## 🛠 Стек

**Network & OS**

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=for-the-badge)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

**Containers & CI**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Git](https://img.shields.io/badge/Git-181717?style=for-the-badge&logo=git&logoColor=white)

**Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-13BEF9?style=for-the-badge&logo=portainer&logoColor=white)
![ELK](https://img.shields.io/badge/ELK-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Dev**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=20232A)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)

## 🗺 Как это устроено дома

<img src="assets/homelab.svg" width="100%" alt="Homelab topology: internet to MikroTik router, WireGuard VPN hub, three Ubuntu nodes, and service groups for Docker Compose, monitoring, logs, data and CI/CD"/>

- **MikroTik — ядро сети и firewall.** PPPoE-аплинк, отдельный CCR1016, регулярные экспорты конфигурации и бэкапы RouterOS.
- **WireGuard — единственная точка входа снаружи.** Никаких проброшенных портов на сервисы: сначала туннель, потом доступ.
- **ubu1 / ubu2 / ubu3 под Docker Compose.** Продовые сервисы деплоятся скриптами по SSH на systemd-юниты, GitLab CI поднимает сборку и раскатку.
- **Synology как вторая нода.** На ней живут self-hosted Git-хостинг, Grafana, Prometheus, Portainer, Plex, Docmost и ntfy.
- **VPS как выход и CDN-плечо.** nginx + Xray для внешнего трафика, когда нужен адрес не из домашней сети.
- **Kubernetes-кластер и Ansible-плейбуки** обслуживаются с тех же машин — конфиг рядом с кодом.
- **CI/CD без облака.** GitLab CI + зарегистрированный gitlab-runner на отдельной машине, дальше — SSH и systemd.

## 📦 Избранное

| Проект | Что это | Стек |
| --- | --- | --- |
| ValhGuard `private` | Админ-панель для сервера Valheim на русском: роли, аудит действий, RCON, карта | Node 22, Fastify 5, React 19, Vite, Tailwind, Leaflet |
| Lana Banana `private` | Магазин: витрина и админка в двух контейнерах, JSON-хранилище вместо БД | Node 22, Docker, docker-compose |
| ИОС / договорной модуль | Генерация DOCX и XLSX по шаблонам, dev/prod-окружения в compose | Django 5.1, PostgreSQL 16, gunicorn, docxtpl, openpyxl |
| Корпоративный сайт | Сайт на Bitrix со своим сервером, локальная разработка в XAMPP | PHP 8, MySQL / MariaDB, Bitrix |
| Парсер e-mail по ИНН | Сбор контактов из открытых источников ЕИС / СБИС / СРО | Python, SQLite |
| VPN / CDN-стенд | Стенд Remnawave + Xray за CDN-провайдерами и гайды по развёртыванию | Linux, nginx, Xray, Docker |

## 📈 GitHub

<div align="center">

<img height="150" src="https://github-readme-stats.vercel.app/api?username=rastamdva&show_icons=true&theme=github_dark&hide_border=true&hide_rank=true" alt="GitHub stats for rastamdva"/>
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rastamdva&layout=compact&theme=github_dark&hide_border=true" alt="Top languages for rastamdva"/>

</div>

Публичных репозиториев мало, поэтому карточки выглядят скромно: основной код живёт на self-hosted Git, а здесь в основном то, что можно показать.

## 📫 Связь

<div align="center">

[![Website](https://img.shields.io/badge/rastamdva.com-000000?style=for-the-badge&logo=about.me&logoColor=white)](https://rastamdva.com)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/rastamdva)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/rastamdva/)
[![Facebook](https://img.shields.io/badge/Facebook-0866FF?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/rastamdva/)
[![Pinterest](https://img.shields.io/badge/Pinterest-BD081C?style=for-the-badge&logo=pinterest&logoColor=white)](https://pinterest.com/rastamdva/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rastamdva)

</div>

<sub>Работает круглосуточно: uptime, бэкапы и обновления по расписанию — без дашборда ради дашборда.</sub>
