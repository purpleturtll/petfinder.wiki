# Foldery

1. **\_\_mocks\_\_** - dodatkowa konfiguracja JEST
2. **\_\_tests\_\_** - testy dla poszczególnych elementów aplikacji
3. **.expo** - zależności Expo
4. **assets** - statyczne dane aplikacji (np. obrazy)
5. **components** - komponenty współdzielone dla różnych ekranów aplikacji
6. **navigation** - definicje paska i stosów nawigacji
7. **node_modules** - zależności Node.js
8. **screens** - folder z poszczególnymi ekranami aplikacji

# Organizacja plików

* Komponenty wielokrotnego użytku umieszczamy w **components**
* W przypadku gdy chcemy jednorazowo użyć **krótkiego** stylu/komponentu, definiujemy go w pliku komponentu, w którym chcemy go wykorzystać
* Pasek i stosy nawigacji znajdują się w **navigation**
* Pliki multimedialne i inną statyczną zawartość aplikacji umieszczamy w **assets**
* Pliki z testami umieszczamy w **\_\_tests\_\_**
* Pliki zawierające potrzebne mocki dla JEST umieszczamy w **\_\_mocks\_\_**