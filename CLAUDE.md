# CLAUDE.md — Projekt Optyk

## Archiwum sesji
Pełna historia rozmów: `sesje/YYYY-MM-DD.txt`

## OBOWIĄZKOWE na starcie każdej sesji
- Odczytaj WSZYSTKIE pliki z `sesje/` (od najnowszego wstecz) — żeby znać pełny kontekst
- Utwórz (lub dopisz do istniejącego) plik `sesje/YYYY-MM-DD.txt` z dzisiejszą datą
- Zapisz w nim krótkie podsumowanie stanu z poprzedniej sesji i listę DO ZROBIENIA
- Zapisuj NA BIEŻĄCO każdą wymianę — nie czekaj na koniec sesji

## Format wpisu
```
[HH:MM] UŻYTKOWNIK: ...
[HH:MM] ASYSTENT: ...
```

## Na końcu sesji
Dodaj sekcję `DO ZROBIENIA NASTĘPNA SESJA` z listą otwartych punktów.

---

## Opis projektu
Aplikacja desktopowa dla gabinetu optycznego. Python + CustomTkinter + MySQL.
Zarządza klientami, zleceniami na okulary, badaniami wzroku, magazynem i kasą fiskalną.

## Uruchomienie
- Windows: `start.bat` (wywołuje `python main.py`)
- Linux: `start.sh`
- Config: `%APPDATA%\oqulary\config.json` — klucz `db_password` (nie `db_pass`!)

## Baza danych
- PROD: MySQL, baza `oqulary`, serwer GABINET (LAN 192.168.1.104 / ZeroTier 10.147.230.186)
- TEST: baza `oqulary_test` — domyślna podczas developmentu
- **Nigdy nie zmieniaj struktury bazy bez pytania użytkownika**
- `db.py`: `TRYB = 'TEST'` domyślnie, funkcja `przelacz_tryb()`
- `main.py`: wskaźnik PROD/TEST w pasku bocznym (czerwony=PROD, pomarańczowy=TEST)

## Architektura — pliki

| Plik | Opis |
|------|------|
| `main.py` | MainWindow, sidebar, routing modułów |
| `db.py` | połączenie z bazą, TRYB PROD/TEST |
| `login.py` | ekran logowania |
| `modul_klienci.py` | lista klientów, dynamiczne filtrowanie |
| `panel_klienta.py` | historia zleceń i badań klienta |
| `formularz_zlecenia.py` | nowe zlecenie, DialogPara, DialogWybierzSoczewke |
| `formularz_badania.py` | nowe badanie wzroku |
| `modul_zlecenia.py` | lista wszystkich zleceń |
| `modul_slowniki.py` | słowniki / tabele administracyjne |
| `modul_admin.py` | połączenie z bazą, tabele admin |
| `modul_magazyn.py` | magazyn (3 taby: soczewki do zleceń, przyjęcia, korekty) |
| `modul_kasa.py` | ekran główny — stan towaru, import z kasy fiskalnej |
| `utils.py` | UI_FONT, zmaksymalizuj(), helpers cross-platform |
| `kasa/aclas_protocol.py` | komunikacja TCP z kasą ACLAS |
| `kasa/aclas_parser.py` | parsowanie danych fiskalnych |
| `kasa/aclas_import.py` | import paragonów do bazy |

## Przepływ użytkownika
- `main.py` → domyślny widok: `ModulKasa`
- Sidebar: Kasa (Alt+S), Klienci (Alt+K), Zlecenia (Alt+Z), Magazyn (Alt+M), Słowniki (Alt+W), Administracja (Alt+A)
- Klienci → PanelKlienta → FormularzZlecenia / FormularzBadania
- FormularzZlecenia → DialogPara → DialogWybierzSoczewke / DialogWybierzAsortyment

## Kluczowe tabele bazy
```
t_dane_klienta          — klienci
t_badania               — wizyty/badania
t_badania_wyniki        — wyniki badań (sph, cyl, os, add, vis)
s_rodzaje_wyników       — Dal (addycja=0), Bliż (addycja=1), AR1, AR2
t_zlecenia              — zlecenia
t_zlecenia_okulary      — pary okularów w zleceniu
t_zlecenia_okulary_elementy — elementy pary (OO=0, OP=1, OL=2)
t_asortyment            — magazyn (SFERA, CYLINDER, ADDYCJA, OS, WYMIAR, TYP)
t_cennik_soczewek_pozycje — cennik soczewek (model/typ/rodzaj/wymiar/cena, bez mocy)
t_asortyment_przyjecia  — historia przyjęć towaru
zzz_nr_zlecenia         — licznik numerów zleceń
t_kasa_paragony         — paragony z kasy fiskalnej (nr_paragonu może być NULL)
t_kasa_pozycje          — pozycje paragonów
```

