# Oracle Cloud Ampere A1 (bubalobobus.com)

Stan na: 2026-12-16. Nawigacja: [README](README.md) · [monitoring](monitoring-grafana.md) · [changelog](changelog.md) · [rollback](rollback.md) · [otwarte punkty](open-todo.md)

Oznaczenia źródeł: patrz [README, sekcja „Jak czytać”](README.md#jak-czytać). Skrót **[RZ]** oznacza raport zmian na serwerze, **[PL]** pliki repozytorium, **[WA]** wątek projektu lub pamięć (niezweryfikowane w plikach).

> Uwaga: wszystko poniżej opisuje stan z dokumentów. Na serwer nie było połączenia podczas pisania dokumentacji, więc stanu nie sprawdzono na żywo.

---

## 1. Stan serwera

| Parametr | Wartość | Źródło |
|---|---|---|
| Dostawca, region | Oracle Cloud Infrastructure, Frankfurt | [WA] |
| Kształt VM | VM.Standard.A1.Flex, 4 OCPU, ok. 23 GB RAM (repo README podaje 24 GB) | [WA], [PL] |
| System | Ubuntu 24.04 LTS (noble), arm64 | [PL], [RZ] |
| Dostęp SSH | `ubuntu@bubalobobus.com`, port 22 | [RZ] |
| Strefa czasu serwera | UTC (timery i cron liczą w UTC) | [RZ] |
| Dysk `/` | 37 GB, zajęte 19% (wcześniej 161 GB, 84%) po usunięciu starych światów | [RZ] |
| Logowanie SSH hasłem | **Włączone** (decyzja: brak synchronizacji kluczy przez Bitwarden) | [RZ], [WA] |
| Firewall sieciowy | W konsoli OCI (Security List / NSG), nie w systemie | [WA] |
| Dostęp do paneli | Przez Tailscale | [WA] |
| fail2ban | Działa (jail sshd) | [RZ] |
| Automatyczne aktualizacje | Działają, instalacja o 03:00 UTC, z restartem | [RZ] |

---

## 2. Co wdrożono 2026-12-16

Kolumna „Godzina” podaje czas z raportu. Gdy raport go nie podaje, wpisano „brak danych”. Zmiany są opisane szczegółowo w [changelog.md](changelog.md), a polecenia cofnięcia w [rollback.md](rollback.md).

| # | Zmiana | Godzina | Status | Źródło |
|---|---|---|---|---|
| 1 | Backup oryginałów w `/root/backup-20261216-claude/` (etc/wireguard, etc/ssh, etc/apt/apt.conf.d, etc/iptables, passwd/group/shadow, authorized_keys ubuntu i opc, lista unitów, domyślny target, lista snapów) | brak danych | Wdrożone | [RZ] |
| 2 | `~/.ssh/authorized_keys` (ubuntu): usunięty uszkodzony fragment klucza `claude-bot` (linia 2). Pozostałe klucze bez zmian | brak danych | Wdrożone | [RZ] |
| 3 | Konta `opc` i `hubi` zablokowane (hasło zablokowane, konto wygasłe, powłoka nologin). Pliki i grupy bez zmian | brak danych | Wdrożone | [RZ] |
| 4 | WireGuard `wg0`: zostawiony aktywny peer 10.1.0.2 i sieć 10.20.0.0/24 (Proxmox), usunięto 99 nieaktywnych peerów. Zmiana przez `wg syncconf`, bez restartu tunelu. `chmod 600` na pliki `.conf` z kluczami | brak danych | Wdrożone | [RZ] |
| 5 | Pulpit wyłączony: domyślny target `multi-user.target`; wyłączone gdm, gnome-remote-desktop, xrdp, xrdp-sesman, cups (+ socket, path, cups-browsed), avahi (+ socket), ModemManager, rpcbind (+ socket). Snapy cups, firefox, thunderbird, chromium wyłączone (nie usunięte). Porty 111, 3389, 631, 5353 nie są otwarte | brak danych | Wdrożone | [RZ] |
| 6 | Automatyczne aktualizacje: plik `/etc/apt/apt.conf.d/52unattended-upgrades-local`, origins noble i noble-updates (w tym kernel `linux-oracle` i `docker.io`), usuwanie starych kerneli, reboot po aktualizacji, jeśli wymagany. Pobieranie 02:00–02:30, instalacja 03:00 UTC. Test na sucho OK | brak danych | Wdrożone (szczegóły w [rozbieżnościach](#6-rozbieżności-i-niepewności)) | [RZ] |
| 7 | Minecraft StoneBlock 3 przeniesiony na osobne konto systemowe `minecraft` (bez sudo, bez grupy docker, powłoka nologin). Serwer w screenie, usługa systemd `minecraft-stoneblock`. Katalog `/opt/minecraft/stoneblock`, dowiązanie `~/stoneblock`. Konsola: `mc-console`. Przerwa ok. 4 min, bez graczy | 13:23–13:28 (UTC+1) | Wdrożone | [RZ] |
| 8 | Monitoring Prometheus + Grafana w `/opt/monitoring` (szczegóły w [monitoring-grafana.md](monitoring-grafana.md)) | brak danych | Wdrożone | [RZ], [WA] |
| 9 | Grafana w Nginx Proxy Manager (proxy host #22): `https://grafana.bubalobobus.com` | brak danych | Wdrożone | [RZ], [WA] |
| 10 | fail2ban: jail sshd (5 prób w 10 min daje ban 1 h, recydywa ban 1 tydzień). Dopisany jeden adres IP do `ignoreip` | 15:00–15:05 | Wdrożone | [RZ] |
| 11 | Whitelista Minecrafta włączona (lista według raportu pusta) | 15:00–15:05 | Wdrożone | [RZ] |
| 12 | `systemd-networkd-wait-online` wyłączony (brak usług w stanie failed) | 15:00–15:05 | Wdrożone | [RZ] |
| 13 | Usunięte na stałe za zgodą użytkownika: `~/atm9`, `~/atm8`, `~/atm9tts`, `~/atm10tts`, `~/mechanical_mastery`, `~/mc_pedro`. Dysk z 84% do 19% | 15:00–15:05 (pamięć: 14:03) | Wdrożone, **nieodwracalne** | [RZ], [WA] |
| 14 | Usunięte wcześniej: certbot (snap), wpis `/mnt/plex` w fstab, ClamAV, OpenVAS, PostgreSQL 14 i 16 (zrzut w backupie), aznfs, lxd. Redis i mosquitto wyłączone. Repozytoria APT przepięte z jammy na noble | przed 15:00 | Wdrożone (patrz [rozbieżności](#6-rozbieżności-i-niepewności)) | [RZ] |
| 15 | Serwer Minecraft ma zużywać zasoby (decyzja, by Oracle nie uznał VM za nieaktywną; reguła idle to 7 dni poniżej 20%) | brak danych | Decyzja | [WA], [PL] |

Pozostałe rzeczy z planu (sysctl, auditd, AIDE, Docker daemon.json, sudoers, boot volume backup) nie mają potwierdzenia w raporcie. Zobacz [sekcję 4](#4-plan-hardeningu-planmd-status-wg-dokumentów).

---

## 3. Usługi na serwerze

| Usługa | Dostęp / port | Stan | Uwagi | Źródło |
|---|---|---|---|---|
| Nginx Proxy Manager (NPM) | `npm.bubalobobus.com` (panel admina), 80/443 | Działa | Proxy hosty m.in. do Portainera, Grafany, pve, nas, ha, jellyfin. Access List jeszcze nie ustawiona | [RZ], [WA] |
| Portainer | `docker.bubalobobus.com` (przez NPM) | Działa | Dostęp do Dockera daje uprawnienia roota na hoście. Access List do zrobienia | [RZ], [WA] |
| Nextcloud | brak danych | Działa | Brak szczegółów w dokumentach | [WA] |
| TeamSpeak 3 | sondowany port TCP 30033 (prawdopodobnie port TS3, niepotwierdzone) | Działa | Obraz x86 uruchamiany przez emulację `qemu-i386` (binfmt). Decyzja: **nie ruszać** | [RZ], [WA] |
| Minecraft StoneBlock 3 | TCP 25565 | Działa | Konto `minecraft`, unit `minecraft-stoneblock`, `MemoryMax=8G`, whitelista włączona | [RZ] |
| WireGuard `wg0` | sieć 10.1.0.0/24 i 10.20.0.0/24 (połączenie z Proxmoxem) | Działa | 99 nieaktywnych peerów usuniętych | [RZ] |
| WireGuard `wg1` | brak danych | Działa według [WA] | Brak zmian opisanych w dokumentach | [WA] |
| fail2ban | Jail sshd | Działa | Konfiguracja na serwerze może różnić się od repo (patrz [sekcja 5](#5-pliki-konfiguracyjne-w-repozytorium)) | [RZ], [WA] |
| Monitoring (Prometheus, Grafana i inne) | Prometheus `127.0.0.1:9090`, Grafana przez NPM | Działa | Szczegóły w [monitoring-grafana.md](monitoring-grafana.md) | [RZ] |
| Tailscale | dostęp do paneli | Działa | Brak danych o konfiguracji w dokumentach | [WA] |
| Pulpit GNOME, xrdp | — | **Wyłączone** | Wcześniejsza lista usług w [WA] zakładała, że działają. Raport RZ mówi, że są wyłączone | [RZ] |

---

## 4. Plan hardeningu (PLAN.md): status wg dokumentów

Plan: [PLAN.md](../oracle-ampere/hardening/PLAN.md). Status poniżej wynika z raportów. Jeśli kroku nie ma w raporcie, wpisano „brak danych”, a nie „niewykonane”.

| Krok planu | Status | Źródło |
|---|---|---|
| 0. Inwentaryzacja, boot volume backup w OCI przed zmianami | Inwentaryzacja wykonana (audyt tylko do odczytu). Boot volume backup: **brak danych** | [RZ], [WA] |
| 1. Warstwa chmury: Security List / NSG, MFA konta OCI, Cloud Guard | Firewall w konsoli OCI. Reszta: brak danych | [WA] |
| 2. Użytkownicy i sudo | Konta opc i hubi zablokowane. Konto `bulu` z planu **nie zostało utworzone** (serwer używa `ubuntu`). Usunięcie NOPASSWD: brak danych | [RZ], [WA] |
| 3. SSH | Bez zmian: logowanie hasłem zostaje. Plik `sshd-hardening.conf` z repo **nie wdrożony** (wyłącza hasło). Propozycje z raportu czekają na decyzję | [RZ], [WA] |
| 4. Firewall na hoście (iptables / rules.v4) | Brak danych | — |
| 5. Aktualizacje | Wdrożone, w wariancie opisanym w [RZ] (patrz rozbieżności) | [RZ] |
| 6. fail2ban | Wdrożony. Konfiguracja inna niż `jail.local` z repo | [RZ], [WA] |
| 7. Kernel: sysctl, `/tmp` tmpfs, core dumpy, AppArmor | Brak danych | — |
| 8. Audyt: auditd, AIDE, Lynis | Brak danych | — |
| 9. Docker: daemon.json | Brak danych. Docker pochodzi z pakietu Ubuntu (`docker.io`) | [RZ] |
| 10. Dostęp do paneli przez Tailscale | Wdrożony według [WA] | [WA] |
| 11. Backupy: boot volume, restic | Backup konfiguracji w `/root/backup-20261216-claude/`. Pozostałe: brak danych | [RZ] |
| 12. Checklist końcowy | Nie wykonany według dokumentów | — |

---

## 5. Pliki konfiguracyjne w repozytorium

Katalog: [hardening/files](../oracle-ampere/hardening/files/). Repo to wzorce do skopiowania, nie opis tego, co jest na serwerze. Kolumna „Na serwerze” pokazuje, co wiadomo z dokumentów.

| Plik w repo | Cel na serwerze | Na serwerze | Uwagi |
|---|---|---|---|
| `sshd-hardening.conf` | `/etc/ssh/sshd_config.d/10-hardening.conf` | **Nie wdrożony** | Wyłącza `PasswordAuthentication` i ustawia `AllowUsers bulu`. Sprzeczne z decyzją (hasło zostaje) i z użytkownikiem `ubuntu`. Nie kopiować bez zmian |
| `sudoers-hardening` | `/etc/sudoers.d/10-hardening` | Brak danych | — |
| `99-hardening.conf` | `/etc/sysctl.d/99-hardening.conf` | Brak danych | — |
| `limits-coredump.conf` | `/etc/security/limits.d/10-coredump.conf` | Brak danych | — |
| `52unattended-upgrades-local` | `/etc/apt/apt.conf.d/` | **Wdrożony** (nazwa pliku zgodna, zawartość według [RZ] inna) | Repo ustawia `Automatic-Reboot-Time "04:30"`, a [RZ] pisze o restarcie zaraz po aktualizacji. Do sprawdzenia |
| `jail.local` | `/etc/fail2ban/jail.local` | **Wdrożony w wariancie innym niż repo** | Repo: `maxretry = 4`, `mode = aggressive`, `ignoreip` z 100.64.0.0/10. Raport: 5 prób w 10 min, dodane adresy w whitelist |
| `audit-hardening.rules` | `/etc/audit/rules.d/50-hardening.rules` | Brak danych | — |
| `docker-daemon.json` | `/etc/docker/daemon.json` | Brak danych | — |
| `../monitoring/firewall-rules.v4.snippet` | `/etc/iptables/rules.v4` | Brak danych | Reguła dla `br-monitoring` (172.30.0.1). Wg [RZ] node_exporter słucha na 172.17.0.1, więc reguła może nie pasować |

---

## 6. Rozbieżności i niepewności

1. **Repo README i monitoring nadal opisują Alertmanager i Telegram** (`oracle-ampere/README.md`, `monitoring/alertmanager/`). Decyzja użytkownika jest inna: bez Telegrama, bez Alertmanagera. Repo wymaga aktualizacji albo oznaczenia jako nieaktualne.
2. **Status pulpitu.** Wcześniejsza lista usług [WA] zakładała, że GNOME i xrdp działają. [RZ] mówi, że są wyłączone. Przyjęto [RZ].
3. **Automatyczny reboot.** [PL] ustawia `Automatic-Reboot-Time "04:30"`. [RZ] pisze o restarcie od razu po aktualizacji, a instalacja jest o 03:00 UTC. Do sprawdzenia na serwerze.
4. **Sekcje „Propozycje” i „Lista zbędnych rzeczy” w [RZ] są nieaktualne.** Mają status „jeszcze nie ruszałem”, a późniejsza sekcja „Porządki, część 2” mówi, że część z nich już zrobiono (certbot, ClamAV, OpenVAS, PostgreSQL, aznfs, lxd, wpis `/mnt/plex`). Dla tych punktów przyjęto późniejszą sekcję.
5. **Godzina usunięcia starych światów Minecrafta.** [RZ] podaje 15:00–15:05. Pamięć projektu podaje 14:03. Data (2026-12-16) jest zgodna.
6. **Adres node_exporter.** [PL] (`docker-compose.yml`, `prometheus.yml`) używa 172.30.0.1:9100 w sieci `br-monitoring`. [RZ] podaje 172.17.0.1:9100 i sieć `nginx-proxy-manager_default` dla Grafany. Wdrożony układ **różni się od repo**.
7. **Nazwa użytkownika.** PLAN i część repo używają `bulu`. Serwer używa `ubuntu` (według [RZ]). Konto `bulu` nie powstało.
8. **Whitelista Minecrafta** według raportu jest włączona przy pustej liście. Może to uniemożliwiać wejście graczom. Do potwierdzenia, czy to zamierzone.
9. **Wpisy kluczy SSH.** Klucz `claude-bot` był uszkodzony i został częściowo usunięty. Czy działa w całości, nie wiadomo.

---

## 7. Decyzje użytkownika (Oracle)

| Data | Decyzja | Źródło |
|---|---|---|
| 2026-12-16 | Logowanie SSH hasłem zostaje do czasu synchronizacji kluczy przez Bitwarden SSH agent | [RZ], [WA] |
| 2026-12-16 | Firewall pozostaje w konsoli OCI | [WA] |
| 2026-12-16 | TeamSpeak 3 zostaje bez zmian | [WA] |
| 2026-12-16 | Nieaktywne peery wg0 usunąć (najpierw backup) | [WA], [RZ] |
| 2026-12-16 | Bez Telegrama i Alertmanagera. Alerty tylko w Grafanie | [WA] |
| 2026-12-16 | Automatyczne aktualizacje codziennie o 03:00, z kernelem i restartem | [WA], [RZ] |
| 2026-12-16 | Stare światy Minecrafta (atm8, atm9, atm9tts, atm10tts, mechanical_mastery, mc_pedro) usunięte na stałe | [RZ], [WA] |
| 2026-12-16 | Projekt rozdzielony na dwa wątki: Oracle (ten dokument) i Proxmox ([proxmox.md](proxmox.md)) | [WA] |

Otwarte decyzje są w [open-todo.md](open-todo.md).
