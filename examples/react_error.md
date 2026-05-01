# [Przykład 2] Błąd renderowania komponentu Frontend

### 📥 Wejście (Surowe logi)

```text
Uncaught TypeError: Cannot read property 'map' of undefined
    at UserDashboard.render (UserDashboard.jsx:102)
    at finishClassComponent (react-dom.production.min.js:154)
    at updateClassComponent (react-dom.production.min.js:153)
    at beginWork (react-dom.production.min.js:174)
```

### 🤖 Wygenerowany raport (Output AI)

**Tytuł:** Próba iteracji po niezdefiniowanym obiekcie podczas renderowania

**Priorytet:** Wysoki

**Wyjątek:** `TypeError`

**Analiza:**
W cyklu renderowania komponentu następuje wywołanie metody `map()` na zmiennej (pochodzącej prawdopodobnie ze stanu lub propsów), która w danym momencie posiada wartość `undefined`. Wskazuje to na próbę renderowania kolekcji danych przed jej zainicjowaniem (np. brak pustej tablicy jako stanu początkowego) lub asynchronicznym pobraniem, bez zastosowania renderowania warunkowego lub operatora optional chaining (`?.`). Skutkuje to przerwaniem działania funkcji render i wysypaniem widoku dla tego komponentu.

**Sugerowany obszar:** `UserDashboard.jsx` (linia 102).