## Logika biznesowa

### Cylinder
W bazie zawsze `cyl >= 0` (konwencja plusowego cylindra).
Przy zapisie: jeśli `cyl < 0` → `sph = sph + cyl`, `cyl = abs(cyl)`, `os ± 90`

### Dal / Bliż
- `id_rodzaju_wyniku` w `t_zlecenia_okulary` = czy para jest do dali czy bliży
- Gdy wynik badania typu Dal ma ADD > 0 → pokazuj radio Dal/Bliż w DialogPara
- Bliż: efektywna sfera = sph + ADD (do wyszukiwarki soczewek)
- Dal: efektywna sfera = sph

### Szkła w zleceniu (Opcja A)
- "Z cennika": wybór z `t_cennik_soczewek_pozycje` → zapisuje `id_cennik_OP/OL` (bez tworzenia asortymentu)
- "Z magazynu": wybór z `t_asortyment` → zapisuje `id_asortymentu_OP/OL`
- Asortyment z cennika tworzony przy fizycznym przyjęciu towaru (modul_magazyn.py Tab1)

## UI — ważne wzorce

### CTkToplevel (OBOWIĄZKOWY wzorzec dla dialogów)
```python
super().__init__(parent)
self.withdraw()          # ukryj natychmiast
# ... setup, budowanie UI ...
self.deiconify()         # pokaż gotowe okno
self.grab_set()          # grab PO deiconify (nie przed!)
```

### Skróty klawiaturowe
- Konwencja: `Alt+litera`
- Format przycisku: `"Nazwa (Alt+X)"`

### Dynamiczne filtrowanie (modul_klienci.py)
- `<KeyRelease>` → `_debounce_szukaj` (300 ms, `after`/`after_cancel`)
- `<Tab>` → focus na tree + zaznaczenie pierwszego wiersza (return `'break'`)

## Cross-platform
- `utils.py`: `UI_FONT` = Segoe UI (Win) / DejaVu Sans (Linux)
- `db.py` + `modul_admin.py`: `_CONFIG_PATH` → `%APPDATA%` (Win) / `~/.config/oqulary/` (Linux)
- Program działa na Windows 10 (GABINET) i Linux Mint (LENOVO/SKLEP)

## Kasa fiskalna
- Model: ACLAS Kos_ON (online), IP LAN 192.168.1.202, TCP port 5011
- Protokół: STX+dane+ETX+CKS, ACK=0x06, RFR po każdej komendzie
- Auto-import: Task Scheduler `OptykKasaImport`, co 15 min 9:00–17:00
- Skrypt: `kasa/import_auto.bat`, log: `kasa/import_auto.log`
- Uruchomienie ręczne: `python kasa/aclas_import.py` (bez args = dzisiaj)
- WoL nie działa — kasa wyłącza NIC podczas snu

## Stan modułów (2026-04-02)
**Gotowe:** klienci, panel klienta, zlecenia, badania, magazyn (Tab1+Tab2+Tab3), słowniki, admin, kasa (moduł + auto-import), tryb PROD/TEST, remanent 2025

**Planowane:** faktury, wydruk kart zleceń, raporty, modul_remanent.py (na nowy rok)

---

## Infrastruktura — maszyny i sieć

### GABINET (główny serwer, Windows 10)
- IP LAN: 192.168.1.104
- IP ZeroTier: 10.147.230.186
- IP Radmin VPN: 26.64.56.61
- Płyta: MSI PRO H610M-G DDR4 (wolny slot M.2 NVMe)
- SSD 256GB → C: (system Windows, ok. 201 GB zajęte)
- HDD 1TB → 4 partycje:
  - D: MySQL datadir (30 GB NTFS)
  - F: Dane / Samba (300 GB NTFS)
  - J: Nagrania kamer (537 GB NTFS)
  - ~64 GB wolne (zarezerwowane dla Ubuntu — planowane)
- MySQL: `my.ini` `bind-address=0.0.0.0`, zapora TCP 3306, user `optyk@%`
- Samba: udział `optyk` (folder projektu) + udział `C` (dostęp do .claude)

