# Otwarte punkty i decyzje

Stan na: 2026-12-16. Nawigacja: [README](README.md) · [oracle](oracle.md) · [proxmox](proxmox.md) · [monitoring](monitoring-grafana.md) · [changelog](changelog.md) · [rollback](rollback.md)

Legenda kolumny „Kto”: **Użytkownik** oznacza decyzję, której nie może podjąć agent. **Weryfikacja** oznacza sprawdzenie na serwerze, którego nie wykonano przy pisaniu dokumentacji.

---

## Oracle

| # | Punkt | Stan | Kto | Źródło |
|---|---|---|---|---|
| O-1 | Access List w NPM dla npm (admin NPM), docker (Portainer), pve, nas i ha. Portainer daje uprawnienia roota | Otwarte | Użytkownik (zakres), wykonanie po decyzji | [RZ], [WA] |
| O-2 | Wyłączenie logowania hasłem SSH po wdrożeniu Bitwarden SSH agent (sync kluczy) | Otwarte, zależne od Bitwarden | Użytkownik | [RZ], [WA] |
| O-3 | Propozycje SSH bez blokowania hasła: `MaxAuthTries 3`, `LoginGraceTime 30`, `X11Forwarding no`, `AllowUsers ubuntu` | Czeka na decyzję. Brak potwierdzenia wdrożenia | Użytkownik, Weryfikacja | [RZ] |
| O-4 | fail2ban: whitelista 10.1.0.0/24 i 10.2.0.0/24 oraz domowe i służbowe IP | Raport pisze „dodam”. Brak potwierdzenia | Weryfikacja | [RZ] |
| O-5 | Plik `sshd-hardening.conf` z repo wyłącza hasło i ustawia `AllowUsers bulu`. Nie kopiować bez zmian | Do przepisania, jeśli ma wejść | Użytkownik | [PL], [RZ] |
| O-6 | Plik `jail.local` z repo różni się od wdrożonego (`maxretry` 4 vs 5 w 10 min, `mode aggressive`, whitelista). Ustalić, co działa | Do sprawdzenia | Weryfikacja | [PL], [RZ] |
| O-7 | Certbot: raport w „Propozycjach” chce usunąć snap, a w „Porządkach” pisze, że usunięto. Sprawdzić | Do sprawdzenia | Weryfikacja | [RZ] |
| O-8 | Wpis `/mnt/plex` (NAS 192.168.33.253, CIFS): raport „Porządki” podaje usunięcie. Potwierdzić w fstab | Do sprawdzenia | Weryfikacja | [RZ] |
| O-9 | Redis (:6379) i mosquitto (:1883) są wyłączone. Czy potrzebne? Jeśli nie, usunąć | Otwarte. Raport prosi o potwierdzenie | Użytkownik | [RZ] |
| O-10 | Pakiety pulpitu do usunięcia (ubuntu-desktop, gnome, mesa, snapy firefox, thunderbird, chromium). Kilka GB | Propozycja | Użytkownik | [RZ] |
| O-11 | Zbędne usługi w propozycjach: colord, kerneloops, switcheroo-control, power-profiles-daemon, upower, udisks2, rtkit, accounts-daemon, wpa_supplicant, fwupd, aznfswatchdog | Propozycja, stan nieznany | Weryfikacja, Użytkownik | [RZ] |
| O-12 | Sprzątanie dysku: stare rewizje snapów (`snap set system refresh.retain=2`), stare kernele 5.15 i 6.17, `~/backup.tar`, `~/scan_result.txt`, `~/discord-music-bot.zip`, `~/download?os=windows`, obrazy Docker `*:pre-20261212` | Propozycja, stan nieznany | Użytkownik | [RZ] |
| O-13 | Pozostałe serwery gier w `~` (tmodloader, itp.). Raport: „nie działają”, do decyzji | Do decyzji | Użytkownik | [RZ] |
| O-14 | Godzina aktualizacji: 03:00 UTC czy 03:00 Europe/Warsaw. Raport proponuje `OnCalendar=*-*-* 03:00 Europe/Warsaw` | Decyzja | Użytkownik | [RZ] |
| O-15 | Restart po aktualizacji: repo ustawia 04:30, raport pisze o restarcie zaraz po aktualizacji | Do ustalenia i sprawdzenia | Weryfikacja, Użytkownik | [PL], [RZ] |
| O-16 | Boot volume backup w OCI (krok 0 planu) i polityka backupów | Brak danych w dokumentach | Weryfikacja, Użytkownik | [PL], [WA] |
| O-17 | Kroki planu bez śladu w raportach: sysctl (`99-hardening.conf`), sudoers, auditd i AIDE, Lynis, `daemon.json` Dockera, firewall `rules.v4` | Brak danych | Weryfikacja | [PL] |
| O-18 | Konto `bulu` z planu nie zostało utworzone. Serwer używa `ubuntu`. Decyzja, czy zostać przy `ubuntu` | Do decyzji | Użytkownik | [RZ], [PL] |
| O-19 | Klucz `claude-bot`: uszkodzony fragment usunięty. Czy klucz działa w całości? Klucz OCI z 2022 i klucz użytkownika zostały bez zmian. Sprzątanie kluczy | Do sprawdzenia | Weryfikacja, Użytkownik | [RZ], [WA] |
| O-20 | Whitelista Minecrafta włączona przy pustej liście. Czy gracze mogą wejść? | Do potwierdzenia | Użytkownik | [RZ] |
| O-21 | Alerty tylko w Grafanie, bez kanału powiadomień. Nikt nie dostanie powiadomienia, jeśli nie zajrzy w Grafanę | Decyzja: zostawić, czy dodać kanał (poza Telegramem) | Użytkownik | [WA] |
| O-22 | Dead man's switch (reguła `Watchdog`) nie ma odbiorcy. Healthchecks.io i Telegram są poza zakresem | Otwarte | Użytkownik | [PL], [WA] |
| O-23 | Repo ma usługę Alertmanagera, job i datasource w Grafanie. Alertmanager nie działa. Usunąć z repo lub zostawić | Do decyzji | Użytkownik | [PL], [WA] |
| O-24 | Loki i Alloy: wdrożone? Potwierdzone 2026-12-16: nie. Tylko szablony w repo | Zamknięte | — | [WA], [PL] |
| O-25 | Retencja Prometheusa: repo 30 d / 15 GB, wdrożone 15 d / 5 GB. Którą wartość zostawić | Do decyzji | Użytkownik | [PL], [RZ] |
| O-26 | Adres node_exporter: repo 172.30.0.1 (br-monitoring), raport 172.17.0.1. Reguła iptables z repo może nie pasować | Do sprawdzenia | Weryfikacja | [PL], [RZ] |
| O-27 | Repo README i PLAN opisują Telegram, healthchecks, Alertmanager i użytkownika `bulu`. Zaktualizować lub oznaczyć jako nieaktualne | Do decyzji | Użytkownik | [PL] |
| O-28 | Sekcje „Propozycje” i „Lista zbędnych” w raporcie są nieaktualne. Zdecydować, czy je poprawić | Do decyzji | Użytkownik | [RZ] |
| O-29 | Usługi wyłączone: GNOME i xrdp. Wcześniejsza lista (wątek) mówi, że działają. Potwierdzić | Do sprawdzenia | Weryfikacja | [RZ], [WA] |
| O-30 | Przeniesienie TeamSpeak 3 z emulacji `qemu-i386` na natywny serwer (TeaSpeak lub TS6 arm64). Pomysł, bez decyzji. TS3 zostaje bez zmian | Pomysł | Użytkownik | [RZ], [WA] |

