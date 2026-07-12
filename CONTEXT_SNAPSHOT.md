# 📦 System Magazynowy dla Produkcji Spożywczej - Stan Projektu

## 📌 Status projektu: Wyszukiwanie wymagań (Przed spotkaniem)
## 🎯 Kamień Milowy: Zebranie danych od Kierownika Produkcji

---

### 1. Ustalona Architektura MVP
- **Frontend:** Streamlit (Uproszczony formularz, 3 zakładki)
- **Backend:** FastAPI (Logika biznesowa przeliczania ubytków i BoM)
- **Baza Danych:** SQLite + SQLAlchemy (Relacje jeden-do-wielu)

### 2. Zmapowane Wyzwania Domenowe
- [x] Rozdzielenie Magazynu Głównego od Hali Produkcyjnej
- [x] Odpisywanie strat na koniec partii/zmiany
- [ ] Przeliczniki jednostek (UOM: Skrzynka -> Gramy)
- [ ] Współczynnik wydajności surowca (Yield % / obierki / kurczenie)
- [ ] Identyfikowalność partii surowców (Traceability dla Sanepidu)

### 3. Następny Krok (Backlog)
- [ ] Przeprowadzenie wywiadu z Kierownikiem Produkcji (Zadanie dla Dewelopera)
- [ ] Zaprojektowanie pierwszego szkieletu tabel SQL na podstawie zebranych danych