# Foldery

1. **routes** - definicje ścieżek nawigacji projektu
2. **screens** - folder z poszczególnymi ekranami aplikacji:
   - home - ekran główny
   - pozostałe ekrany/stosy nawigacji, w zależności od konstrukcji nawigacji, na jaką się zdecydujemy
3. **shared** - komponenty współdzielone dla różnych ekranów aplikacji
4. **shared_styles** - globalne style aplikacji

# Organizacja plików

* Każdy komponent specyficzny dla ekranu, który wydzielamy jako osobny plik, umieszczamy w folderze tego ekranu; jednorazowe style umieszczamy w tym samym pliku komponentu. W momencie gdy okaże się, że chcemy czegoś użyć więcej niż raz, przenosimy komponent lub styl do odpowiedniego folderu.
* Komponenty wielokrotnego użytku umieszczamy w **_shared_**
* Style wielokrotnego użytku umieszczamy w **_shared_styles_**