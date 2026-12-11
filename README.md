# 🗑️ macOS CleanUp - CLI Manager

Instrukcja dotyczy wersji skryptowej zapisanej w tym repozytorium. Lokalny silnik Python v2 ma osobną instrukcję w `CLAUDE.md` w kopii zawierającej `src/macos_cleanup/`.

## ✨ Funkcje

- 🔍 **Szczegółowa analiza** - identyfikacja niepotrzebnych plików na podstawie wieku, typu, rozmiaru i ostatniego dostępu
- 🗑️ **Interaktywne usuwanie** - czyszczenie cache, logów, npm, Puppeteera i innych wskazanych plików
- 💾 **Backup** - kopiowanie plików do dysku zewnętrznego
- 🔄 **Sync** - synchronizacja folderów z dyskiem zewnętrznym
- ⚡ **Szybkie czyszczenie** - usuwanie zawartości wybranych katalogów cache i logów oraz czyszczenie cache npm
- 📊 **Raporty CSV** - eksport wyników do plików CSV
- ⚙️ **Konfiguracja** - elastyczne ustawienia przez plik konfiguracyjny

## 📋 Wymagania

- macOS
- `bc` (kalkulator) - zainstaluj: `brew install bc`
- `rsync` (opcjonalnie, dla sync) - zwykle preinstalowany

## 🚀 Instalacja

Do uruchomienia wystarczy sklonować repozytorium i przejść do jego katalogu.

```bash
git clone https://github.com/oski350bpm/macos-cleanup-cli.git
cd macos-cleanup-cli
```

## 📖 Użycie

### Analiza i porównanie

Zacznij od analizy. Przykład pomija część szczegółów i zapisuje raport tekstowy na Biurku. Analizowane pliki pozostają na miejscu.

```bash
./analyze_junk_detailed.sh --quick
```

**Opcje analizy**

- `--days=N` - Pliki starsze niż N dni (domyślnie: 90)
- `--unused-days=N` - Pliki nieużywane od N dni (domyślnie: 60)
- `--min-size=N` - Minimalny rozmiar folderu w MB (domyślnie: 10)
- `--large-size=N` - Próg dla dużych plików w MB (domyślnie: 100)
- `--quick` - Tryb szybki (mniej szczegółowa analiza)
- `--csv` - Eksport wyników do CSV
- `--csv-file=PATH` - Eksport do określonego pliku CSV, z nadpisaniem pliku o tej nazwie
- `--help` - Wyświetl pomoc

W menu `./junk_manager.sh` opcje „Uruchom analizę” i „Pokaż ostatni raport” pozwalają przejrzeć kandydatów. W menu synchronizacji „Porównaj różnice” pokazuje liczbę i rozmiar plików oraz różnice w nazwach.

### Działania na plikach

Przed usuwaniem przedstaw zakres i uzyskaj zgodę właściciela. Opcje czyszczenia mogą trwale usuwać pliki. „Szybkie czyszczenie” pokazuje katalogi przed potwierdzeniem i obejmuje także cache npm. Zostaw `AUTO_CONFIRM=false`, aby zachować pytania o potwierdzenie przewidziane przez menu.

Backup i synchronizacja zapisują pliki w celu. Przed wykonaniem sprawdź źródło, cel i oczekiwany skutek. Synchronizacja z lokalnego folderu na dysk zewnętrzny używa `rsync --delete`, jeśli `rsync` jest dostępny. Może wtedy skasować pliki występujące wyłącznie w celu. Zgoda na taką synchronizację musi obejmować także to usuwanie. Przy braku `rsync` skrypt kopiuje pliki przez `cp`. Menu synchronizacji dwukierunkowej jedynie sprawdza obecność `unison`.

## ⚙️ Konfiguracja

Ścieżkę podłączonego dysku i ustawienia analizy wpisz do `junk_manager.conf`.

```bash
EXTERNAL_DRIVE="/Volumes/NAZWA_DYSKU"
BACKUP_FOLDER="Backups"
OLD_FILE_DAYS=90
UNUSED_FILE_DAYS=60
LARGE_FILE_SIZE_MB=100
MIN_FOLDER_SIZE_MB=10
QUICK_MODE=false
EXPORT_CSV=true
AUTO_CONFIRM=false
```

`REPORT_DIR` w konfiguracji menedżera określa miejsce wyszukiwania ostatniego raportu. Skrypt analizy zapisuje raport tekstowy w `~/Desktop`.

## 🧪 Testy

Skrypt `tests/run_all_tests.sh` uruchamia pełny zestaw testów wersji skryptowej. Przed lokalnym uruchomieniem pełnego zestawu sprawdź obowiązujące zasady testów i polecenie właściciela.

## 📄 Licencja

MIT License