---

## Proxmox

| # | Punkt | Stan | Kto | Źródło |
|---|---|---|---|---|
| P-1 | 13 ręcznych snapshotów z 11–12.12 na LXC 101, 103, 105, 109 i HA. Usunąć po nocnym backupie (raport) czy zostawić? Pamięć mówi: nie usuwać bez decyzji | Do decyzji | Użytkownik | [R2], [WA] |
| P-2 | Nocny vzdump 01:30 na NFS z TrueNAS (101, 103, 105, 109, 102). Retencja 7 dziennych i 4 tygodniowe, ok. 220 GB | Niezatwierdzony. Pamięć: nie wdrażać | Użytkownik | [R2], [WA] |
| P-3 | VM 100 (TrueNAS): dysk 4 TB `scsi2` bez `backup=0`. Wykluczyć z zadania albo dodać `backup=0`. Konfigurację TrueNAS wyeksportować z jego panelu | Otwarte (przed P-2) | Użytkownik | [R2] |
| P-4 | Logowanie dwuskładnikowe (TOTP) dla root@pam w GUI | Niezatwierdzone | Użytkownik | [R2], [WA] |
| P-5 | Firewall hosta: 22, 8006, 3128 tylko z LAN 10.20.0.0/24, VPN i WireGuard Oracle. 9100 tylko z Oracle. Ryzyko odcięcia, wdrożyć ostrożnie | Niezatwierdzony | Użytkownik | [R2] |
| P-6 | Aktualizacja hosta: 11 pakietów, w tym kernel 7.0.14-34 i pakiety PVE, `apt full-upgrade` i restart w wybranym oknie | Niezatwierdzona | Użytkownik | [R2] |
| P-7 | `kernel.kptr_restrict` = 0. Ustawić na 1 (sysctl) | Brak danych o wdrożeniu | Weryfikacja, Użytkownik | [R2] |
| P-8 | SSH hosta: root z hasłem, X11Forwarding yes, MaxAuthTries 6. Propozycja: X11 off, MaxAuthTries 3, TOTP. W każdym LXC sshd z logowaniem roota hasłem. Propozycja: wyłączyć sshd w LXC albo tylko klucze | Brak danych o wdrożeniu. fail2ban wdrożony wg pamięci | Weryfikacja, Użytkownik | [R2], [WA] |
| P-9 | Konwersja LXC 101 i 103 na unprivileged (w przyszłości) | Pomysł | Użytkownik | [R2] |
| P-10 | Konta `claude@pam`, `claude@pve`, token `root@pam!claude-audit` (privsep=0, bez wygaśnięcia) i klucz `claude-audit`. Raport oznacza ryzyko wysokie. Użytkownik zdecydował, że zostają, bo są używane z innego komputera. Do ponownej decyzji przez użytkownika | Zostawione (decyzja użytkownika) | Użytkownik | [R2], [WA] |
| P-11 | `fstrim` dla LXC 101 i 103: sprawdzić status | Do sprawdzenia | Weryfikacja | [WA] |
| P-12 | Pozostałość snapshotu `snap_vm-103-disk-0_vzdump` | Do sprawdzenia | Weryfikacja | [WA] |
| P-13 | Rola LXC 109, VM 106 i docker01 | Częściowo zamknięte: LXC 109 = guacamole, docker01 = LXC 105 (audyt 2026-12-16). VM 106 prawdopodobnie „testpxe”, do potwierdzenia | Weryfikacja | audyt 2026-12-16 |
| P-14 | Skrypty z opisu zmian (`02-host-security-updates.sh`, `03-lxc-unattended.sh`, `04-watchtower.sh`, `05-lxc-101-103-caps.sh`, `pve-autosnap.sh`) nie są w źródłach. Ich zawartość nie była sprawdzona | Brak danych | Weryfikacja | [R1], [R2], [WA] |
| P-15 | Plik `audit-raw-2026-12-16.txt`, o którym piszą raporty, nie jest w źródłach | Brak danych | Użytkownik | [R1], [R2] |
| P-16 | Obserwacja pierwszej nocy auto-aktualizacji (17.12, 03:00) i pierwszego przebiegu Watchtowera | Zaplanowane | Weryfikacja | [R2] |

---

## Wspólne

| # | Punkt | Stan | Kto | Źródło |
|---|---|---|---|---|
| W-1 | Dokumentacja jest aktualizowana codziennie wieczorem (harmonogram Europe/Warsaw). Harmonogram nie jest potwierdzony w źródłach | Do potwierdzenia | Użytkownik | [WA] |
| W-2 | Wątki Oracle i Proxmox są rozdzielone. Wszystkie zmiany na hoście Proxmox w osobnym wątku | Ustalone | — | [WA] |
