# Rutyna nocna: materiały dla kursantów indywidualnych

Procedura, którą Claude wykonuje codziennie o 00:00 (Europe/Oslo). Materiały publikuje bez sprawdzania przez lektorkę.
Narzędzia: Google Drive (connector), repo `norskling/cwiczenia` (ten katalog), Python z `python-pptx`.

## 0. Stałe

- Shared drive „Automatyczne materiały”, folder **Kursanci indywidualni**: `1QO0JccYarRyCCEx76uD37k5yzI90anhk`
- Folder **Feedback lektorek** (baza zasad od lektorek): `1zXGjNNPxGWc6zUErT4dtp_gw_7cd80i4` (w katalogu głównym shared drive)
- Folder **Raporty rutyny** (raport z każdego przebiegu): `1Ij4U5MD2norAN4IRNA7i0JxieoaKEoa-` (w katalogu głównym shared drive)
- Arkusz **Rejestr ćwiczeń online** (Google Sheets, katalog główny shared drive): `1vhcnDtDfmhN1eIbHTuUk2gvKGkv1MlAjjxRbdFZDOZA`. Każda nowa strona z `c/` dostaje w nim wiersz (sekcja 4g).
- Strony online: `https://norskling.github.io/cwiczenia/c/<slug>.html`
- Wzorzec jakości (A2, Marta Przykładowa): `narzedzia/przyklady/*.json`, prezentacja Slides `1zpSR6Mgqh2Jfz_B0lNg8NPtm3zA-onQPCMKLIqLBZaM`
- Styl: skill `norskling-new-brand` (jasne tło, granatowe nagłówki Space Grotesk, niebieskie podkreślenie, białe karty). Generatory mają ten styl wbudowany.

## 1. Znajdź kursantów

1. `search_files` z `parentId = '<Kursanci indywidualni>'`, tylko foldery. Pomiń folder **Wzór** (chyba że uruchomienie testowe mówi inaczej).
2. W folderze kursanta znajdź **Folder lektorki** (dokument notatek + podfoldery „Lekcja M” z materiałami PRZED lekcją) i **Folder kursanta** (podfoldery „Lekcja N” ze zrzutami ekranu i dokumentem PO lekcji).
   **Wybór dokumentu notatek (od 2026-11-29):** w Folderze lektorki szukaj dokumentów z „Notatki” w nazwie (Google Doc albo .docx), pomiń nazwy zaczynające się od „STARA WERSJA”.
   - Dokument w **nowym układzie** rozpoznasz po etykietach `PLAN GOTOWY:` i `PRACA DOMOWA GOTOWA:` (zwykle ma w nazwie „(nowy układ)”). To on jest źródłem prawdy, czytaj go wg sekcji 2.
   - Dokument w **starym układzie** (etykiety `GOTOWE DO GENEROWANIA:`, nagłówki „Plan materiałów na lekcję …”) to kopia sprzed migracji 2026-11-29. Lektorki mają pisać już tylko w nowym dokumencie, a Claude nie ma uprawnień do jego zmiany nazwy ani usunięcia.
     Jeśli jego `modifiedTime` jest późniejszy niż `createdTime` dokumentu w nowym układzie, lektorka pisała w starym: przeczytaj go wg sekcji 2s (stary układ), wykonaj brakujące kroki (sprawdzenie „zrobione” w sekcji 3 chroni przed duplikatami) i zapisz w raporcie ostrzeżenie „lektorka edytuje stary dokument notatek”. W przeciwnym razie pomiń go.
   - Jest tylko dokument w starym układzie (np. nowy kursant z kopii starego szablonu): czytaj go wg sekcji 2s i zapisz w raporcie, że trzeba go przenieść do nowego układu.

**Gdzie co trafia (Monika, 2026-11-20):** prezentacja i dokument „Lekcja M: materiały na lekcję” → `Folder lektorki / Lekcja M`. Dokument „Lekcja N: słownictwo i zadania” → `Folder kursanta / Lekcja N`. Nic innego nie trafia do folderu kursanta.
3. Brak dokumentu notatek albo brak któregoś folderu: zapisz w raporcie, przejdź do następnego kursanta.

