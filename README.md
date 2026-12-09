<div align="center">

# RT-4D Firmware

**Autorski firmware dla radiotelefonu Radtel RT-4D (FM / AM / DMR)**

UNITI · Grzegorz Banaś

<img src="media/splash_waves.gif" width="400" alt="Ekran startowy z falami">&nbsp;&nbsp;<img src="media/splash_smeter.gif" width="400" alt="Ekran startowy z S-metrem">

</div>

> [!NOTE]
> To **prywatny firmware**. Kod źródłowy ani pliki binarne nie są publikowane. To repozytorium
> pokazuje, co firmware potrafi. Szczegółowy opis funkcji jest w [wiki](../../wiki).

## W skrócie

Firmware zastępuje oprogramowanie fabryczne RT-4D. Ma nowy, w całości polski interfejs,
zaprojektowany od zera pod monochromatyczny wyświetlacz 128×64: własne pikselowe czcionki,
ikony i animacje. Do tego dochodzą funkcje, których radio fabrycznie nie miało:

- **dwa VFO (A/B) z nasłuchem obu naraz** (dual watch), także FM + DMR jednocześnie,
- **szybkie menu** na klawiszach 1–9: wszystko, co ważne, jest pod dwoma przyciskami,
- **skaner zakresów** z panoramą pasma i wykrywaniem mowy,
- **skaner kategorii**: ponad 300 częstotliwości ze śląskiego wyciągu rejestru UKE
  (lotnictwo, kolej, straż, pogotowie, krótkofalowcy, PMR/CB…),
- **DMR**: nazwy rozmówców, talker alias, wiadomości SMS, sprawdzanie statusu przez przemiennik,
  szyfrowanie,
- **historia odbioru** („Ostatnio”) z jednym przyciskiem do ponownego dostrojenia,
- automatyczna blokada szumów, redukcja szumu FM, odbiór AM i radia FM,
- blokada klawiatury i blokada kanałów kodem PIN.

## Ekran główny

<img src="media/main.png" width="540" alt="Ekran główny: dwa VFO">

Dwa VFO jedno pod drugim. Aktywne ma wypełniony klawisz **A**/**B** i pogrubione cyfry; zielona
słuchawka przełącza między nimi. VFO pracuje na częstotliwości albo na kanale z pamięci (pokazuje
wtedy nazwę kanału, częstotliwość i strefę). Obok: S-metr od S0 do S9+40, pasek poziomu audio,
moc nadawania i bateria.

Częstotliwość wpisuje się od razu z klawiatury, w miejscu, bez otwierania osobnego okna:

<img src="media/freq_entry.gif" width="540" alt="Wpisywanie częstotliwości">

## Szybkie menu

<img src="media/quick1.png" width="400" alt="Szybkie menu, strona 1">&nbsp;<img src="media/quick2.png" width="400" alt="Szybkie menu, strona 2">

Górny boczny przycisk otwiera kafelki ułożone tak jak klawiatura: cyfra 1–9 to kafelek. Ze
szybkiego menu uruchamia się skanery i zmienia moc, dual watch, pasmo, blokadę szumów,
modulację (FM/AM/DMR), kompander, CTCSS i redukcję szumu. Na kanale DMR w miejsce części
kafelków pojawiają się szczelina czasowa, kod koloru i klucz szyfrowania.

## Menu

<img src="media/menu.gif" width="540" alt="Menu główne">

Kanały w strefach, kontakty, wiadomości, skaner, historia odbioru i ustawienia: menu wysuwa się
od dołu jako karuzela ikon.

## Skaner

<img src="media/scan_range.gif" width="540" alt="Skaner zakresu w działaniu">

**Skaner zakresu** przechodzi pasmo krok po kroku i rysuje jego panoramę. Gdy coś usłyszy,
sprawdza, czy to mowa, czy tylko nośna albo zakłócenie, i dopiero wtedy się zatrzymuje. `#`
dodaje częstotliwość do ignorowanych, `*` szuka dalej. Znalezione częstotliwości trafiają do
„worków”, które można później przeskanować jeszcze raz.

<img src="media/scan_cats.gif" width="400" alt="Skaner kategorii">&nbsp;<img src="media/scan_found.png" width="400" alt="Skaner: znaleziona stacja">

**Skaner kategorii** przegląda gotowe listy częstotliwości z nazwami. Kategorie zaznacza się
w menu skanera.

## DMR

<img src="media/dmr_call.png" width="400" alt="Odbiór rozmowy DMR">&nbsp;<img src="media/dmr_status.png" width="400" alt="Przemiennik sprawdza status">

Rozmówca jest pokazywany z nazwą z kontaktów albo z talker aliasu, razem z grupą rozmowy.
Firmware wysyła i odbiera wiadomości tekstowe, odpowiada na sprawdzenie statusu
przez przemiennik i obsługuje klucze szyfrujące z codeplugu.

## Więcej

<img src="media/channels.png" width="270" alt="Kanały w strefach">&nbsp;<img src="media/sms_to.png" width="270" alt="SMS: wybór odbiorcy">&nbsp;<img src="media/recent_detail.png" width="270" alt="Historia odbioru">

<img src="media/settings.png" width="270" alt="Ustawienia">&nbsp;<img src="media/settings_fm.png" width="270" alt="Ustawienia FM">&nbsp;<img src="media/negative.png" width="270" alt="Tryb negatywu">

Wszystko po kolei, z opisem klawiszy, jest w **[wiki](../../wiki)**:

| Strona | O czym |
|---|---|
| [Ekran główny](../../wiki/Ekran-g%C5%82%C3%B3wny) | VFO A/B, kanały, S-metr, wpisywanie częstotliwości |
| [Klawisze](../../wiki/Klawisze) | co robi każdy przycisk |
| [Szybkie menu](../../wiki/Szybkie-menu) | wszystkie kafelki |
| [Skaner](../../wiki/Skaner) | zakresy, kategorie, worki, ignorowane |
| [DMR](../../wiki/DMR) | rozmowy, kontakty, status, szyfrowanie |
| [Wiadomości](../../wiki/Wiadomo%C5%9Bci) | SMS DMR |
| [Ostatnio](../../wiki/Ostatnio) | historia odbioru |
| [Dźwięk i odbiór](../../wiki/D%C5%BAwi%C4%99k-i-odbi%C3%B3r) | blokada szumów, CTCSS, redukcja szumu, AM, radio FM |
| [Ustawienia](../../wiki/Ustawienia) | wyświetlacz, DMR, FM, blokady |

## Sprzęt

| | |
|---|---|
| Radio | Radtel RT-4D |
| Procesor | Artery AT32F423 |
| Tor radiowy | BK4819 (FM/AM) |
| DMR | moduł HF6853 |
| Radio FM | BK1080 |
| Wyświetlacz | 128×64, monochromatyczny |

Zrzuty ekranu pochodzą z symulatora interfejsu na komputerze. Odpowiadają pikselom
wyświetlacza radia, powiększonym 4×.

---

<div align="center">

© UNITI · Grzegorz Banaś

</div>
