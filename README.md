# PDF Kompresor

Program na Windows do zmniejszania plików PDF. Powstał, bo darmowe kompresory online nie radziły
sobie z bardzo dużymi plikami: plakat z grafikami ważył ponad 100 MB, a serwisy albo odrzucały
taki plik przez limit rozmiaru, albo mocno obniżały jakość zdjęć.

Program zmniejsza wyłącznie obrazy, bo to one zajmują najwięcej miejsca. Tekst i grafika
wektorowa pozostają bez zmian, więc napisy i cienkie linie są nadal ostre. Można wybrać kilka
plików naraz, a program przetworzy je po kolei.

![Okno programu](docs/screenshot.png)

## Pobranie

Gotowy plik `PDF Kompresor.exe` jest w zakładce [Releases](../../releases). Nie wymaga instalacji
ani Pythona.

> Przy pierwszym uruchomieniu Windows SmartScreen może wyświetlić ostrzeżenie, ponieważ plik nie
> jest podpisany certyfikatem. Aby go uruchomić, należy wybrać *Więcej informacji*, a następnie
> *Uruchom mimo to*.

## Obsługa

1. Wybierz jeden lub kilka plików PDF.
2. Wybierz jakość albo podaj docelowy rozmiar, na przykład 35 MB.
3. Kliknij **Kompresuj**.

Wynik zapisuje się obok oryginału jako `nazwa_skompresowany.pdf`. Oryginalny plik pozostaje
bez zmian. Opcjonalnie obrazy można zapisać w odcieniach szarości.

## Jak to działa

Program korzysta z [PyMuPDF](https://pymupdf.readthedocs.io/) i funkcji `rewrite_images`.
Obrazy o rozdzielczości wyższej niż wybrany próg są zmniejszane i zapisywane jako JPEG
o ustalonej jakości. Obrazy poniżej progu nie są zmieniane.

| Tryb        | DPI | Jakość JPEG |
|-------------|----:|------------:|
| Super (1:1) | 300 |          95 |
| Wysoka      | 300 |          90 |
| Średnia     | 200 |          85 |
| Niska       | 120 |          72 |

W trybie docelowego rozmiaru program dobiera DPI metodą bisekcji, tak aby plik zmieścił się
w limicie przy możliwie najwyższej jakości.

Przykład: plakat B1 ze zdjęciami w 707 DPI zmniejszył się ze 105 MB do około 39 MB (o 63%)
w około 45 sekund, bez widocznej różnicy w druku.

## Uruchomienie ze źródeł

Wymagany jest Python 3.9 lub nowszy z Tkinterem (standardowa instalacja na Windows).

```bash
pip install -r requirements.txt
python pdf_kompresor.py
```

## Budowanie pliku .exe

```bash
build.bat
```

Skrypt tworzy `dist/PDF Kompresor.exe`, pojedynczy plik z wbudowanym Pythonem, który działa
na 64-bitowym Windowsie. Do budowania potrzebny jest dodatkowo PyInstaller.

## Licencja

[AGPL-3.0](LICENSE). Program korzysta z PyMuPDF i MuPDF (© Artifex Software), które są
udostępniane na licencji AGPL, dlatego cały program również. Użycie w zamkniętym oprogramowaniu
komercyjnym wymaga komercyjnej licencji PyMuPDF.