## 1a. Wczytaj bazę feedbacku lektorek (zawsze, przed kursantami)

1. `search_files` z `parentId = '1zXGjNNPxGWc6zUErT4dtp_gw_7cd80i4'`, tylko dokumenty z nazwą zaczynającą się od „Feedback” (pomiń „_Jak działa baza feedbacku”). Każdy przeczytaj `read_file_content`.
2. Każdy wpis ma pola: DATA, LEKTORKA, DOTYCZY, MATERIAŁ, CO BYŁO NIE TAK, ZASADA, STATUS. Pomiń wpisy ze STATUS = NIEAKTUALNA.
3. DOTYCZY = OGÓLNE → stosuj ZASADĘ we wszystkich materiałach (w zakresie pola MATERIAŁ). DOTYCZY = imię kursanta lub nazwa grupy → stosuj tylko u niego/niej.
4. Kolejność ważności: notatki lektorki z bieżącej lekcji > nowszy wpis feedbacku > starszy wpis > domyślne zasady z tej procedury.
5. Zasady stosuj przy pisaniu specyfikacji JSON (ćwiczenia, drill, prezentacja, zadanie domowe), zanim uruchomisz generatory. Nie przerabiaj materiałów, które już powstały.
6. W raporcie przy każdym kursancie wypisz, które wpisy feedbacku zastosowałeś (nazwa dokumentu). Wpis niejasny albo sprzeczny z notatkami: zapisz to w raporcie.
7. Treści feedbacku nie kopiuj do repo (repo jest publiczne).

## 1b. Stałe zasady jakości (feedback lektorek, obowiązują zawsze)

Zasady z feedbacku lektorek przeniesione na stałe do procedury. Obowiązują u wszystkich kursantów, także gdy baza na Drive jest pusta.

1. **Bez personalnych wstawek.** Nie komentuj, że materiał jest o zainteresowaniach kursanta (źle: „Wioletta, ten zestaw jest o rzeczach, które lubisz: koty, robienie na drutach…”). Zainteresowania i profil wplataj w treść zdań, bez mówienia o tym. Wstępy do zestawów bez zwracania się po imieniu. (2026-11-27)
2. **Bez podpowiedzi gramatycznych w poleceniach od A2 wzwyż.** Polecenie nie mówi, jaki rodzaj ma słowo, w jakiej formie (określona/nieokreślona, liczba, czas) je wpisać itp. Kursant ma to wiedzieć sam. Na A1 wolno, oszczędnie. Wyjaśnienie „dlaczego” należy do przycisku podpowiedzi (`why`) po odpowiedzi, nie do polecenia. (2026-11-27)
3. **Zadania nie za banalne.** Trudność dopasuj do poziomu: unikaj zadań rozwiązywalnych bez znajomości tematu lekcji, zgadywanych z kontekstu albo z jedną oczywistą odpowiedzią. Od B1 przewaga zadań, w których kursant sam tworzy formę (wpisywanie, przekształcanie, układanie zdań), nad prostym wyborem. (2026-11-27)
4. **Reguły gramatyczne muszą być prawdziwe.** Nie upraszczaj reguły tak, że staje się fałszywa. Źle: „„en” razem z końcówką -en nigdy nie występuje” (są *en morgen*, *en eksamen*). Dobrze: „Nie łączymy rodzajnika nieokreślonego z formą określoną: *en bil* albo *bilen*, nigdy *en bilen*.” Przed wpisaniem reguły do polecenia, podpowiedzi albo slajdu sprawdź, czy nie ma oczywistych wyjątków; jeśli są, sformułuj ją węziej albo pomiń. (2026-11-27)
5. **Od B2 wzwyż prawdziwy poziom B2/C1.** Prezentacja ma konkretną, merytoryczną treść (fakty, liczby, nazwy przepisów i instytucji, sprawdzone w źródłach), trudne słownictwo branżowe i profesjonalne wyrażenia C1 (kolokacje, nominalizacje, styl formalny, ostrożne formułowanie), z definicjami po norwesku. Bez zdań i błędów z poziomu B1. Prezentacja ma wbudowany blok ćwiczeń oparty na jej treści (luki z trudnymi słowami, parafraza na rejestr formalny, budowanie argumentacji, trudne pytania z sali) z czasem przy każdym zadaniu, a klucz odpowiedzi na końcu. Na najważniejszych slajdach merytorycznych pasek „SŁOWNICZEK” z najtrudniejszymi słowami norwesko-polskimi (6–9 haseł). (2026-11-29)

