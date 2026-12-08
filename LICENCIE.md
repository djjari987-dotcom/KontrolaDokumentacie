# Licencie

Tento súbor vytvára `nastroje/zostav.py`. Úplné texty licencií sú v zostavenom programe v zložke `licencie`.

Program používa knižnice, ktoré dovoľujú bezplatné použitie aj v komerčnej praxi. Nepoužíva knižnice s licenciou GPL ani AGPL.

| Knižnica | Verzia | Licencia | Na čo slúži |
|---|---|---|---|
| Python | 3.15.0 | PSF-2.0 | jazyk programu |
| cffi | 2.1.1 | MIT-0 | závislosť |
| charset-normalizer | 3.5.3 | MIT | závislosť |
| cryptography | 51.0.1 | Apache-2.0 OR BSD-3-Clause | overenie podpisu aktualizácie |
| et_xmlfile | 2.0.0 | MIT | závislosť |
| ezdxf | 1.4.5 | MIT | čítanie DXF |
| fonttools | 4.69.1 | MIT | závislosť |
| lxml | 6.2.1 | BSD-3-Clause | XML a HTML |
| numpy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | výpočty |
| openpyxl | 3.1.5 | MIT | zápis Excelu |
| pdfminer.six | 20260107 | MIT | text a čiary z PDF |
| pillow | 13.0.0 | MIT-CMU | obrázky vložené vo výkrese |
| pycparser | 3.12 | BSD-3-Clause | závislosť |
| pyparsing | 3.3.3 | MIT | závislosť |
| pypdf | 7.3.0 | BSD-3-Clause | značky v PDF |
| pypdfium2 | 5.15.2 | BSD-3-Clause alebo Apache-2.0, súčasti podľa priložených textov | zobrazenie PDF (obsahuje PDFium) |
| PySide6_Essentials | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | okná a kreslenie (Qt) |
| python-docx | 1.2.0 | MIT | čítanie DOCX |
| shapely | 2.2.0 | BSD-3-Clause | geometria (obsahuje GEOS, LGPL 2.1) |
| shiboken6 | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | súčasť PySide6 |
| typing_extensions | 4.16.0 | PSF-2.0 | závislosť |

## Qt a PySide6

PySide6 a Qt sa používajú podľa licencie LGPL 3.0. Dodávajú sa ako samostatné súbory DLL v zložke `_internal/PySide6`, preto sa dajú nahradiť vlastnou zostavou rovnakej verzie. Zdrojové kódy sú na https://code.qt.io a https://download.qt.io. Text licencie je v súboroch `licencie/LGPL-3.0.txt` a `licencie/GPL-3.0.txt`.

## Nástroje použité len pri vývoji

Do programu sa nebalia: pytest (MIT), reportlab (BSD, skúšobné PDF), Inno Setup (vlastná bezplatná licencia). Spúšťač od PyInstaller je v programe obsiahnutý; jeho licencia GPL 2.0 má výnimku, ktorá dovoľuje šíriť zabalené programy pod ľubovoľnou licenciou.

## Údaje

- Texty právnych predpisov pochádzajú zo Slov-Lexu. Právne predpisy nie sú predmetom autorského práva.
- Texty technických noriem STN a EN program neobsahuje. Eviduje iba ich čísla citované v predpisoch.
- ODA File Converter nie je súčasťou programu. Používateľ si ho inštaluje sám podľa podmienok výrobcu.
