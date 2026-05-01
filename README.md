# Analizator Logów Systemowych AI 🤖

### 🎯 Cel projektu
Projekt ten demonstruje wykorzystanie LLM (Large Language Models) do automatyzacji procesu analizy surowych logów technicznych. Głównym zadaniem przygotowanego promptu jest przekształcenie trudnych do odczytania błędów systemowych w przejrzyste raporty, które zawierają:
* **Priorytet błędu** (na podstawie treści logu).
* **Typ wyjątku** oraz dokładną lokalizację w kodzie.
* **Analizę przyczynową** napisaną zrozumiałym językiem.
* **Sugestie naprawy** dla programisty lub zespołu DevOps.

---

### 📂 Struktura projektu

Oto opis zawartości poszczególnych katalogów i plików w repozytorium:

* **`prompt/`** – Katalog zawierający główny plik z instrukcjami dla AI (system prompt).
* **`examples/`** – Folder z gotowymi przykładami typu "Wejście-Wyjście". 
    * `db_error.md` – Przykład analizy błędu połączenia z bazą danych.
    * `react_error.md` – Przykład analizy błędu front-endowego (React).
* **`dokumentacja_promptu.xlsx`** – Szczegółowy arkusz zawierający dokumentację promptu, w tym opisy poszczególnych sekcji instrukcji, testowane warianty i uwagi dotyczące optymalizacji odpowiedzi AI.

---

### 🚀 Jak korzystać z projektu?

1.  Pobierz treść promptu z folderu `prompt/`.
2.  Wklej go do swojego ulubionego modelu AI (np. Gemini, ChatGPT, Claude) jako instrukcję systemową.
3.  Podaj dowolny fragment surowego logu błędu.
4.  Odbierz gotowy, ustrukturyzowany raport, zgodny ze schematami z folderu `examples/`.

---

*Projekt stworzony w celach edukacyjnych i demonstracyjnych dla systemów monitorowania błędów.*