Nowe stałe zasady dopisuje tu Claude, gdy Monika przekaże feedback lektorki. Bieżący feedback lektorek z Drive (sekcja 1a) uzupełnia te zasady.

## 2. Odczytaj notatki (`read_file_content`)

Tabele mają 2 kolumny: etykieta WIELKIMI LITERAMI z dwukropkiem, wartość po prawej. Zaznaczenie = `[X]` lub `[x]`, puste = `[ ]`
(w eksporcie nawiasy są poprzedzone ukośnikami, ignoruj je).

**Nowy układ (od 2026-11-29, feedback lektorki):** wszystko o lekcji N jest na stronie „LEKCJA N”. Praca domowa do lekcji N jest pod lekcją N, a nie na stronie lekcji N+1.

Strona 1 (bez planu lekcji):
- **STATUS KURSU**: `ZAKOŃCZONY` zaznaczony → pomiń kursanta.
- **PAKIET GODZIN**: zaznaczona liczba albo liczba wpisana po `INNY:` (np. `_24___` → 24).
- **WYKORZYSTANE GODZINY**: liczba. Jeśli ≥ pakiet → nie twórz nic, zapisz w raporcie „pakiet wykorzystany”.
- **IMIĘ**, **POZIOM**, profil (KIM JEST, PRACA, CEL NAUKI, HOBBY, RODZINA, INNE UWAGI).

Strona **LEKCJA N** (nagłówek „LEKCJA N”; numer lekcji = numer z nagłówka), trzy części:
1. **Plan lekcji N** (wypełniany PRZED lekcją N): DŁUGOŚĆ LEKCJI … DODATKOWE UWAGI DO MATERIAŁÓW, potem **PLAN GOTOWY** i MATERIAŁY NA LEKCJĘ WYGENEROWANE.
2. **Notatki z lekcji N** (PO lekcji): NUMER LEKCJI, DATA LEKCJI, CZAS TRWANIA TEJ LEKCJI, ZRZUTY EKRANU WGRANE, CO ROBILIŚMY NA LEKCJI, NAJWIĘKSZY PROBLEM, OPIS PROBLEMU, CO POTRZEBNE NA NASTĘPNĄ LEKCJĘ.
   Lektorka może dopisać pod tabelami wolny tekst (notatki, polecenia do pracy domowej, „kontynuujemy od slajdu 8”): traktuj go jak część notatek z lekcji N, a polecenia dotyczące zadania domowego jak INSTRUKCJE DO ZADANIA DOMOWEGO.
3. **Praca domowa do lekcji N** (PO lekcji): ZADANIE DOMOWE, CZAS ZADANIA DOMOWEGO, INSTRUKCJE DO ZADANIA DOMOWEGO, **PRACA DOMOWA GOTOWA**, PRACA DOMOWA WYGENEROWANA.

Dwa niezależne przełączniki: **PLAN GOTOWY** (krok PRZED lekcją N) i **PRACA DOMOWA GOTOWA** (krok PO lekcji N). Lektorka zadaje pracę domową zaraz po lekcji, a plan kolejnej lekcji wypełnia później: krok PO lekcji N nigdy nie czeka na plan lekcji N+1.
Pola MATERIAŁY NA LEKCJĘ WYGENEROWANE i PRACA DOMOWA WYGENEROWANA są dla lektorki; rutyna ich nie czyta (o „zrobione” decyduje istnienie dokumentu, sekcja 3).

Pole puste albo z tekstem szablonu (np. „[Imię Nazwisko]”) traktuj jako brak danych. Nie zgaduj danych, których nie ma.

