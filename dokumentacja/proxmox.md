# Proxmox VE 10.20.0.2 (domowy OptiPlex 3050)

Stan na: 2026-12-16 (ok. 19:15, najnowszy raport). Nawigacja: [README](README.md) · [oracle](oracle.md) · [monitoring](monitoring-grafana.md) · [changelog](changelog.md) · [rollback](rollback.md) · [otwarte punkty](open-todo.md)

Oznaczenia źródeł: patrz [README, sekcja „Jak czytać”](README.md#jak-czytać). Skrót **[R1]** oznacza starszy raport (19:05), **[R2]** najnowszy raport (19:15), **[WA]** wątek projektu i pamięć (niezweryfikowane w plikach). Dla punktów, w których R1 i R2 się różnią, obowiązuje R2.

Plik surowego audytu `audit-raw-2026-12-16.txt`, o którym piszą raporty, nie jest w źródłach.

> Wszystko o Proxmoxie prowadzi osobny wątek. Ta dokumentacja go opisuje. Sekretów (haseł, tokenów, kluczy prywatnych) tu nie ma. Wskazano tylko, gdzie leżą.

---

## 1. Host

| Parametr | Wartość | Źródło |
|---|---|---|
| Adres | 10.20.0.2 (LAN 10.20.0.0/24) | [R2], [WA] |
| Sprzęt | OptiPlex 3050 | [WA] |
| Dostęp z zewnątrz | Przez WireGuard `wg0` na Oracle (peer 10.20.0.0/24) | [WA], [RZ](../oracle-ampere/serwer/ZMIANY-2026-12-16.md) |
| Storage `local` | pve-root, ten sam NVMe. 31 GB wolne po jednorazowym backupie, ok. 64 GB po usunięciu starych dumpów | [R2] |
| Storage `local-lvm` | Thin pool na NVMe, ok. 640 GB wolne. Nie przyjmuje plików vzdump. Tu leżą snapshoty | [R2], [WA] |
| TrueNAS `main_pool` | Osobny dysk SSD 4 TB (w pamięci: 3,62 TB), ok. 419 GB wolne | [R2], [WA] |
| Firewall hosta | **Wyłączony** (niezatwierdzona zmiana) | [R2] |

---

## 2. Maszyny

| ID | Nazwa / rola | Typ | Stan i uwagi | Źródło |
|---|---|---|---|---|
| 100 | TrueNAS | VM | Dysk 4 TB (`scsi2`) przekazany (passthrough) bez `backup=0`. Zadanie vzdump musiałoby to pominąć | [R2], [WA] |
| 101 | qbittorrent | LXC | Był uprzywilejowany. Zmieniony (patrz [sekcja 6](#6-audyt-i-stan-punktów-z-raportu)). Snapshot `pre-caps-20261216` | [R2], [WA] |
| 102 | HA (skrót z raportu, prawdopodobnie Home Assistant) | VM | Snapshoty z 11–12.12. Ok. 3 GB w backupie | [R2] |
| 103 | jellyfin | LXC | Był uprzywilejowany. Zostawiono dostęp do `/dev/dri` (iGPU, QSV działa) i montowania CIFS. Snapshot `pre-caps-20261216` | [R2], [WA] |
| 105 | docker01: host Dockera, Debian 13, 9 kontenerów (Watchtower w `/root/docker/watchtower`) | LXC | Usługi kontenerowe. Watchtower pomija samba i netbootxyz | [R2], [WA], audyt 2026-12-16 |
| 106 | Prawdopodobnie VM „testpxe” (widoczna w pve-exporter). Brak potwierdzenia z konfiguracji | VM | Maszyna testowa PXE | [WA], audyt 2026-12-16 |
| 109 | guacamole, Debian 13 | LXC | Uwzględniony w backupie i w auto-aktualizacjach | [R2], [WA], audyt 2026-12-16 |
| docker01 | Nazwa hosta Dockera, to LXC 105 | — | audyt 2026-12-16 |

---

## 3. Bezpieczeństwo hosta i kontenerów

### 3.1 fail2ban (wdrożony wg pamięci)

- Jail `sshd`: 5 nieudanych prób w 10 min.
- Jail `proxmox` (panel 8006): 3 próby w 2 dniach.
- `ignoreip`: 10.20.0.0/24, 10.10.0.0/24, 127.0.0.0/8.
- Czas blokady: od 1 h, maksymalnie tydzień.
- Odblokowanie i wyłączenie: [rollback.md](rollback.md#proxmox).

Źródło: [WA]. Raport [R2] (punkt 5) zalecał fail2ban, ale nie opisuje jego wdrożenia.

### 3.2 Ustalenia audytu z [R2] i ich status

| # | Waga | Ustalenie | Status | Źródło |
|---|---|---|---|---|
| 1 | Wysoka | LXC 101 i 103 uprzywilejowane (`devices.allow: a`, pusty `cap.drop`) | **Zrobione.** Usunięto `devices.allow: a`, pusty `cap.drop` (wróciła domyślna lista) oraz linie tty/serial. Test: QSV w jellyfin działa, CIFS działa, WWW zwraca 200. Konwersja na unprivileged – później | [R2], [WA] |
| 2 | Wysoka | Token `root@pam!claude-audit` z privsep=0 i bez wygaśnięcia; konta `claude@pam`, `claude@pve`, klucz `claude-audit` | **Zostawione. Decyzja użytkownika** (konta są używane z innego komputera). Patrz [sekcja 5](#5-konta-i-tokeny) | [R2], [WA] |
| 3 | Wysoka | Brak harmonogramu backupów | Jednorazowy vzdump wykonany. Nocny backup: **niezatwierdzony** | [R2], [WA] |
| 4 | Wysoka | VM 100, dysk `scsi2` bez `backup=0` | **Otwarte.** Dotyczy tylko nocnego backupu | [R2] |
| 5 | Średnia | SSH hosta: root z hasłem, X11Forwarding yes, MaxAuthTries 6, 2FA dla root@pam w GUI, sshd w każdym LXC z logowaniem roota | fail2ban wdrożony [WA]. Reszta: **brak danych**. 2FA: **niezatwierdzone** | [R2], [WA] |
| 6 | Średnia | Firewall hosta wyłączony; rpcbind (111) i spiceproxy (3128) na wszystkich interfejsach | **Niezatwierdzone.** Propozycja: 22, 8006, 3128 tylko z LAN, VPN i WireGuard Oracle; 9100 tylko z Oracle | [R2], [WA] |
| 7 | Średnia | 11 oczekujących pakietów, w tym kernel 7.0.14-34 i pakiety PVE | **Niezatwierdzone.** Propozycja: `apt full-upgrade` i restart w wybranym oknie | [R2] |
| 8 | Niska | 13 ręcznych snapshotów LVM z 11–12.12 na LXC 101/103/105/109 i HA | **Do decyzji użytkownika.** Nie usuwać bez decyzji | [R2], [WA] |
| 9 | Niska | `kernel.kptr_restrict = 0` | Brak danych o wdrożeniu | [R2] |

### 3.3 Monitoring hosta (wdrożony wg pamięci)

- Konto `prometheus@pve` z rolą PVEAuditor oraz token `monitoring` z privsep=0. Sekret leży w `/opt/monitoring/pve/` na Oracle.
- `prometheus-node-exporter`, collectors i `nvme-cli` na `10.20.0.2:9100`.
- `/etc/tmpfiles.d/rapl-prometheus.conf` (dostęp do metryk RAPL).
- Wyłączone timery ipmi i mellanox.
- `pve-thinpool-metrics.sh` z timerem co 5 min (zapis do textfile collectora node_exportera).
- Alerty w Grafanie: zajętość thin poola ponad 80%, brak snapshotu z ostatnich 26 h, błąd skryptu.

Źródło: [WA]. Brak tych plików w repo. Port 9100 w [R2] miał być ograniczony do Oracle, ale ta zmiana nie jest zatwierdzona. Stan firewalla dla 9100 nie jest znany.

---

## 4. Snapshoty, backupy i aktualizacje

### 4.1 Snapshoty

| Zestaw | Obiekty | Gdzie | Status | Źródło |
|---|---|---|---|---|
| Ręczne, z 11–12.12 | 13 snapshotów LXC 101/103/105/109 i HA | `local-lvm` | Do decyzji użytkownika. Nie usuwać bez decyzji | [R2], [WA] |
| `pre-caps-20261216` | LXC 101 i 103 | `local-lvm` | Zrobiony przed zmianą uprawnień | [R2], [WA] |
| Auto `auto_YYYYMMDD` | LXC 101/103/105/109 i VM 102 | `local-lvm` | Wdrożony wg pamięci. Skrypt `/usr/local/sbin/pve-autosnap.sh`, timer `pve-autosnap.timer` o 02:45 (Europe/Warsaw), retencja 7, pierwszy zestaw `auto_20261216` | [WA] |
| Pozostałość `snap_vm-103-disk-0_vzdump` | Dysk obiektu 103 (LXC jellyfin; nazwa LVM z przedrostkiem `vm-`) | — | Do sprawdzenia, wg pamięci | [WA] |

Snapshoty są trzymane na `local-lvm`. Backup vzdump na NFS z TrueNAS nie jest zatwierdzony. Pamięć mówi: nie wdrażać bez zatwierdzenia.

### 4.2 Backupy

| Co | Gdzie | Status | Źródło |
|---|---|---|---|
| Jednorazowy vzdump LXC 101/103/105/109, zstd, ok. 16 GB | `local` → `/var/lib/vz/dump/*2026_12_16-20_0*` | Wykonany 2026-12-16 | [R1], [R2] |
| Stare ręczne dumpy z lutego i października (w tym dla usuniętych LXC 104/107/108, ok. 33 GB) | `local` | Istnieją. Brak harmonogramu | [R2] |
| Nocny vzdump 01:30 na NFS z TrueNAS (101, 103, 105, 109, 102; retencja 7 dziennych i 4 tygodniowe, ok. 220 GB) | NFS, TrueNAS | **Propozycja, niezatwierdzona** | [R2], [WA] |
| Konfiguracje sprzed zmian | `/root/backup-20261216-claude/` na hoście i w LXC (`lxc-caps/`) | Wykonane | [R1], [R2] |

Rozmiar nocnego backupu bez TrueNAS: 16,3 GB dla LXC 101/103/105/109 i ok. 3 GB dla HA (VM 102), razem ok. 20 GB na noc ([R2]).

### 4.3 Aktualizacje

| Obiekt | Zakres | Harmonogram | Restart | Status | Źródło |
|---|---|---|---|---|---|
| Host PVE | unattended-upgrades, tylko Debian-Security. Bez pakietów PVE i kernela | pobranie 02:30, instalacja 03:00 | nie | Wdrożone (skrypt `02-host-security-updates.sh`) | [R1], [R2] |
| LXC 101, 103, 105, 109 | unattended-upgrades, security + updates | 03:00 | nie | Wdrożone (skrypt `03-lxc-unattended.sh`) | [R1], [R2] |
| Docker na LXC 105 | Watchtower, obraz `nickfedor/watchtower` 1.25.1, cleanup. Pomija samba i netbootxyz | 03:00 Europe/Warsaw | — | Wdrożone (`/root/docker/watchtower/compose.yml`, skrypt `04-watchtower.sh`) | [R2], [WA] |
| Kernel i pakiety PVE | 11 oczekujących pakietów, kernel 7.0.14-34 | — | tak | **Niezatwierdzone** | [R2] |

Uwagi:

- Oryginalny `containrrr/watchtower` jest zarchiwizowany od 12.2025 i nie działa z Dockerem 29+. Dlatego użyto forka.
- Zewnętrzne repozytoria (jellyfin, docker-ce) nie są aktualizowane automatycznie.
- Pierwsza noc (17.12, 03:00) zainstaluje: 6 pakietów security na hoście, ok. 30 pakietów na 103 (jellyfin) i po kilka na 101, 105 i 109 ([R2]).
- Kernele (wg pamięci): usunięto 7 starych. Zostają 7.0.14-33, 7.0.14-25, 6.17.13-21, 6.14.11-9 i 6.14.8-2 ([WA]).

---

## 5. Konta i tokeny

Tylko nazwy i role. Wartości sekretów nie są tu zapisywane.

| Konto / token | Typ | Opis | Status | Źródło |
|---|---|---|---|---|
| `root@pam!claude-audit` | token API | privsep=0, czyli pełne uprawnienia roota. Bez daty wygaśnięcia. Raport oznaczył to jako ryzyko wysokie | **Zostawiony. Decyzja użytkownika**, bo jest używany z innego komputera | [R2], [WA] |
| `claude@pam` | konto PAM | Wg raportu bez konta Linux i bez ACL, martwy | **Zostawiony. Decyzja użytkownika** | [R2], [WA] |
| `claude@pve` + token `audit` | konto PVE + token | Rola PVEAuditor | **Zostawiony. Decyzja użytkownika** | [R2], [WA] |
| klucz `claude-audit` w `authorized_keys` | klucz SSH | Konto hosta | **Zostawiony. Decyzja użytkownika** | [R2], [WA] |
| `prometheus@pve` + token `monitoring` | konto PVE + token | Rola PVEAuditor, privsep=0. Sekret w `/opt/monitoring/pve/` na Oracle | Działa (monitoring) | [WA] |
| klucz `id_ed25519` użytkownika | klucz SSH publiczny | w `/etc/pve/priv/authorized_keys` | Działa | [WA] |

Konta `claude` zostają. Użytkownik zdecydował, że są potrzebne. Dokument tego nie zmienia i nie rekomenduje usunięcia.

---

## 6. Audyt i stan punktów z raportu

Tu są zmiany wykonane 2026-12-16. Pełna lista jest w [changelog.md](changelog.md).

| Obszar | Stan | Źródło |
|---|---|---|
| LXC 101 i 103: usunięte uprzywilejowanie | Wdrożone (19:05–19:15) | [R2], [WA] |
| Auto-aktualizacje hosta i LXC | Wdrożone | [R1], [R2] |
| Watchtower na LXC 105 | Wdrożone | [R1], [R2] |
| Jednorazowy vzdump | Wykonany | [R1], [R2] |
| Auto-snapshoty (pve-autosnap) | Wdrożone wg pamięci | [WA] |
| fail2ban | Wdrożony wg pamięci | [WA] |
| Monitoring hosta i textfile collector | Wdrożony wg pamięci | [WA] |
| Usunięcie 7 starych kerneli | Wykonane wg pamięci | [WA] |
| Firewall hosta | Niezatwierdzony | [R2] |
| 2FA dla root@pam w GUI | Niezatwierdzone | [R2], [WA] |
| Nocny vzdump na NFS | Niezatwierdzony | [R2], [WA] |
| Pełna aktualizacja hosta z restartem | Niezatwierdzona | [R2] |
| Usunięcie 13 ręcznych snapshotów | Do decyzji użytkownika | [R2], [WA] |
| Usunięcie kont i tokenów `claude` | Odrzucone (decyzja: zostają) | [R2], [WA] |
| `kptr_restrict` | Brak danych | [R2] |
| fstrim dla LXC 101 i 103 | Brak danych (wg pamięci do sprawdzenia) | [WA] |

---

## 7. Rozbieżności

1. **R1 i R2 różnią się w punktach 1 i 2 audytu.** W R1 LXC uprzywilejowane były do zrobienia, a tokeny do usunięcia. W R2 LXC są zrobione, a tokeny zostają z decyzji użytkownika. Obowiązuje R2.
2. **Pojemność TrueNAS.** R2 podaje dysk 4 TB, a wątek (WA) pool `main_pool` 3,62 TB. Prawdopodobnie to te same wielkości w różnych jednostkach (TB i TiB), ale nie potwierdzono.
3. **VM 106.** Prawdopodobnie „testpxe”, potwierdzenie z konfiguracji nie zostało wykonane. docker01 to LXC 105 (potwierdzone w audycie 2026-12-16).
4. **Auto-snapshoty, kernele, monitoring hosta** są w pamięci, nie w plikach. Brak też skryptów (`pve-autosnap.sh`, `02-host-security-updates.sh`, `03-lxc-unattended.sh`, `04-watchtower.sh`, `05-lxc-101-103-caps.sh`) w źródłach. Ich zawartość nie była sprawdzona.
5. **Godzina jednorazowego vzdumpa.** Nazwa pliku ma `20_0`, czyli ok. 20:00. R1 z 19:05 podaje go już jako wykonany. Możliwe, że godzina dotyczy innej strefy czasu.

---

## 8. Decyzje użytkownika (Proxmox)

| Data | Decyzja | Źródło |
|---|---|---|
| 2026-12-16 | Konta i token `claude` (`claude@pam`, `claude@pve`, `root@pam!claude-audit`) zostają. Używane z innego komputera | [R2], [WA] |
| 2026-12-16 | Uprzywilejowanie LXC 101 i 103 usunąć. iGPU dla 103 zostaje | [WA], [R2] |
| 2026-12-16 | Snapshoty trzymać na `local-lvm`. Backup NFS niezatwierdzony | [WA] |
| 2026-12-16 | 13 ręcznych snapshotów nie usuwać bez decyzji | [WA] |
| 2026-12-16 | Osobny wątek dla Proxmoxa, osobny od Oracle | [WA] |

Otwarte punkty: [open-todo.md](open-todo.md).
