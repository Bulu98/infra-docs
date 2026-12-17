# Changelog: chronologia zmian

Stan na: 2026-12-16. Nawigacja: [README](README.md) · [oracle](oracle.md) · [proxmox](proxmox.md) · [monitoring](monitoring-grafana.md) · [rollback](rollback.md) · [otwarte punkty](open-todo.md)

Kolejność: data, potem godzina z raportu. Gdy raport nie podaje godziny, wpisano „brak danych” i kolejność z raportu. Czas w raportach Oracle to UTC+1 (zima), chyba że napisano inaczej. Serwer Oracle pracuje w UTC.

Oznaczenia źródeł: [RZ](../oracle-ampere/serwer/ZMIANY-2026-12-16.md) (Oracle), [R1](../RAPORT-2026-12-16.md) (Proxmox, 19:05), [R2](../RAPORT-2026-12-16-20261216T191518-1b4b.md) (Proxmox, 19:15), [PL](../oracle-ampere/) (repo), [WA] (wątek i pamięć). Szczegóły w [README](README.md#jak-czytać).

---

## 2026-12-16

### Oracle (bubalobobus.com)

| Godzina | Zmiana | Status | Źródło |
|---|---|---|---|
| brak danych (przed 13:23) | Audyt serwera tylko do odczytu, plan hardeningu (etapy 0 i 1 zaproponowane) | Wykonany | [WA], [PL] |
| brak danych (przed 13:23) | Backup oryginałów do `/root/backup-20261216-claude/` | Wykonany | [RZ] |
| brak danych (przed 13:23) | `authorized_keys` ubuntu: usunięty uszkodzony fragment klucza `claude-bot` | Wykonany | [RZ] |
| brak danych (przed 13:23) | Konta `opc` i `hubi` zablokowane (hasło, wygaśnięcie, nologin) | Wykonany | [RZ] |
| brak danych (przed 13:23) | WireGuard `wg0`: usunięte 99 nieaktywnych peerów, `wg syncconf` bez restartu tunelu, `chmod 600` na `.conf` | Wykonany | [RZ] |
| brak danych (przed 13:23) | Pulpit wyłączony (`multi-user.target`), usługi graficzne i drukowanie wyłączone, snapy przeglądarek i pakietów biurowych wyłączone (nie usunięte) | Wykonany | [RZ] |
| brak danych (przed 13:23) | Automatyczne aktualizacje: `52unattended-upgrades-local`, instalacja 03:00 UTC, z restartem. Test na sucho OK | Wykonany | [RZ] |
| 13:23–13:28 | Minecraft StoneBlock 3 przeniesiony na konto `minecraft` (`/opt/minecraft`), usługa `minecraft-stoneblock`, konsola `mc-console`. Przerwa ok. 4 min | Wykonany | [RZ] |
| brak danych (po 13:28) | Monitoring Prometheus i Grafana w `/opt/monitoring`. Grafana przez NPM (proxy host #22) | Wykonany | [RZ], [WA] |
| 14:03 (pamięć) | Usunięcie starych serwerów MC (w tym atm8 i atm9) za zgodą użytkownika. Whitelista MC włączona | Wykonany | [WA] |
| 15:00–15:05 | `systemd-networkd-wait-online` wyłączony. Dopisany jeden adres IP do `ignoreip` fail2ban. Whitelista MC włączona (lista pusta) | Wykonany | [RZ] |
| 15:00–15:05 | Usunięte na stałe: `~/atm9`, `~/atm8`, `~/atm9tts`, `~/atm10tts`, `~/mechanical_mastery`, `~/mc_pedro`. Dysk z 84% do 19% | Wykonany, nieodwracalne | [RZ] |
| przed 15:00 (sekcja „Wcześniej”) | Usunięte: certbot (snap), wpis `/mnt/plex` w fstab, ClamAV, OpenVAS, PostgreSQL 14 i 16 (zrzut w backupie), aznfs, lxd. Redis i mosquitto wyłączone. Repozytoria APT przepięte na noble. fail2ban włączony | Wykonany | [RZ] |

Uwaga: sekcje „Propozycje” i „Lista zbędnych rzeczy” w [RZ] nie były aktualizowane. Mówią, że część rzeczy jeszcze nie była ruszana. Stan przyjęto z późniejszej sekcji „Porządki”.

### Proxmox (10.20.0.2)

| Godzina | Zmiana | Status | Źródło |
|---|---|---|---|
| ok. 19:05 (R1) | Raport audytu i hardeningu, pierwsza wersja | Wykonany | [R1] |
| ok. 20:00 wg nazwy pliku | Jednorazowy vzdump LXC 101, 103, 105 i 109 (zstd, ok. 16 GB) do `local`. Raport R1 z 19:05 już podaje go jako wykonany, więc godzina z nazwy pliku może być w innej strefie | Wykonany | [R1], [R2] |
| brak danych (do 19:05) | Unattended-upgrades na hoście (tylko Debian-Security, instalacja 03:00, bez restartu, bez PVE i kernela) | Wdrożony | [R1], [R2] |
| brak danych (do 19:05) | Unattended-upgrades na LXC 101, 103, 105 i 109 (security + updates, 03:00, bez restartu) | Wdrożony | [R1], [R2] |
| brak danych (do 19:05) | Watchtower (`nickfedor/watchtower` 1.25.1) na LXC 105, 03:00 Europe/Warsaw, cleanup. Pomija samba i netbootxyz | Wdrożony | [R1], [R2] |
| 19:05–19:15 | LXC 101 i 103: usunięte `devices.allow: a`, pusty `cap.drop` i linie tty/serial. Zostawiono `/dev/dri` (103) i CIFS. Snapshot `pre-caps-20261216` przed zmianą. Test: QSV, CIFS i WWW OK | Wykonany | [R2], [WA] |
| do 19:20 (pamięć) | fail2ban na hoście: jail sshd i proxmox (8006), wyjątki 10.20.0.0/24 i 10.10.0.0/24 | Wdrożony wg pamięci | [WA] |
| do 19:20 (pamięć) | Usunięto 7 starych kerneli. Zostają 7.0.14-33, 7.0.14-25, 6.17.13-21, 6.14.11-9, 6.14.8-2 | Wykonany wg pamięci | [WA] |
| do 19:20 (pamięć) | Auto-snapshoty: skrypt `pve-autosnap.sh` i timer 02:45 (Europe/Warsaw). LXC 101, 103, 105, 109 i VM 102, retencja 7, pierwszy zestaw `auto_20261216` | Wdrożony wg pamięci | [WA] |
| do 19:20 (pamięć) | Monitoring hosta: node_exporter, collectors, `nvme-cli`, `rapl-prometheus.conf`, timery ipmi i mellanox wyłączone, `pve-thinpool-metrics` co 5 min | Wdrożony wg pamięci | [WA] |
| do 19:20 (pamięć) | Konta `claude` i token `root@pam!claude-audit` zostają. Decyzja użytkownika | Decyzja | [WA], [R2] |
| do 19:20 (pamięć) | 13 ręcznych snapshotów z 11–12.12 nie usuwać bez decyzji | Decyzja | [WA] |

---

## Zaplanowane (jeszcze nie wykonane)

| Kiedy | Co | Źródło |
|---|---|---|
| 2026-12-17, 03:00 | Pierwsza noc auto-aktualizacji na Proxmoxie: host (6 pakietów security), LXC 103 (ok. 30 pakietów), LXC 101, 105, 109 (po kilka). Pierwszy przebieg Watchtowera | [R2] |
| Każda noc, 02:45 | Auto-snapshoty (`pve-autosnap.timer`) | [WA] |
| Każda noc, 03:00 UTC | Oracle: pobieranie aktualizacji 02:00–02:30, instalacja 03:00 UTC, z restartem | [RZ] |

Po zmianach ze statusem „do decyzji” zobacz [open-todo.md](open-todo.md).

## 2026-12-16 (wieczór, aktualizacja z wątków)

### Oracle (wątek „Oracle: hardening serwera”)
- Drugi pakiet hardeningu (zatwierdzony przez użytkownika: punkty 4 i 5): nocne aktualizacje przestawione z 03:00 UTC na 03:00 Europe/Warsaw; swap 4 GB (niski swappiness); SSH: 3 próby, LoginGraceTime 30 s, bez X11, `AllowUsers ubuntu` (logowanie hasłem nadal działa); sysctl; usunięcie pozostałości pulpitu (GNOME, xrdp, CUPS, LibreOffice, snapy przeglądarek) i starych obrazów Dockera; limity logów Dockera.
- Restart Dockera zaplanowany jednorazowo na 02:30 Europe/Warsaw (ok. 1 min przerwy).
- Kopie oryginałów: `/root/backup-20261216-claude/pre-hardening2/`.
- Dysk zajęty w 21%.
- Nie zrobione: backup boot volume w OCI (czeka na użytkownika), zamknięcie portu 10011 (TS3 ServerQuery) w Security List, usunięcie starych kluczy SSH (użytkownik zdecydował: nie usuwać, służą do logowania z innych zaufanych stacji).
- Access Lists w NPM: użytkownik zdecydował je zignorować na razie.

### Proxmox (wątek „Proxmox domowy: hardening i LXC”)
- Usunięto stare ręczne snapshoty z 11–12.12 (10 szt.) oraz stare backupy z lutego i października (8 szt., ok. 33 GB). Zostały dzisiejsze snapshoty `auto_` i dzisiejszy backup LXC. Na dysku lokalnym 60 GB wolne.
- Nocny harmonogram na hoście: 02:45 snapshoty (`pve-autosnap`), 03:00 poprawki bezpieczeństwa i Watchtower, 03:30 aktualizacja pakietów Proxmoxa i kernela z restartem hosta (zadanie na hoście, log `/var/log/pve-night-upgrade.log`). Pierwszy przebieg 17.12. Próbny przebieg: 12 pakietów.
- Korekta: snapshot `pre-caps-20261216` NIE nadaje się do cofnięcia zmian LXC 101/103 (skrypt nadpisał jego wpis w konfiguracji, resztki usunięto). Cofnięcie możliwe przez kopię konfiguracji w `/root/backup-20261216-claude/lxc-caps/`.
- Do sprawdzenia rano 17.12: wynik nocnych snapshotów i aktualizacji (wątek zapowiedział sprawdzenie po powrocie użytkownika).

### Grafana / UniFi (wątek „Grafana: monitoring i dodanie UniFi”)
- Dodano monitoring sieci domowej: unpoller w LXC 105 (docker01), odczyt z UDM Pro (10.10.0.1) kontem tylko do odczytu. Prometheus na Oracle pobiera dane co 30 s przez wg0.
- Stan w chwili wpisu: target UP, 34 klienty, 2 switche, 2 AP.
- Dashboardy w folderze „Sieć domowa UniFi” w Grafanie (6 szt.). Alert `UnifiPollerDown`.
- Część paneli może być pusta (liczniki LAN UDM i DPI, firmware nie udostępnia metryk).

### Portal dokumentacji (wątek „Postawić portal dokumentacji docs.bubalobobus.com”)
- Portal działa na Oracle (kontenery docs-web i docs-builder), dostęp z uwierzytelnieniem.
- Synchronizacja dokumentacji: od wieczora z repo `Bulu98/infra-docs` (katalog `dokumentacja/`, pobieranie co 5 min przez docs-sync). Pierwsze uruchomienie błędem „Permission denied (publickey)” do momentu dodania klucza; obecnie działa (wg koordynatora).
- Dokumentacja wysłana do repo: commit 780cd33.

### Harmonogram aktualizacji dokumentacji
- Wieczorna aktualizacja o 20:07 (Europe/Warsaw). Pierwszy przebieg 16.12 zakończył się bez zmian w repo. Od 17.12 zapisuje log w `log-aktualizacji.md`.