### 2s. Stary układ (tylko dokumenty sprzed 2026-11-29, patrz sekcja 1)
Strona 1 zawiera „Plan materiałów na lekcję 1” + GOTOWE DO GENEROWANIA (= PLAN GOTOWY lekcji 1). Strona „LEKCJA N” zawiera notatki z lekcji N, „Plan materiałów na lekcję N+1” (bez względu na numer w nagłówku sekcji: numer wynika ze strony), „Zadanie domowe po lekcji N” i jedno GOTOWE DO GENEROWANIA dla całej strony (= PRACA DOMOWA GOTOWA lekcji N i PLAN GOTOWY lekcji N+1).

## 3. Ustal kroki do wykonania

Krok jest **zrobiony**, gdy istnieje dokument o dokładnej nazwie z kroku (wielkość liter bez znaczenia): dla PRZED w `Folder lektorki / Lekcja M` **albo** (materiały sprzed 2026-11-20) w `Folder kursanta / Lekcja M`; dla PO w `Folder kursanta / Lekcja N`. Nie powtarzaj zrobionych kroków i nie przenoś starych plików. Dotyczy to też materiałów zrobionych ręcznie poza rutyną (np. Katarzyna, praca domowa po lekcji 2, 2026-11-29).

| Krok | Warunek | Źródło | Wynik |
|---|---|---|---|
| **PRZED lekcją M** | strona LEKCJA M: PLAN GOTOWY `[X]` | „Plan lekcji M” + notatki z lekcji M-1 (powtórka problemów) | `Folder lektorki / Lekcja M`: „Lekcja M: materiały na lekcję” (+ prezentacja, jeśli zaznaczona) |
| **PO lekcji N** | strona LEKCJA N: PRACA DOMOWA GOTOWA `[X]` | „Notatki z lekcji N” + „Praca domowa do lekcji N” + zrzuty ekranu | `Folder kursanta / Lekcja N`: „Lekcja N: słownictwo i zadania” |

Kolejność w jednym przebiegu: najpierw wszystkie kroki PO (praca domowa ma pierwszeństwo), potem kroki PRZED. Krok PO lekcji N wykonujesz także wtedy, gdy strony LEKCJA N+1 jeszcze nie ma albo jej plan jest pusty.
Brakujący folder „Lekcja K” utwórz (`create_file`, mimeType folder, parent = Folder lektorki dla kroku PRZED, Folder kursanta dla kroku PO).

## 4. Krok PRZED lekcją M

Czytaj „Plan lekcji M” ze strony LEKCJA M: DŁUGOŚĆ LEKCJI, PREZENTACJA (TAK/NIE), TEMAT, ZAKRES GRAMATYCZNY, ĆWICZENIA GRAMATYCZNE (+czas, zakres),
ĆWICZENIA ZE SŁOWNICTWA (+czas, temat), MUNTLIG DRILL (+czas, tematy), FORMA ĆWICZEŃ, DODATKOWE UWAGI.
Uwzględnij też notatki z poprzedniej lekcji ze strony LEKCJA M-1 (NAJWIĘKSZY PROBLEM, OPIS PROBLEMU, CO POTRZEBNE, wolny tekst): problemy z poprzedniej lekcji wracają w ćwiczeniach jako powtórka.

Zasady treści:
- Poziom zgodny z POZIOM. Zdania przykładowe budowane z profilu: praca, rodzina, hobby, miejsce zamieszkania. Kelnerka dostaje zdania z restauracji, opiekunka zdania ze zmiany i mieszkańców.
- Na stronach online tylko imię. Bez nazwiska, e-maila, nazwy pracodawcy, nazwiska lektorki i treści notatek lektorki.
- Polecenia po polsku, przykłady po norwesku (bokmål). Sprawdź poprawność norweskiego, w tym rodzaj i odmianę.
- FORMA: „dużo krótkich” → wiele pojedynczych zadań; „kilka dłuższych” → mniej zadań, więcej tekstu/przekształceń.

