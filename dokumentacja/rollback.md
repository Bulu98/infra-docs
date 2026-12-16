# Rollback: jak cofnąć zmiany

Stan na: 2026-12-16. Nawigacja: [README](README.md) · [oracle](oracle.md) · [proxmox](proxmox.md) · [monitoring](monitoring-grafana.md) · [changelog](changelog.md) · [otwarte punkty](open-todo.md)

Polecenia pochodzą z raportów [RZ](../oracle-ampere/serwer/ZMIANY-2026-12-16.md), [R2](../RAPORT-2026-12-16-20261216T191518-1b4b.md), [R1](../RAPORT-2026-12-16.md) i z wątku [WA]. Tam, gdzie raport nie podaje polecenia, jest napisane „brak danych w raporcie”. Nie wymyślono żadnych poleceń.

> Przed każdym cofnięciem sprawdź stan i zrób kopię. Polecenia są podane do przeczytania. Nie uruchamiaj ich bez sprawdzenia.

---

## Oracle

Kopie oryginałów: `/root/backup-20261216-claude/` na serwerze (zawiera `/etc/wireguard`, `/etc/ssh`, `/etc/apt/apt.conf.d`, `/etc/iptables`, `passwd`, `group`, `shadow`, `authorized_keys` ubuntu i opc, listę unitów, domyślny target, listę snapów, `stoneblock-backups.json` i `minecraft-stoneblock.service`).

### O-1. Klucz SSH `authorized_keys` (ubuntu)

Zmiana: usunięty uszkodzony fragment klucza `claude-bot` (linia 2). [RZ]

```bash
sudo cp /root/backup-20261216-claude/authorized_keys.ubuntu ~/.ssh/authorized_keys
```

### O-2. Konta `opc` i `hubi` zablokowane

Zmiana: hasło zablokowane, konto wygasłe, powłoka nologin. [RZ]

```bash
sudo usermod -U -e "" -s /bin/bash hubi
# dla opc:
sudo usermod -U -e "" -s /bin/sh opc
```

Uwaga: raport podaje `/bin/bash` dla `hubi` i `/bin/sh` dla `opc`. Czy to były oryginalne powłoki, nie wiadomo. Wpis w `passwd` z kopii `/root/backup-20261216-claude/` jest miarodajny.

### O-3. WireGuard `wg0`: usunięte 99 peerów

Zmiana: zostawiony aktywny peer 10.1.0.2 i sieć 10.20.0.0/24. Zmiana przez `wg syncconf`, bez restartu tunelu. [RZ]

```bash
sudo cp -a /etc/wireguard/wg0.conf.bak-20261216 /etc/wireguard/wg0.conf && sudo bash -c 'wg syncconf wg0 <(wg-quick strip wg0)'
```

### O-4. Pulpit wyłączony

Zmiana: domyślny target `multi-user.target`. Wyłączone: gdm, gnome-remote-desktop, xrdp, xrdp-sesman, cups (+ socket, path, cups-browsed), avahi (+ socket), ModemManager, rpcbind (+ socket). Snapy cups, firefox, thunderbird, chromium wyłączone. [RZ]

```bash
sudo systemctl set-default graphical.target
sudo systemctl enable --now <usługa>      # dla każdej usługi z listy powyżej
sudo snap enable <snap>                   # dla wyłączonych snapów
```

Uwaga: przywrócenie wszystkich usług wymaga osobnego polecenia dla każdej z nich. Raport nie podaje listy zbiorczej.

### O-5. Automatyczne aktualizacje

Zmiana: plik `/etc/apt/apt.conf.d/52unattended-upgrades-local` i nadpisanie timerów. [RZ]

```bash
sudo rm /etc/apt/apt.conf.d/52unattended-upgrades-local /etc/systemd/system/apt-daily*.timer.d/override.conf && sudo systemctl daemon-reload
```

### O-6. Minecraft StoneBlock 3 na koncie `minecraft`

Zmiana: przeniesienie z `~/stoneblock` do `/opt/minecraft/stoneblock`, unit `minecraft-stoneblock`. [RZ]

```bash
sudo systemctl stop minecraft-stoneblock && rm ~/stoneblock && sudo mv /opt/minecraft/stoneblock ~/ && sudo chown -R ubuntu:ubuntu ~/stoneblock && sudo cp /root/backup-20261216-claude/minecraft-stoneblock.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo systemctl start minecraft-stoneblock
```

Uwaga: polecenie nie przywraca pliku `backups/backups.json` (FTB Backups). Oryginał jest w `/root/backup-20261216-claude/stoneblock-backups.json`. Jego przywrócenie nie jest opisane w raporcie. Unit ma `ExecStop` z komendą `stop` (zapis świata). [RZ]

### O-7. Monitoring w `/opt/monitoring`

