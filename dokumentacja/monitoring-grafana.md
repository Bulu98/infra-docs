# Monitoring: Prometheus, Grafana i pozostałe komponenty

Stan na: 2026-12-16. Nawigacja: [README](README.md) · [oracle](oracle.md) · [proxmox](proxmox.md) · [changelog](changelog.md) · [rollback](rollback.md) · [otwarte punkty](open-todo.md)

Oznaczenia źródeł: patrz [README, sekcja „Jak czytać”](README.md#jak-czytać). **[PL]** to repozytorium `oracle-ampere/monitoring/`, **[RZ]** to raport zmian na Oracle, **[WA]** to wątek i pamięć.

> Repozytorium (PL) i serwer (RZ) różnią się. Ten dokument podaje stan wdrożony wg raportu, a obok wersję z repo. Nie ma pliku, który pokazuje, co dokładnie stoi na serwerze w `/opt/monitoring/`.

---

## 1. Stan komponentów

Stack jest na Oracle, w `/opt/monitoring/`, sieć Docker `monitoring` (w repo) lub sieć NPM (wg RZ).

| Komponent | Wersja (repo) | Wdrożony (wg RZ) | Konfiguracja (repo) | Uwagi |
|---|---|---|---|---|
| Prometheus | v3.17.0 | **Tak**, `127.0.0.1:9090` | [prometheus.yml](../oracle-ampere/monitoring/prometheus/prometheus.yml) | Retencja wdrożona: 15 dni / 5 GB. Repo: 30 dni / 15 GB |
| Grafana | 13.3.3 | **Tak**, bez portu na hoście, dostęp przez NPM | [provisioning](../oracle-ampere/monitoring/grafana/provisioning/) | Proxy host #22 w NPM |
| node_exporter | v1.13.1 | **Tak**, `172.17.0.1:9100` | [docker-compose.yml](../oracle-ampere/monitoring/docker-compose.yml) | Repo: `172.30.0.1:9100` w sieci `br-monitoring`. Różnica (sekcja 9) |
| cAdvisor | v0.55.1 | **Tak** | docker-compose.yml | Dashboard „cAdvisor Docker Insights” |
| Blackbox exporter | v0.30.0 | **Tak** | [blackbox.yml](../oracle-ampere/monitoring/blackbox/blackbox.yml) | Sondy HTTP dla proxy hostów z NPM. TCP 22, 25565 i 30033 |
| Loki | 3.7.11 | **Nie** (potwierdzone 2026-12-16) | [loki.yml](../oracle-ampere/monitoring/loki/loki.yml) | Tylko szablon w repo, nie wdrożone na Oracle |
| Grafana Alloy | v1.23.0 | **Nie** (potwierdzone 2026-12-16) | [config.alloy](../oracle-ampere/monitoring/alloy/config.alloy) | Tylko szablon w repo, nie wdrożone na Oracle |
| Alertmanager | v0.35.1 | **Nie** (świadoma decyzja, potwierdzone 2026-12-16) | [alertmanager/](../oracle-ampere/monitoring/alertmanager/) | Telegram nie jest używany. W repo nadal jest usługa w compose i job w prometheus.yml (sekcja 9) |
| Watchdog / healthchecks.io | — | **Nie** | reguła `Watchdog` w services.yml | Reguła istnieje, ale nie ma odbiorcy |

Dodatkowo, według [WA]: monitoring Proxmoxa (`pve-exporter` z kontem `prometheus@pve`, node_exporter na 10.20.0.2:9100). Te elementy nie są w repo. Szczegóły w [proxmox.md](proxmox.md#33-monitoring-hosta-wdrożony-wg-pamięci).

---

## 2. Gdzie są pliki

| Lokalizacja | Zawartość |
|---|---|
| Repo: [`oracle-ampere/monitoring/`](../oracle-ampere/monitoring/) | Źródło wzorców: compose, konfiguracje, dashboardy, skrypty |
| Serwer: `/opt/monitoring/` | Kopia repo wg [README](../oracle-ampere/README.md) (`sudo cp -r monitoring/. /opt/monitoring/`). Stan z dnia 2026-12-16 nieznany |
| Serwer: `/opt/monitoring/.env` | Sekrety i ustawienia (chmod 600, root). Hasło admina Grafany jest tylko tam. Nie kopiować treści do dokumentacji |
| Serwer: `/opt/monitoring/pve/` | Sekret do `pve-exporter` (token). Nie w repo, wg [WA] |
| Serwer: `/var/lib/node_exporter/textfile` | Katalog textfile collectora, używany przez node_exporter |
| Wolumeny Docker | `prometheus-data`, `grafana-data`, `loki-data`, `alloy-data`, `alertmanager-data` |
| Backup konfiguracji | `/root/backup-20261216-claude/` (na serwerze). Nie obejmuje monitoringu wg [RZ] |

Pliki w repo, które nie są w `/opt/monitoring/` wg RZ:

- `alertmanager/alertmanager.yml` i `telegram_token.example`: Alertmanager nie działa.
- `loki/`, `alloy/`: nie wdrożone na Oracle (potwierdzone 2026-12-16), tylko szablony w repo.
- `remote-node/`: agent dla innych hostów. RZ go nie wymienia.

---

## 3. Alerty

### 3.1 Gdzie są i jak działają

- **Alerty są tylko w Grafanie**: menu Alerting, Alert rules [RZ], [WA].
- **Bez powiadomień.** Nie ma Alertmanagera ani Telegrama. Nic nie wysyła wiadomości. Jeśli nikt nie zajrzy do Grafany, alarm przepada. To świadoma decyzja, ale jej konsekwencje są otwarte (patrz [open-todo.md](open-todo.md)).
- **Liczba reguł.** Wdrożone: 10 reguł w `alerts.yml` oraz 3 reguły `proxmox-storage` (razem 13). Liczba 19 z repo to wersja szablonu. Zob. sekcja 3.2.

### 3.2 Reguły w repo

Plik `prometheus/rules/host.yml` (11 reguł):

| Reguła | Warunek (skrót) | Severity |
|---|---|---|
| HostDown | `up{job="node"} == 0` przez 2 min | critical |
| HostHighCpu | CPU > 90% przez 15 min | warning |
| HostHighMemory | RAM > 90% przez 10 min | warning |
| HostOomKill | `increase(node_vmstat_oom_kill[10m]) > 0` | warning |
| HostDiskAlmostFull | wolne < 15% przez 5 min | warning |
| HostDiskWillFillIn24h | `predict_linear` pokazuje zapełnienie w 24 h | critical |
| HostInodesLow | wolne inody < 10% | warning |
| HostSystemdUnitFailed | usługa w stanie failed przez 5 min | warning |
| HostClockSkew | przesunięcie zegara > 0,5 s lub brak sync | warning |
| HostRebooted | restart w ciągu 10 min | info |
| BackupTooOld | ostatni backup starszy niż 36 h (wymaga metryki `backup_last_success_timestamp_seconds`) | warning |

Plik `prometheus/rules/services.yml` (8 reguł):

| Reguła | Warunek (skrót) | Severity |
|---|---|---|
| ContainerDown | kontener nie widziany przez 120 s | warning |
| ContainerHighMemory | pamięć kontenera > 90% limitu przez 10 min | warning |
| ProbeFailed | `probe_success == 0` przez 3 min | critical |
| TlsCertExpiringSoon | certyfikat TLS wygasa za mniej niż 14 dni | warning |
| ScrapeTargetDown | `up` = 0 dla jobów innych niż node i blackbox, przez 5 min | warning |
| PrometheusRuleFailures | błędy ewaluacji reguł | warning |
| AlertmanagerNotificationsFailing | błędy wysyłki Alertmanagera | critical |
| Watchdog | zawsze aktywny (`vector(1)`), dead man's switch | none |

Uwaga: reguła `ScrapeTargetDown` obejmie każdy job w `prometheus.yml` z repo, także `alertmanager`, `loki` i `alloy`. Jeśli te kontenery nie działają, reguła będzie aktywna.

---

## 4. Cele (targets)

| Job | Cel | Źródło | Status |
|---|---|---|---|
| prometheus | localhost:9090 | repo | Wdrożony |
| grafana | grafana:3000 | repo | Wdrożony |
| loki, alloy, alertmanager | loki:3100, alloy:12345, alertmanager:9093 | repo | Nie wdrożone na Oracle (potwierdzone 2026-12-16) |
| node (ten serwer) | repo: 172.30.0.1:9100. RZ: 172.17.0.1:9100 | repo, RZ | Do zweryfikowania (sekcja 9) |
| node (inne hosty) | `prometheus/targets/nodes/*.yml` (file_sd, odświeżanie 1 min) | repo: tylko przykład `example.yml.disabled` | Brak danych o wdrożonych celach |
| cadvisor | cadvisor:8080 oraz `targets/cadvisor/*.yml` | repo: tylko przykład | cAdvisor wdrożony wg RZ. Pozostałe cele: brak danych |
| blackbox_icmp | `targets/blackbox/icmp*.yml`, repo: `1.1.1.1` | repo | Brak danych o wdrożeniu |
| blackbox_http | `targets/blackbox/http*.yml`. Repo ma plik wyłączony (`.disabled`) | repo | Wg RZ wdrożone dla wszystkich proxy hostów z NPM |
| blackbox_tcp | `targets/blackbox/tcp*.yml`. Repo ma plik wyłączony | repo | Wg RZ wdrożone: TCP 22, 25565, 30033 |
| Proxmox (node, pve) | 10.20.0.2:9100 i pve-exporter | [WA] | Poza repo |

Pliki na serwerze mogą różnić się od przykładów z repo. RZ nie podaje ich zawartości.

---

## 5. Dashboardy

| Dashboard | Źródło | Folder | Status |
|---|---|---|---|
| „Serwery – przegląd” (plik `serwery-przeglad.json`) | repo | Serwery | Status nieznany. RZ go nie wymienia |
| Proxmox via Prometheus, Proxmox — host fizyczny | Wdrożone na Oracle (2026-12-16, wg wątku Oracle) | Serwery | Wdrożone |
| Node Exporter Full (ID 1860) | `fetch-dashboards.sh` | Serwery | Wdrożony (potwierdzone 2026-12-16) |
| cAdvisor Docker Insights (ID 14282) | `fetch-dashboards.sh` | Serwery | Wg RZ wdrożony |
| Prometheus Blackbox Exporter (ID 7587) | `fetch-dashboards.sh` | Serwery | Wg RZ wdrożony |
| Logs / App (Loki) (ID 13639) | `fetch-dashboards.sh` | Serwery | Nie wdrożony: wymaga Loki, którego nie ma na Oracle |

Dashboardy są w `grafana/dashboards/`. Provisioning (`grafana/provisioning/dashboards/dashboards.yml`) ładuje je z `/var/lib/grafana-dashboards` do folderu „Serwery”. Można je edytować w UI (`allowUiUpdates: true`).

Pobranie dashboardów z grafana.com: `./fetch-dashboards.sh` (w `/opt/monitoring/`), potem restart Grafany.

---

## 6. Dostęp

| Usługa | Adres | Jak |
|---|---|---|
| Grafana | `https://grafana.bubalobobus.com` | NPM, proxy host #22 [RZ] |
| Prometheus | `127.0.0.1:9090` | Tylko lokalnie. Tunel SSH lub Tailscale |
| Alertmanager | `127.0.0.1:9093` (repo) | Nie uruchomiony wg RZ |

Ustawienia Grafany (RZ): rejestracja wyłączona, anonimowy dostęp wyłączony. Administrator `admin`. Hasło w `/opt/monitoring/.env` (chmod 600, root).

---

## 7. Jak dodać cel

### 7.1 Kolejny serwer (node_exporter)

Źródło: [PL] `README` (sekcja „Dodanie kolejnego serwera z sieci”) i `remote-node/`.

1. Na tym serwerze: Tailscale lub WireGuard, potem w katalogu `remote-node/`:
   `echo "LISTEN_IP=<ip_vpn_tego_hosta>" > .env && sudo docker compose up -d`.
   Bez Dockera: `apt install prometheus-node-exporter` z `--web.listen-address=<ip_vpn>:9100`.
2. Firewall na tym serwerze: 9100 (i 8080 dla cAdvisora) tylko z IP VPN serwera Oracle.
3. Na Oracle: dopisać host do `prometheus/targets/nodes/<nazwa>.yml` (wzór: `example.yml.disabled`). Prometheus podchwyci zmianę w ciągu minuty, bez restartu.
4. Dla urządzeń bez agenta (router, NAS bez Dockera, strony www): blackbox. Dopisać do `prometheus/targets/blackbox/icmp*.yml`, `http*.yml` lub `tcp*.yml`. Pliki bez sufiksu `.disabled` są ładowane.

### 7.2 Blackbox (sonda)

Format targetu: `- targets: ["adres"]` i `labels: { instance: "nazwa" }`. Moduły w `blackbox/blackbox.yml`: `icmp`, `http_2xx`, `tcp_connect`, `ssh_banner`. Plik `ssh_banner` nie ma zadania w `prometheus.yml`.

### 7.3 Przeładowanie

W compose Prometheus ma flagę `--web.enable-lifecycle`. Zmiany w `file_sd` są brane automatycznie (co 1 min). Zmiany w `prometheus.yml` i regułach wymagają przeładowania. Sposób (np. przez endpoint lifecycle) nie jest opisany w źródłach.

---

## 8. Retencja i zasoby

| Parametr | Repo | Wdrożony (wg RZ) |
|---|---|---|
| Prometheus, czas | 30 d (`PROM_RETENTION_TIME`) | 15 d |
| Prometheus, rozmiar | 15 GB (`PROM_RETENTION_SIZE`) | 5 GB |
| Loki | 14 dni (`retention_period: 336h`) | Nie dotyczy: Loki nie jest wdrożone |
| Limity pamięci (compose) | Prometheus 2 GB, Grafana 512 MB, Loki 768 MB, Alloy 384 MB, Alertmanager 256 MB, cAdvisor 256 MB, Blackbox 64 MB, node-exporter 128 MB | Brak danych |

Według repo (README): stack zużywa ok. 1–1,5 GB RAM i mniej niż 5% CPU przy kilku hostach.

---

## 9. Rozbieżności

1. **Adres node_exporter.** Repo: `172.30.0.1:9100` (sieć `br-monitoring`, reguła iptables w `firewall-rules.v4.snippet`). RZ: `172.17.0.1:9100`. Reguła z repo może nie pasować do wdrożonego układu.
2. **Sieć Grafany.** Repo: sieć `monitoring`, port `127.0.0.1:3000`. RZ: tylko w sieci `nginx-proxy-manager_default` i bez portu na hoście.
3. **Retencja.** Repo: 30 d / 15 GB. RZ: 15 d / 5 GB.
4. **Liczba reguł alertów.** Wdrożone: 10 (`alerts.yml`) + 3 (`proxmox-storage`). Repo: 19 to wersja szablonu.
5. **Alertmanager w repo.** Usługa w `docker-compose.yml`, job w `prometheus.yml`, datasource w `grafana/provisioning/datasources/datasources.yml`. W wdrożeniu nie ma tej usługi. Datasource i job będą zgłaszać błędy, jeśli są wdrożone z repo.
6. **Alloy i Loki.** Potwierdzone 2026-12-16: nie są wdrożone na Oracle. Repo zawiera tylko szablony.
7. **Dashboardy.** Repo ma `serwery-przeglad.json` i skrypt pobierający 4 dashboardy. RZ wymienia 3 dashboardy (Node Exporter Full, cAdvisor Docker Insights, Prometheus Blackbox Exporter), bez „Serwery – przegląd” i bez dashboardu Loki.
8. **Repo README** opisuje Alertmanager, Telegram i healthchecks jako część architektury. Decyzja użytkownika jest inna.