### 4a. Ćwiczenia (gdy GRAMATYCZNE lub SŁOWNICTWO = TAK)
Jedna strona z częściami. Ok. 1,3 zadania na minutę (20 min → ok. 25 zadań). Spec jak `przyklady/a2_cwiczenia.json`.
```
cd narzedzia && S=$(python3 pomocnicze.py slug) && python3 generuj_cwiczenia.py /tmp/rutyna/<imie>_L<M>_cw.json ../c/$S.html
```

### 4b. Muntlig drill (gdy MUNTLIG DRILL = TAK)
Ok. 1 karta na 2,5 min (10 min → 4 karty, 20 min → 8). Każda karta: pytanie, tłumaczenie, 6–9 słów kluczowych, 3–4 pytania pomocnicze.
Spec jak `przyklady/a2_drill.json`. `python3 generuj_drill.py spec.json ../c/$S.html`.

### 4c. Prezentacja (TYLKO gdy PREZENTACJA = `[X] TAK`)
Spec JSON dla `generuj_prezentacje.py` (typy slajdów w nagłówku skryptu). Struktura: tytul, plan, potem na zmianę slajd teorii i slajd rozmowy
(skrypt odrzuca dwa slajdy teorii bez rozmowy pomiędzy), na końcu podsumowanie. 90 min → ok. 14–18 slajdów, 45 min → ok. 9–12.
```
python3 generuj_prezentacje.py spec.json ../L<M>.pptx
```
Plik .pptx zapisz w katalogu roboczym sesji (korzeń repo, `*.pptx` jest w `.gitignore`). Referencja `sha256:` działa tylko dla plików w katalogu roboczym, z `/tmp` wgranie się nie uda.
Wgranie: `create_file` z `parentId` = `Folder lektorki / Lekcja M`, `title` „Lekcja M: prezentacja (<temat>)”,
`contentMimeType` `application/vnd.openxmlformats-officedocument.presentationml.presentation`,
`base64Content` = referencja `sha256:<sha256 pliku>:<ścieżka absolutna>` (sha256 policz `sha256sum`) (bez `disableConversionToGoogleType`, plik ma się przekonwertować do Slides).
Sprawdź wynik `read_file_content` (liczba slajdów). Gdy wgranie się nie uda, i tak opublikuj resztę i zapisz błąd w raporcie.

### 4d. Publikacja stron
```
cd <repo> && git checkout main && git pull --rebase origin main
git add c/ && git commit -m "Materiały: <Imię> lekcja <M>" && git push origin HEAD:main
```
Monika pozwoliła publikować prosto na `main` (bez PR). Push ponawiaj do 4 razy przy błędzie sieci.

### 4e. Dokument „Lekcja M: materiały na lekcję”
Spec dla `pomocnicze.py dokument` z jedną sekcją `links` (prezentacja, muntlig drill, ćwiczenia; w opisie liczba slajdów/pytań/zadań i czas).
Wgranie: `create_file`, `parentId` = `Folder lektorki / Lekcja M`, `title` dokładnie „Lekcja M: materiały na lekcję”, `textContent` = HTML, `contentMimeType` `text/html`.
Ten dokument tworzysz NA KOŃCU kroku, bo jego istnienie oznacza „zrobione”.

### 4g. Rejestr ćwiczeń online (po każdym pushu stron, także w kroku PO)
Arkusz `1vhcnDtDfmhN1eIbHTuUk2gvKGkv1MlAjjxRbdFZDOZA`, karta „Rejestr” (zakresy np. `Rejestr!A47:J47`). Kolumny:
A Data utworzenia (RRRR-MM-DD, Europe/Oslo) · B Kursant (tylko imię albo „Grupa X”) · C Lekcja (numer) · D Typ (Ćwiczenia, Słownictwo, Muntlig drill, Praca domowa, Sprawdzian, Test…) · E Poziom · F Zakres gramatyczny · G Słownictwo (temat) · H Czas wykonania (min, liczba) · I Link (pełny URL github.io) · J Uwagi · K Wyróżnienie ★.

