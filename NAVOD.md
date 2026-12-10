# Návod

Program číta výkresy a textovú časť projektovej dokumentácie, hľadá v nich rozpory a označí ich priamo vo výkrese. Je to pomocný kontrolný nástroj, nie náhrada autorizovaného projektanta ani stavebného úradu. Ak nič nenájde, neznamená to, že je dokumentácia v poriadku.

## Inštalácia

1. Spustite `KontrolaDokumentacie-instalator.exe`. Práva správcu nie sú potrebné.
2. Inštalátor nemá platený podpis vydavateľa, preto môže Windows zobraziť modré okno „Systém Windows ochránil váš počítač“. Pokračujte cez **Ďalšie informácie** a **Spustiť aj tak**, ale iba ak máte súbor z dôveryhodného miesta.
3. Program je potom v ponuke Štart pod názvom Kontrola dokumentácie. Odinštalovať sa dá v nastaveniach systému Windows, projekty a poznámky pritom zostanú.

Pri prvom spustení program ukáže podmienky používania. Bez súhlasu sa neotvorí. Neskôr ich nájdete v ponuke **Pomocník > Podmienky používania**.

Potom ukáže doplnkové programy, ktoré potrebuje na niektoré súbory, s tlačidlom **Nainštalovať**. Teraz je to ODA File Converter na výkresy DWG. Ak ho odložíte, program sa opýta pri ďalšom spustení, kým nezaškrtnete **Pri spustení programu sa už nepýtať**. Neskôr je okno v ponuke **Pomocník > Doplnkové programy**.

Na ďalší počítač stačí stiahnuť a spustiť ten istý inštalátor.

Bez inštalácie funguje aj zložka programu: skopírujte ju celú a spustite `KontrolaDokumentacie.exe`.

## Nová verzia programu

Program pri spustení zistí, či je vydaná novšia verzia. Ak áno, ponúkne dve možnosti:

- **Stiahnuť a nainštalovať**: program novú verziu stiahne, zavrie sa, aktualizuje a znova otvorí aj s projektom. Projekty a nastavenia zostanú.
- **Pripomenúť pri ďalšom spustení**: teraz sa nič nezmení.

Nainštaluje sa iba súbor s platným podpisom autora programu. Hľadanie pri spustení sa dá vypnúť v ponuke **Pomocník**, kde sa dá nová verzia zistiť aj ručne.

## Otvorenie projektu

Projekt je obyčajná zložka so súbormi jednej stavby.

1. Zvoľte **Súbor > Otvoriť projekt** (Ctrl+O) a vyberte zložku. Načítajú sa aj podzložky.
2. Ak sa pri niektorom výkrese nedajú určiť jednotky, program sa na ne opýta. Pri návrhu ukáže, aký veľký by bol najväčší kótovaný rozmer.
3. V **Projekt > Nastavenia projektu** (Ctrl+P) zadajte typ stavby, stupeň a rozhodný dátum. Podľa nich sa vyberajú pravidlá z predpisov.
4. Ak program zle určil druh výkresu, podlažie alebo mierku, opravte ich v **Projekt > Vlastnosti výkresu** (Ctrl+I).

| Formát | Čo sa kontroluje |
|---|---|
| DXF | všetko, čo program vie |
| DWG | to isté, ale treba doinštalovať prevodník (nižšie) |
| PDF z programu CAD | texty, popisové pole, tabuľky miestností, súčty kót; nie geometria |
| PDF zo skenera | iba zobrazenie |
| DOCX | obsah správy a zhoda údajov s výkresmi |

## Kontrola a práca so zisteniami

1. Stlačte **Spustiť kontrolu** (F5).
2. Kliknite na zistenie v dolnom zozname. Program otvorí výkres a ukáže miesto. Funguje to aj opačne, kliknutím na číslo vo výkrese.
3. Vpravo od zoznamu je dôkaz: čo program prečítal a s čím to porovnal. Pri predpisoch je tam aj citácia.
4. Vyriešené zistenie označte **Vybavené** (Ctrl+D). Ak s ním nesúhlasíte, zvoľte **Ignorovať** (Ctrl+G) a napíšte dôvod. Označenie platí aj pri ďalších kontrolách.

Istota hovorí, ako veľmi sa dá zisteniu veriť:

- **Chyba (isté)**: rozpor vyplýva priamo z údajov v súboroch.
- **Pravdepodobná chyba**: môže mať vysvetlenie, ktoré program nevidí.
- **Upozornenie**: oplatí sa pozrieť.
- **Na posúdenie odborníkom**: program to nevyhodnotil, iba pripomína.
- **Nedá sa overiť**: potrebný údaj chýba.

Medzi zisteniami sa prechádza klávesmi F8 a Shift+F8. Vo výkrese sa približuje kolieskom a posúva ťahaním. Ctrl+M zapne meranie, Esc ho ukončí.

## Protokol a označené výkresy

- **Súbor > Uložiť protokol** (Ctrl+S) uloží zoznam zistení ako PDF, Excel, CSV alebo JSON. Protokol obsahuje aj časť o tom, čo sa nekontrolovalo a prečo.
- **Súbor > Uložiť označené výkresy** (Ctrl+Shift+S) uloží výkresy so značkami. V PDF sú značky samostatná vrstva, ktorá sa dá v prehliadači vypnúť. V kópii DXF sú na hladine `KONTROLA_ZISTENIA`. Pri DWG je kópia vo formáte DXF.

