# Dokumentacja: hardening i monitoring serwerów

Projekt obejmuje dwa hosty:

- **Oracle Cloud Ampere A1** (`bubalobobus.com`, Ubuntu 24.04 arm64, OCI Frankfurt): hardening, monitoring, usługi (Nginx Proxy Manager, Portainer, Nextcloud, TeamSpeak 3, Minecraft StoneBlock 3, WireGuard).
- **Proxmox VE 10.20.0.2** (domowy OptiPlex 3050): hardening hosta, kontenery LXC 101 (qbittorrent), 103 (jellyfin), 105 (docker01), 109 (guacamole), maszyny VM 100 (TrueNAS), 102 (HA) i 106 (prawdopodobnie testpxe), snapshoty, aktualizacje, monitoring hosta.

Dokumentacja opisuje stan na dzień **2026-12-16** (najnowszy raport z godz. ok. 19:15). Przy pisaniu nie było połączenia z serwerami, więc stan nie został sprawdzony na żywo.

**Data ostatniej aktualizacji: 2026-12-16.**

---

## Pliki

| Plik | Zawartość |
|---|---|
| [oracle.md](oracle.md) | Serwer Oracle: stan, co wdrożono 2026-12-16, usługi, status planu hardeningu, pliki konfiguracyjne, rozbieżności, decyzje |
| [proxmox.md](proxmox.md) | Proxmox 10.20.0.2: host, maszyny LXC i VM, bezpieczeństwo, snapshoty, backupy, aktualizacje, konta i tokeny, decyzje |
| [monitoring-grafana.md](monitoring-grafana.md) | Stack monitoringu (Prometheus, Grafana, node_exporter, cAdvisor, Blackbox; Loki i Alloy nie są wdrożone). Gdzie są pliki, alerty, cele, jak dodać serwer |
| [changelog.md](changelog.md) | Chronologiczna lista zmian z datami i godzinami, plus zaplanowane zadania |
| [rollback.md](rollback.md) | Polecenia cofnięcia zmian, osobno dla każdej zmiany. Tam, gdzie raport nie podaje polecenia, jest zapisane „brak danych” |
| [open-todo.md](open-todo.md) | Otwarte punkty i decyzje czekające na użytkownika |

### Źródła

| Skrót | Plik | Opis |
|---|---|---|
| [RZ] | [oracle-ampere/serwer/ZMIANY-2026-12-16.md](../oracle-ampere/serwer/ZMIANY-2026-12-16.md) | Raport zmian na serwerze Oracle |
| [R1] | [RAPORT-2026-12-16.md](../RAPORT-2026-12-16.md) | Raport Proxmox, starsza wersja (ok. 19:05) |
| [R2] | [RAPORT-2026-12-16-20261216T191518-1b4b.md](../RAPORT-2026-12-16-20261216T191518-1b4b.md) | Raport Proxmox, najnowsza wersja (ok. 19:15) |
| [PL] | [oracle-ampere/](../oracle-ampere/) | Repozytorium: README, `hardening/PLAN.md`, `hardening/files/`, `monitoring/` |
| [WA] | Wątek projektu i pamięć (`/channel_private/oracle-ampere-setup.md`) | Ustalenia z rozmów. Niezweryfikowane w plikach, o ile nie napisano inaczej |

Plik `audit-raw-2026-12-16.txt`, o którym piszą raporty, nie jest w źródłach.

---

## Stan w skrócie

**Oracle (2026-12-16):**

- Wyłączony pulpit graficzny. Usunięte: stare światy Minecrafta (dysk z 84% do 19%), certbot, ClamAV, OpenVAS, PostgreSQL, lxd.
- Minecraft przeniesiony na osobne konto `minecraft`, działa jako usługa systemd.
- Wdrożone: fail2ban, automatyczne aktualizacje z restartem o 03:00 UTC, monitoring Prometheus i Grafana (Grafana przez NPM).
- Logowanie SSH hasłem zostaje do czasu synchronizacji kluczy przez Bitwarden.
- WireGuard: usunięte 99 nieaktywnych peerów.

**Proxmox (2026-12-16):**

- LXC 101 i 103: usunięte uprzywilejowanie. Test OK.
- Jednorazowy vzdump LXC (ok. 16 GB). Nocny backup niezatwierdzony.
- Auto-aktualizacje na hoście i LXC, Watchtower na LXC 105 (docker01).
- Konta i tokeny `claude` zostają (decyzja użytkownika). 13 ręcznych snapshotów nie usuwano.

**Otwarte:** kilkadziesiąt punktów. Najważniejsze w [open-todo.md](open-todo.md).

---

## Jak czytać

- **Źródło przy każdym fakcie.** [RZ], [R1], [R2], [PL] to pliki. [WA] to wątek i pamięć, których nie sprawdzono w plikach.
- **Status zmian:** *Wdrożone*, *Niezatwierdzone*, *Otwarte*, *Decyzja*, *Zostawione (decyzja użytkownika)*, *Brak danych*. „Brak danych” znaczy, że dokumenty nie mówią. Nie znaczy, że czynności nie wykonano.
- **Różnice między raportami.** Dla Proxmoxa obowiązuje R2. R1 jest starszy i w punktach 1 i 2 nieaktualny.
- **Repo a serwer.** Pliki w `oracle-ampere/` są wzorcami. Nie wszystkie są wdrożone, a niektóre różnią się od stanu z raportu. Różnice są opisane w [oracle.md, sekcja 6](oracle.md#6-rozbieżności-i-niepewności) i w [monitoring-grafana.md, sekcja 9](monitoring-grafana.md#9-rozbieżności).
- **Sekrety.** Hasła, tokeny i klucze prywatne nie są w dokumentacji. Wskazano tylko, gdzie leżą.

---

## Najważniejsze zastrzeżenia

1. Repozytorium `oracle-ampere/` i jego README opisują Alertmanager i Telegram. Decyzja użytkownika jest inna: bez Telegrama, bez Alertmanagera, alerty tylko w Grafanie.
2. Sekcje „Propozycje” i „Lista zbędnych rzeczy” w [RZ] są nieaktualne. Późniejsza sekcja „Porządki” mówi, co już usunięto.
3. Monitoring Loki i Alloy: potwierdzone 2026-12-16, nie są wdrożone na Oracle. Repo zawiera tylko szablony.
4. Konta `claude@pam`, `claude@pve` i token `root@pam!claude-audit` zostają z decyzji użytkownika. Raport oznacza je jako ryzyko wysokie. Dokumentacja tego nie zmienia.

---

## Dokumentacja i aktualizacja

Dokument wygenerowano: **2026-12-16**.

Dokumentacja jest aktualizowana codziennie wieczorem (harmonogram Europe/Warsaw).
