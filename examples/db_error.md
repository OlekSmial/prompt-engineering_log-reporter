# [Przykład 1] Awaria połączenia z bazą danych

### 📥 Wejście (Surowe logi)

```text
[ERROR] 2026-05-01 14:15:22 - ConnectionPool - Failed to acquire connection to db
Traceback (most recent call last):
  File "app/database.py", line 45, in get_connection
    conn = psycopg2.connect(dsn=DB_DSN)
  File "site-packages/psycopg2/__init__.py", line 127, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwas)
psycopg2.OperationalError: connection to server at "db-prod.internal" (10.0.4.6), port 5432 failed: Connection refused
```

### 🤖 Wygenerowany raport (Output AI)

**Tytuł:** Odmowa połączenia z bazą produkcyjną (`Connection refused`)

**Priorytet:** Krytyczny

**Wyjątek:** `psycopg2.OperationalError`

**Analiza:**
Pula połączeń (`ConnectionPool`) nie może nawiązać sesji z serwerem bazy danych. Host `db-prod.internal` (`10.0.4.6`) odrzuca zapytania na porcie `5432`. Wskazuje to na niedostępność usługi PostgreSQL na maszynie docelowej (usługa zatrzymana/zrestartowana) lub blokadę ruchu na poziomie reguł sieciowych.

**Sugerowany obszar:** `app/database.py` (linia 45) oraz infrastruktura węzła `db-prod.internal`.