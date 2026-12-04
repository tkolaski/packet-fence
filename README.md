# PacketFence UniFi SSH Driver

![PacketFence](https://img.shields.io/badge/PacketFence-15.2-blue)
![Debian](https://img.shields.io/badge/Debian-12-red)
![Perl](https://img.shields.io/badge/Perl-Net%3A%3ASSH2-blue)
![Status](https://img.shields.io/badge/status-testing-orange)

Niezależne rozszerzenie PacketFence umożliwiające restart portu przełącznika Ubiquiti UniFi przez SSH w celu ponownego uwierzytelnienia MAC Authentication (MAB) i przypisania docelowego VLAN-u po rejestracji urządzenia w Captive Portal.

## Funkcje

- Dynamiczne adresy przełączników i mapowanie portów RADIUS.
- Weryfikacja kluczy publicznych SSH (ED25519).
- Ochrona portów infrastruktury, kontrola oznaczenia uplink oraz trybu `MAC based`.
- Konfiguracja JSON niezależna od kodu Perl.
- Integracja przez Docker i systemd bez edycji oryginalnych modułów PacketFence.
- Instalator migracyjny z kontrolą kompatybilności i sumami SHA256.

## Architektura

```mermaid
flowchart TD
 A[Urządzenie - MAB] --> B[VLAN rejestracyjny]
 B --> C[Captive Portal]
 C --> D[PacketFence ReAssignVlan]
 D --> E[UnifiSwitch.pm]
 E --> F{Weryfikacja hosta i portu}
 F -->|Dozwolony| G[SSH swctrl port restart]
 F -->|Niedozwolony| H[Blokada i log]
 G --> I[Ponowny RADIUS MAB]
 I --> J[Docelowy VLAN i DHCP]
```

## Kompatybilność

| Model | Porty | Firmware | Stan testów |
|---|---:|---|---|
| USW-Lite-8-PoE | 8 | 7.6.11.17272 | Restart przez moduł zakończony sukcesem |
| USW-24-G2 | 26 | 7.6.11.17272 | Potwierdzona składnia CLI |
| USW-Pro-Max-48-PoE | 52 | 7.6.11.17272 | Potwierdzona składnia CLI |

Pełny test automatycznej zmiany VLAN przez portal oraz mapowanie RADIUS na większych modelach wymagają potwierdzenia. Projekt nie jest oficjalnym sterownikiem producentów.

## Wymagania

- Debian 12, PacketFence 15.2.x, działające kontenery Docker i systemd.
- Uprawnienia root, Bash, Python 3, OpenSSH, narzędzia SHA256 i tar.
- Perl: Net::SSH2 (test 0.72), JSON::PP, MIME::Base64; dostępne metody `remote_hostkey` i `ext_data`.
- Dostęp TCP/22 do przełączników oraz działająca konfiguracja RADIUS, MAB, VLAN i DHCP.
- Serwer źródłowy z już zainstalowanym modułem. Zestaw skryptów nie jest samodzielnym sterownikiem dla czystej instalacji.

## Struktura repozytorium

```text
unifi-installer/
├── build-package.sh
├── install.sh
├── uninstall.sh
└── README.md
```

## Instalacja

### 1. Budowa pakietu na serwerze źródłowym

Pobierz archiwum instalatora z repozytorium lub sekcji Releases, jeśli zostało tam opublikowane. Jako root:

```bash
cd /root
tar -xzf packetfence-unifi-installer.tar.gz
cd unifi-installer
chmod 700 *.sh
./build-package.sh
```

Skrypt kopiuje rzeczywisty moduł i konfigurację z `/opt/packetfence-custom/lib`, wyłącza wszystkie przełączniki w kopii JSON i tworzy `unifi-driver-RRRRMMDD-GGMMSS.tar.gz` oraz plik `.sha256`. Nie zmienia konfiguracji źródłowej.

### 2. Przeniesienie pakietu

```bash
ARCHIVE=$(find "$PWD" -maxdepth 1 -name 'unifi-driver-*.tar.gz' | sort | tail -1)
sha256sum -c "$ARCHIVE.sha256"
scp "$ARCHIVE" "$ARCHIVE.sha256" root@NEW_SERVER:/root/
```

Zastąp `NEW_SERVER` adresem serwera docelowego. Nie publikuj wygenerowanego pakietu z rzeczywistymi adresami i topologią w publicznym repozytorium.

### 3. Weryfikacja i instalacja na serwerze docelowym

```bash
cd /root
ARCHIVE=$(find /root -maxdepth 1 -name 'unifi-driver-*.tar.gz' | sort | tail -1)
test -n "$ARCHIVE"
# Plik .sha256 zawiera ścieżkę źródłową, dlatego sprawdzamy sam skrót.
EXPECTED=$(awk 'NR==1 {print $1}' "$ARCHIVE.sha256")
printf '%s  %s\n' "$EXPECTED" "$ARCHIVE" | sha256sum -c -
tar -xzf "$ARCHIVE"
cd unifi-driver
sha256sum -c SHA256SUMS
./install.sh --check
./install.sh --dry-run
./install.sh --install
```

Weryfikuj pochodzenie pakietu niezależnie od sum kontrolnych. Instalator odmawia nadpisania istniejącego katalogu rozszerzenia lub jego drop-inów. `--check` i `--dry-run` wykonują kontrolę bez instalacji. Instalacja nie restartuje usług.

### 4. Aktywacja w oknie serwisowym

```bash
systemctl daemon-reload
for SERVICE in pfperl-api httpd.aaa httpd.portal httpd.webservices pfqueue-backend pfqueue-go radiusd-auth; do
    systemctl restart "packetfence-${SERVICE}.service" || break
done
for SERVICE in pfperl-api httpd.aaa httpd.portal httpd.webservices pfqueue-backend pfqueue-go radiusd-auth; do
    systemctl is-active "packetfence-${SERVICE}.service"
done
```

Wszystkie usługi powinny być aktywne. Restart może chwilowo przerwać uwierzytelnianie i portal.

```bash
docker exec -w /usr/local/pf pfperl-api \
  perl -Mpf::Switch::Ubiquiti::UnifiSwitch -e 'print pf::Switch::Ubiquiti::UnifiSwitch->description(), "\n"; print $INC{"pf/Switch/Ubiquiti/UnifiSwitch.pm"}, "\n";'
```

Oczekiwane: `UniFi Switch - SSH Port Bounce` oraz ścieżka w `/opt/packetfence-custom/lib`.

## Konfiguracja

Pliki rozszerzenia:

```text
/opt/packetfence-custom/
├── bin/                     # 4 wrappery generowane lokalnie
└── lib/
    ├── pf/Switch/Ubiquiti/UnifiSwitch.pm
    └── unifi/
        ├── known_hosts
        └── switches.json
```

Instalator tworzy również sześć drop-inów `90-custom-unifi.conf` dla usług pfperl-api, httpd.aaa, httpd.portal, httpd.webservices, pfqueue-backend i radiusd-auth.

### Klucze SSH

Przykład z adresem dokumentacyjnym:

```bash
IP=192.0.2.10
ssh-keyscan -t ed25519 "$IP" > /tmp/unifi-host.pub
ssh-keygen -lf /tmp/unifi-host.pub
```

Porównaj odcisk z niezależnym zaufanym źródłem. Dopiero po weryfikacji dodaj wpis do `known_hosts` (jeden klucz ED25519 na adres; nie dodawaj duplikatów). Sam `ssh-keyscan` nie uwierzytelnia hosta.

### switches.json

```json
{
    "192.0.2.10": {
        "model": "USW-Lite-8-PoE",
        "ports": 8,
        "enabled": false,
        "protected_ports": [8],
        "port_map": {"7": 7},
        "restart_interval": 5
    }
}
```

| Pole | Znaczenie |
|---|---|
| `ports` | Łączna liczba portów |
| `enabled` | Zezwolenie na obsługę SSH |
| `protected_ports` | Porty wyłączone z restartowania |
| `port_map` | Jawne mapowanie numeru RADIUS na logiczny PORT_ID |
| `port_mapping` | Opcjonalne `identity`, tylko po weryfikacji numeracji |
| `restart_interval` | Czas restartu w sekundach |

Zalecane jest jawne mapowanie wyłącznie portów dostępowych. Oznaczenie uplinku nie wykrywa wszystkich trunków. Przed ustawieniem `enabled: true` zweryfikuj topologię, klucz hosta i mapowanie portów.

```bash
python3 -m json.tool /opt/packetfence-custom/lib/unifi/switches.json
```

### GUI PacketFence

W konfiguracji Network Devices / Switches ustaw dla zweryfikowanego przełącznika:

| Parametr | Wartość |
|---|---|
| Type | UniFi Switch - SSH Port Bounce (`Ubiquiti::UnifiSwitch`) |
| Mode | Production |
| Deauthentication Method | RADIUS |
| CLI Transport | SSH |
| CLI Username / Password | Dane administracyjne UniFi |
| RADIUS Secret | Zgodny z konfiguracją UniFi |

Skonfiguruj role, VLAN-y i profile portów MAB zgodnie z lokalną siecią. Instalator nie przenosi ustawień GUI, sekretów ani bazy danych.

## Test odbiorowy

- [ ] Wszystkie usługi aktywne, moduł ładowany z właściwej ścieżki.
- [ ] Klucz SSH i numer portu RADIUS zweryfikowane.
- [ ] Porty infrastruktury wykluczone.
- [ ] Urządzenie testowe otrzymuje VLAN rejestracyjny.
- [ ] Po zalogowaniu do portalu port restartuje się automatycznie.
- [ ] Ponowny MAB przypisuje docelowy VLAN, a DHCP nadaje nowy adres bez ręcznego odłączania kabla.

## Diagnostyka

```bash
journalctl -f -n 0 | grep --line-buffered -Ei 'UniFi SSH|ReAssignVlan'
```

```bash
docker exec -w /usr/local/pf pfperl-api perl -c \
  /opt/packetfence-custom/lib/pf/Switch/Ubiquiti/UnifiSwitch.pm
```

| Komunikat | Działanie |
|---|---|
| SSH host key mismatch | Zweryfikuj klucz hosta; nie wyłączaj kontroli |
| SSH authentication failed | Sprawdź dane CLI w PacketFence |
| Switch is disabled | Sprawdź `enabled` |
| No mapping for RADIUS port | Zweryfikuj mapowanie portu |
| Port is protected / marked as uplink | Nie restartuj portu infrastruktury |
| Port is not in MAC based mode | Sprawdź profil portu |
| Cannot locate UnifiSwitch.pm | Sprawdź PERL5LIB i montowanie Docker |

## Deinstalacja

Najpierw zmień typ wszystkich przełączników korzystających z rozszerzenia na `Generic`. W oknie serwisowym, w katalogu `unifi-driver`:

```bash
./uninstall.sh --confirm-generic
```

Skrypt zachowuje kopię i usuwa drop-iny. Zrestartuj usługi jak w sekcji aktywacji. Dopiero po potwierdzeniu poprawnego działania można przenieść `/opt/packetfence-custom` do archiwum.

## Ograniczenia i bezpieczeństwo

- Instalator nie obsługuje aktualizacji istniejącej instalacji. Skrypty wymagają testu na serwerze docelowym.
- Po aktualizacji PacketFence sprawdź zgodność wrapperów, modułu i konfiguracji systemd.
- Nie publikuj produkcyjnych `switches.json`, `known_hosts`, haseł, sekretów RADIUS ani logów zawierających dane użytkowników.
- SHA256 kontroluje integralność, ale nie jest podpisem cyfrowym.
- Użycie SSH i nieoficjalnego rozszerzenia może mieć wpływ na wsparcie producenta. Wdrażaj w środowisku testowym i w oknie serwisowym.

## Licencja

Licencja projektu nie została jeszcze określona. Przed publiczną dystrybucją sprawdź warunki licencyjne PacketFence i dodaj odpowiedni plik `LICENSE`.
