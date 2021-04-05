# Foldery

1. **routes** - definicje ścieżek nawigacji projektu
2. **screens** - folder z poszczególnymi ekranami aplikacji:
   - home - ekran główny
   - pozostałe ekrany/stosy nawigacji, w zależności od konstrukcji nawigacji, na jaką się zdecydujemy
3. **components** - komponenty współdzielone dla różnych ekranów aplikacji
4. **styles** - globalne style aplikacji

# Organizacja plików

* Komponenty wielokrotnego użytku umieszczamy w **_components_**
* Style wielokrotnego użytku umieszczamy w **_styles_**
* W przypadku gdy chcemy jednorazowo użyć **krótkiego** stylu/komponentu, definiujemy go w pliku komponentu, w którym chcemy go wykorzystać.