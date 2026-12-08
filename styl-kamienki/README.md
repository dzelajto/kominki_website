# STYL KAMIEŃKI

## Uruchomienie
1. Rozpakuj ZIP i otwórz folder styl-kamienki w VS Code.
2. Zainstaluj Node.js (wersja 20 lub nowsza).
3. W terminalu w folderze projektu wpisz `npm install`, następnie `npm run dev`.
4. Otwórz adres podany w terminalu (zwykle http://localhost:5173).

## Edycja
- `src/data.js`: kategorie, opisy, posty oraz dane kontaktowe. Post to tablica [tytuł, nazwa zdjęcia bez .jpg, opis]. Dodaj kolejną tablicę, aby dodać realizację.
- `public/images`: lokalne zdjęcia poglądowe wycięte z wygenerowanych makiet. Zastąp je własnymi zdjęciami JPG o tych samych nazwach albo zmień nazwy w data.js.
- `src/style.css`: kolory, układ, responsywność.
- `src/main.jsx`: wspólny szablon i nawigacja.

## Publikacja
`npm run build` tworzy folder dist. `npm run preview` pozwala sprawdzić build. Nawigacja hash nie wymaga konfiguracji przekierowań na serwerze. Domyślna konfiguracja zakłada publikację w głównym katalogu domeny.

## Wersja demonstracyjna
Brak backendu, panelu administratora i formularza. Wszystkie przyciski kontaktowe prowadzą do zakładki Kontakt. W src/data.js uzupełnij company.facebook (pełny URL profilu), company.email, company.phone i company.address. Puste pola pokazują informację o braku danych; po uzupełnieniu odnośniki otwierają Facebook, pocztę, telefon lub mapę. Zdjęcia i opisy są przykładowe, nie stanowią dowodu rzeczywistych realizacji. Przed publikacją uzupełnij dane firmy, zweryfikuj ofertę i dodaj odpowiednią informację o prywatności.