Zmiana: kontenery prometheus, grafana, node-exporter, cadvisor, blackbox. Proxy host Grafany w NPM (#22). [RZ]

```bash
cd /opt/monitoring && sudo docker compose down -v && sudo rm -rf /opt/monitoring /var/lib/node_exporter
```

Uwagi:

- `down -v` usuwa wolumeny: dane Prometheusa i Grafany (w tym ustawienia i dashboardy zmienione w UI).
- Potem usuń w NPM proxy host grafana (ręcznie, w panelu NPM). Raport nie podaje polecenia.

### O-8. `systemd-networkd-wait-online` wyłączony

Zmiana: [RZ]. **Brak danych w raporcie** dotyczących przywrócenia.

### O-9. Whitelista Minecrafta (włączona, lista pusta)

Zmiana: [RZ]. **Brak danych w raporcie** dotyczących cofnięcia.

### O-10. fail2ban: dopisany adres do `ignoreip`, jail sshd

Zmiana: [RZ]. **Brak danych w raporcie** dotyczących cofnięcia (nie ma polecenia dla Oracle).

### O-11. Usunięte pakiety i usługi (certbot, ClamAV, OpenVAS, PostgreSQL, aznfs, lxd)

Zmiana: usunięte. [RZ]

- PostgreSQL 14 i 16: „zrzut w backupie” (raport nie wskazuje pliku). **Brak danych w raporcie** dotyczących przywrócenia.
- Pozostałe: **brak danych w raporcie**. Usunięcie pakietów jest zwykle nieodwracalne bez ponownej instalacji.

### O-12. Redis i mosquitto wyłączone

Zmiana: [RZ]. **Brak danych w raporcie** dotyczących przywrócenia.

### O-13. Repozytoria APT przepięte z jammy na noble

Zmiana: [RZ]. Kopia `/etc/apt/apt.conf.d` jest w backupie, ale `sources.list` i `sources.list.d` nie są wymienione w raporcie. **Brak danych w raporcie** dotyczących przywrócenia.

### O-14. Usunięte na stałe: atm8, atm9, atm9tts, atm10tts, mechanical_mastery, mc_pedro

**Nieodwracalne.** Dane zostały usunięte za zgodą użytkownika. Brak kopii w źródłach. [RZ], [WA]

---

## Proxmox

Kopie: `/root/backup-20261216-claude/` na hoście i w LXC. Snapshoty: `pre-caps-20261216` na LXC 101 i 103.

### P-1. Jednorazowy vzdump LXC 101, 103, 105, 109

Zmiana: zstd, ok. 16 GB, w `local`. [R1], [R2]

```bash
rm /var/lib/vz/dump/*2026_12_16-20_0*
```

Uwaga: polecenie `rm` złożono z ścieżki podanej w raporcie. Raport podaje tylko „usunąć pliki”. Przed uruchomieniem sprawdź listę (`ls /var/lib/vz/dump/`).

### P-2. Auto-aktualizacje na hoście (Debian-Security)

Zmiana: skrypt `02-host-security-updates.sh`. [R1], [R2]

Cofnięcie w raporcie: „komentarz w skrypcie”. **Pełna ścieżka skryptu nie jest podana.** Odkomentowanie lub wyłączenie zadania to jedyny sposób opisany w raporcie.

### P-3. Auto-aktualizacje na LXC 101, 103, 105, 109

Zmiana: skrypt `03-lxc-unattended.sh`. [R1], [R2]

Cofnięcie w raporcie: „komentarz w skrypcie”. Ścieżka skryptu nie jest podana.

### P-4. LXC 101 i 103: usunięte uprzywilejowanie

Zmiana: usunięte `devices.allow: a`, pusty `cap.drop` i linie tty/serial. Zostawiono `/dev/dri` na 103. [R2]

Cofnięcie z raportu (dla `<id>` = 101 lub 103):

```bash
cp /root/backup-20261216-claude/lxc-caps/<id>.conf /etc/pve/lxc/
pct reboot <id>
```

Albo:

```bash
pct rollback <id> pre-caps-20261216
```

Uwaga: `pct rollback` cofa cały kontener do stanu z snapshotu. Zmiany wykonane po 16.12 (w tym dane) zostaną utracone. Wybierz wariant ostrożnie.

### P-5. Watchtower na LXC 105

Zmiana: `nickfedor/watchtower` 1.25.1 w `/root/docker/watchtower/compose.yml`. [R2]

```bash
cd /root/docker/watchtower && docker compose down
```

### P-6. fail2ban na hoście (sshd, proxmox 8006)

Zmiana: [WA]

```bash
systemctl disable --now fail2ban
```

Odblokowanie adresu (bez wyłączania): `fail2ban-client set sshd unbanip <IP>` albo dla panelu `fail2ban-client set proxmox unbanip <IP>`. [WA]

### P-7. Usunięcie 7 starych kerneli

Zmiana: [WA]. **Nieodwracalne** bez ponownej instalacji pakietów. Brak danych w raporcie o cofnięciu.

### P-8. Auto-snapshoty (`pve-autosnap`)

Zmiana: skrypt `/usr/local/sbin/pve-autosnap.sh` i timer `pve-autosnap.timer`. [WA]. **Brak danych w raporcie** dotyczących cofnięcia.

### P-9. Monitoring hosta (node_exporter, RAPL, thinpool metrics, wyłączone timery)

Zmiana: [WA]. Pliki: `/etc/tmpfiles.d/rapl-prometheus.conf`, `pve-thinpool-metrics.sh` i timer co 5 min. **Brak danych w raporcie** dotyczących cofnięcia.

### P-10. Konto `prometheus@pve` i token `monitoring`

Dodane do monitoringu. [WA]. **Brak danych w raporcie** dotyczących cofnięcia. Uwaga: usunięcie tokena wyłącza monitoring Proxmoxa w Grafanie.

---

## Co nie wymaga cofania

- Konta i tokeny `claude@pam`, `claude@pve`, `root@pam!claude-audit`, klucz `claude-audit`: **nie zmieniano** (decyzja użytkownika). [R2], [WA]
- 13 ręcznych snapshotów: **nie usuwano** (decyzja: do czasu decyzji użytkownika). [R2], [WA]