Označené výkresy idú do podzložky `_kontrola_export` v projekte. Tú kontrola vynecháva. Originálne súbory program nikdy nemení.

## História a revízie

- **Kontrola > História kontrol** (Ctrl+H) porovná dve kontroly projektu: čo je nové, čo sa vyriešilo a čo pretrváva.
- **Kontrola > Porovnať revízie** (Ctrl+E) porovná dve verzie toho istého výkresu. Pridané prvky sú zelené, odstránené červené, zmenené oranžové. Zoznam zmien sa dá uložiť. Porovnať sa dajú dva výkresy CAD alebo dve vektorové PDF, nie CAD s PDF.

## Legislatíva

Pravidlá z predpisov sú v **Legislatíva > Predpisy a pravidlá** (Ctrl+L). Každé má citáciu a odkaz na Slov-Lex.

- **Skontrolovať zmeny legislatívy** porovná uložené predpisy so Slov-Lexom. Program pri tom sťahuje iba texty predpisov. Na internet sa okrem toho pripojí, len keď si dáte stiahnuť prevodník DWG. Výkresy ani údaje projektu neodosiela.
- Ak sa zmenilo ustanovenie, z ktorého pravidlo vychádza, pravidlo čaká na preskúmanie. Okno ukáže staré a nové znenie. Keď limit stále platí, stlačte **Potvrdiť po preskúmaní**. Keď neplatí, pravidlo vypnite.
- **Bez internetu:** na inom počítači otvorte znenie predpisu na static.slov-lex.sk, uložte stránku ako HTML a načítajte ju tlačidlom **Načítať znenie zo súboru**.
- Vlastné pravidlo, napríklad z normy, ktorú vlastníte, pridáte tlačidlom **Pridať vlastné pravidlo**. V zisteniach je označené ako neoverené.
- Automatická kontrola zmien po spustení je vypnutá. Zapnúť sa dá v tom istom okne.

Program neobsahuje text noriem STN a nekontroluje podľa nich.

## Výkresy DWG

DWG sa číta cez bezplatný program ODA File Converter. Ten nie je súčasťou programu.

Program ho stiahne a nainštaluje za vás:

Stiahnuť a nainštalovať ODA File Converter

Toto tlačidlo funguje v návode otvorenom v programe (F1). Rovnaké je aj v ponuke **Súbor > Prevodník DWG**. Súbor sa stiahne zo stránky výrobcu a program overí jeho podpis. Windows si potom vypýta povolenie správcu. Po skončení sa výkresy DWG v otvorenom projekte načítajú samy.

Druhá možnosť je uložiť výkres v AutoCADe cez **Uložiť ako** vo formáte DXF.

## Nastavenia kontrol

V **Kontrola > Nastavenia kontrol** (Ctrl+čiarka) sa dajú zmeniť tolerancie, vypnúť jednotlivé kontroly a upraviť konvencie, podľa ktorých program spoznáva hladiny, popisy miestností a popisové pole. Ak program vo vašich výkresoch nenašiel miestnosti, najčastejšie stačí doplniť názov vašej hladiny v časti **Názvy hladín**.

## Nápad / oprava

Tlačidlom **Nápad / oprava** vpravo hore zapíšete, čo chcete v programe opraviť, zmeniť alebo pridať. Program sa podľa poznámky sám nemení, iba ju uloží spolu s verziou, názvom projektu a výkresu, vybraným zistením a snímkou okna. Snímka môže obsahovať časť výkresu. Ak ju nechcete, zrušte zaškrtnutie.

Poznámky sú v súbore `POZNAMKY.md` v zložke `%LOCALAPPDATA%\KontrolaDokumentacie`, snímky vedľa v `poznamky_snimky`. Zložku otvorí **Pomocník > Otvoriť zložku s dátami programu**.

Keď chcete poznámky spracovať, stlačte v okne **Skopírovať ako zadanie pre Claude Code** a text vložte do Claude Code otvoreného v zložke so zdrojovými kódmi. Ten položky spracuje, otestuje a zmení ich stav z „nové“ na „hotovo“ alebo „odmietnuté“ s dôvodom. Potom treba nainštalovať novú verziu programu.

## Nahlásenie problému

Keď program skončí chybou alebo sa správa čudne, otvorte **Pomocník > Nahlásiť problém**. Napíšte, čo ste robili a čo sa stalo. Pod tým vidíte celý záznam.

Záznam obsahuje verzie, počty prvkov vo výkresoch, počty zistení a miesta chýb v programe. Neobsahuje výkresy, ich texty ani názvy súborov a projektov. Váš opis sa pridá tak, ako ho napíšete, preto doň nepíšte dôverné údaje.

Nič sa neodosiela samo. Záznam sa dá uložiť do súboru a poslať autorovi. Ak má vaša verzia tlačidlo **Odoslať autorovi**, pošle sa priamo z okna.

## Kde sú dáta

História kontrol, nastavenia, stiahnuté predpisy a poznámky sú iba vo vašom počítači v zložke `%LOCALAPPDATA%\KontrolaDokumentacie`. Ak sa program správa nečakane, pomôže súbor `zaznamy\aplikacia.log` v tej istej zložke.
