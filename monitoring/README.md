# Мониторинг VM и Docker-контейнеров (ПР № 14)

Конфигурация стека наблюдаемости на базе **Prometheus**, **Grafana**, **Node Exporter** и **cAdvisor** для мониторинга учебной виртуальной машины `devops-vm` и контейнера `monitoring-demo`.

## Состав файлов

- `compose.yml` — описание 5 сервисов (`prometheus`, `grafana`, `node-exporter`, `cadvisor`, `demo`) с привязкой портов к `127.0.0.1` и именованными томами `prometheus-data`, `grafana-data`;
- `prometheus.yml` — интервал опроса (`15s`), хранение TSDB (`7d` / `1GB`) и цели сбора (`prometheus`, `node`, `cadvisor`);
- `datasources.yml` — провижининг источника данных `Prometheus` (`uid: prometheus-lab`) для Grafana;
- `dashboard.json` — экспортированный 5-панельный дашборд Grafana («DevOps VM — Корзун»): `VM CPU`, `VM RAM`, `Container CPU`, `Container RAM`, `Targets`.

## Запуск на VM

1. Скопируйте `compose.yml`, `prometheus.yml` и `datasources.yml` на VM в каталог `~/monitoring`.
2. Проверьте конфигурацию и запустите стек:
   ```bash
   cd ~/monitoring
   sudo docker compose config -q
   sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
   sudo docker compose up -d
   sudo docker compose ps
   ```
3. Откройте SSH-туннель с управляющего узла (без открытия портов мониторинга в UFW):
   ```bash
   ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
     -L 127.0.0.1:9090:127.0.0.1:9090 \
     -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.2
   ```
4. Интерфейсы будут доступны локально на `http://127.0.0.1:9090` (Prometheus) и `http://127.0.0.1:3000` (Grafana). При первом входе смените стандартный пароль `admin/admin`. Для импорта дашборда используйте **Dashboards → New → Import** и загрузите `dashboard.json`.
5. Остановка без удаления томов данных: `sudo docker compose down` (флаг `-v` удаляет тома и историю метрик).