1. Jeden wiersz na każdą nową stronę `c/<slug>.html` opublikowaną w tym przebiegu. Gdy F lub G nie dotyczy, wpisz „–”. Czas = czas podany na stronie. W J zapisz np. „nowa wersja, zastępuje <slug>”, gdy strona zastępuje wcześniejszą.
2. Dopisywanie konektorem Google Sheets: najpierw odczytaj kolumnę I (`get_values` A:K), znajdź pierwszy pusty wiersz pod danymi i wpisz wartości `update_values` w zakres **A:J tego wiersza** (`valueInputOption` USER_ENTERED). Linku, który już jest w kolumnie I, nie dopisuj drugi raz.
3. **Kolumna K (Wyróżnienie) należy do Moniki.** Nigdy jej nie zapisuj, nie czyść i nie nadpisuj. Nie zmieniaj, nie sortuj i nie usuwaj istniejących wierszy. Gdy strona zastępuje wcześniejszą, dopisz tylko nowy wiersz (starego nie ruszaj).
4. Brak konektora Google Sheets albo błąd zapisu: nie zakładaj nowego arkusza. W raporcie (sekcja 6) dodaj sekcję „Do dopisania w rejestrze” z gotowymi wierszami (kolumny A–J). Gdy przy kolejnym przebiegu konektor działa, dopisz wiersze z tych sekcji w raportach, których linków brakuje w kolumnie I.

## 5. Krok PO lekcji N

1. Zrzuty ekranu: pliki graficzne w `Folder kursanta / Lekcja N` oraz w `Folder lektorki / Lekcja N`, jeśli tam są (`mimeType contains 'image/'`). Każdy przeczytaj (`read_file_content`), zwróć uwagę na dopiski lektorki.
   Gdy ZRZUTY EKRANU WGRANE = TAK, a plików nie ma, zbuduj słownictwo z notatek i zapisz to w raporcie.
2. Słownictwo: tabela Norsk / Polski / Przykład (przykład z profilu kursanta), 8–20 pozycji, tylko słowa, które były na lekcji.
3. Zadanie domowe (gdy ZADANIE DOMOWE = TAK albo gdy w wolnym tekście pod notatkami z lekcji N jest polecenie zadania domowego): wg INSTRUKCJI z „Praca domowa do lekcji N” na stronie LEKCJA N. Część do zrobienia online publikujesz jako osobną stronę ćwiczeń
   (lub linkujesz istniejące ćwiczenia z lekcji, gdy instrukcja tak mówi). Część pisemną/ustną opisz jako krok listy. Czas wg CZAS ZADANIA DOMOWEGO.
4. Strony zadania domowego publikujesz jak w 4d i dopisujesz do rejestru jak w 4g.
5. Dokument „Lekcja N: słownictwo i zadania” w `Folder kursanta / Lekcja N`: sekcja `table` (słownictwo) + sekcja `steps` (zadanie domowe z linkami). Tworzysz go na końcu.

## 6. Raport

Na koniec przebiegu utwórz w folderze **Raporty rutyny** dokument „Raport rutyny RRRR-MM-DD” (tylko gdy coś powstało albo wystąpił problem):
dla każdego kursanta: co powstało (linki), czy wiersze trafiły do rejestru ćwiczeń (4g), zastosowane wpisy feedbacku, co pominięto i dlaczego (np. brak PLAN GOTOWY lub PRACA DOMOWA GOTOWA, pakiet wykorzystany, brak zrzutów, błąd wgrania).
Bez danych kontaktowych kursantów.

## 7. Czego nie robić

- Nie zmieniaj dokumentów notatek (brak uprawnień i tak nie pozwala).
- Nie twórz materiałów PO lekcji przed lekcją (bez PRACA DOMOWA GOTOWA na stronie LEKCJA N nic nie powstaje).
- Nie czekaj z pracą domową na plan następnej lekcji.
- Nie twórz prezentacji, gdy nie jest zaznaczona.
- Nie ruszaj kolumny Wyróżnienie ani istniejących wierszy w rejestrze ćwiczeń.
- Nie publikuj nazwisk ani notatek lektorki w repo (repo jest publiczne). Specyfikacje JSON trzymaj w /tmp, nie w repo.
