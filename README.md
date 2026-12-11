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

Zacznij od analizy. Przykład pomija część szczegółów i zapisuje na Biurku raport ze ścieżkami do plików. Analizowane pliki pozostają na miejscu.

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

W menu `./junk_manager.sh` wybierz „Uruchom analizę” albo „Pokaż ostatni raport”. Opcja „Porównaj różnice” podaje liczbę plików i rozmiar folderów. Jeśli jest dostępny `diff`, pokazuje też do 20 wierszy różnic w nazwach. Pomija zawartość plików.

### Działania na plikach

Przed usuwaniem przedstaw zakres i uzyskaj zgodę właściciela. Skrypty usuwają pliki z pominięciem Kosza. Zostaw `AUTO_CONFIRM=false`, aby zachować dostępne pytania o potwierdzenie.

- **„Przejrzyj Downloads”** pokazuje do 20 starych plików. `0` wraca do menu. Po `d` zatwierdzenie numerów od razu usuwa wybrane pliki, nawet przy wyłączonym automatycznym potwierdzaniu. `b` od razu kopiuje widoczne pliki na dostępny dysk.
- **„Szybkie czyszczenie”** obejmuje pokazane katalogi cache i logów oraz cache npm. Wiek plików i lista z raportu nie ograniczają usuwania.
- **„Opróżnij kosz”** może trwale usunąć także pliki przeniesione tam przez wersję Python. Przed potwierdzeniem sprawdź, czy są jeszcze potrzebne do odzyskiwania. Historia i raporty nie zawierają treści plików.

### Kopia i odzyskiwanie

Kopii z opcji `b` w „Przejrzyj Downloads” szukaj w `$EXTERNAL_DRIVE/$BACKUP_FOLDER/Downloads_Backup_RRRR-MM-DD`. Kolejna kopia tego samego dnia może nadpisać plik o tej samej nazwie.

Sprawdź dysk, źródło i cel. Backup folderu i synchronizacja na dysk używają tej samej lokalizacji pod nazwą folderu. Kolejna kopia może nadpisać poprzednią. Gdy dostępny jest `rsync`, synchronizacja z Maca na dysk używa `--delete` i może usunąć jedyną kopię plików skasowanych na Macu. Zgoda musi obejmować takie usuwanie.

Przywracaj z dysku do osobnego, pustego folderu i porównaj zawartość przed zastąpieniem oryginałów. Bez `rsync` kopiowanie przez `cp` z maską `*` pomija ukryte wpisy na pierwszym poziomie. Sprawdź potrzebne pliki w kopii, bo menu potrafi wyświetlić komunikat o zakończeniu także po błędzie kopiowania. Synchronizacja dwukierunkowa jedynie sprawdza obecność `unison`.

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

Skrypt `tests/run_all_tests.sh` uruchamia pełny zestaw testów wersji skryptowej. Obowiązują zasady pełnych testów i polecenie właściciela. Próba odczytu konfiguracji w [test_runner.sh](tests/test_runner.sh) ładuje [menedżer](junk_manager.sh) przez `source`, co otwiera rzeczywiste menu z operacjami na plikach użytkownika.

## 📄 Licencja

MIT License