### SKLEP (klient, Ubuntu / Linux Mint)
- Monty CIFS w /etc/fstab (credentials: /etc/samba/credentials_gabinet):
  - `//10.147.230.186/optyk` → `/mnt/gabinet/optyk`
  - `//10.147.230.186/C/.../memory` → `/home/sklep/.claude/.../memory`
- Skrót: `~/Pulpit/Optyk.desktop`
- Skrypt konfiguracyjny: `optyk/setup_linux.sh`

### LENOVO (domowy)
- Linux Mint, Frigate (NVR do kamer)

### Kasa fiskalna
- Model: ACLAS Kos_ON (online), IP: 192.168.1.202, TCP port 5011

### Kamery
- Home Life (2 szt., P2P, brak RTSP) — do wymiany na Reolink/Tapo

### ZeroTier
- Łączy GABINET ↔ SKLEP ↔ LENOVO w jedną sieć prywatną
- Klient ustawia `db_host` przez: Administracja → Połączenie z bazą

---

## Projekt: Videocentracja

Urządzenie do pomiaru parametrów centracji szkieł progresywnych.

### Co mierzy
- PD (rozstaw źrenic)
- Fitting height (wysokość źrenicy w oprawce)
- BVD — back vertex distance (odległość rogówka–soczewka)
- Kąt pantoskopowy (nachylenie oprawki w pionie)
- Kąt zawijania (wrap angle)

### Architektura sprzętowa
- **Kamera frontalna** — wbudowana w lustro (na wysokości oczu siedzącego klienta ~120-130cm)
  - Mierzy: PD, fitting height
  - Wymagana rozdzielczość: min. 720p (1080p z zapasem)
  - Odległość od klienta: ~3m (pomieszczenie 4x4m minus półki)
- **Kamera boczna** — ukryta np. na półce z oprawkami, kąt ~40° od frontu
  - Mierzy: BVD, kąt pantoskopowy, wrap angle
  - Kalibracja skali: markery na demolensach (25mm od dolnej krawędzi — sprawdzona metoda optyka)

### Wersje rozwojowe
- **v1.0** — pomiar w pozycji siedzącej (dwie kamery: frontalna + boczna)
- **v2.0** — weryfikacja w ruchu (klient podchodzi do lustra) — kamera rejestruje wideo, algorytm wybiera klatki gdy głowa prosto (kąt odchylenia < 2-3°), porównuje z pomiarem siedzącym i flaguje różnice > 3mm

### Architektura systemowa
- Mini PC (np. Beelink S12 Pro ~600-700zł) schowany za lustrem
- Dwie kamery USB podłączone lokalnie (kable 1-2m)
- Mini PC połączony kablem LAN z GABINETem
- Wyniki pomiarów → baza MySQL na GABINECIe (ta sama co Optyk)
- Dlaczego nie GABINET bezpośrednio: oddzielne pomieszczenie, ~6-7m w linii prostej — za dużo na USB
- Dlaczego nie kamery WiFi: kompresja H.264 niszczy szczegóły przy pomiarach sub-milimetrowych
- Dlaczego nie Raspberry Pi / laptop: mini PC bardziej elegancki, cichy, łatwy do schowania

### Stack technologiczny
- Python + OpenCV + MediaPipe (detekcja 468 punktów twarzy)
- Markery ArUco do kalibracji skali i orientacji
- Kamery USB: np. Logitech C920 / C930e (~200-300zł szt.) — dobra optyka, sprawdzone z OpenCV
- Monitoring (osobno): Reolink lub Tapo → Frigate → Home Assistant

### Dokładność docelowa
- 0,5mm — wystarczająca wg 30-letniego doświadczenia optyka
- 1 piksel ≈ 0,2-0,3mm przy odległości 3m i rozdzielczości 1080p

### Status
Pomysł/koncepcja — do rozwinięcia

---

## Plan: centralne przechowywanie plików (F:\Dane)
- `F:\Dane` (300 GB NTFS) = docelowe miejsce na wszystkie pliki: dokumenty, skany faktur, zdjęcia itp.
- Pozostałe komputery (SKLEP, LENOVO) korzystają z tego zasobu przez Sambę
- Porządki i migracja plików: DO ZROBIENIA po instalacji Ubuntu na GABINECIe
- Ubuntu zamontuje F: jako `/mnt/dane` (NTFS)
- Udostępni przez Sambę
- SKLEP podmontuje przez CIFS
- Cowork będzie miał pełny dostęp → analiza plików, duplikaty, struktura folderów
