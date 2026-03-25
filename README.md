# Trylma - (Chińskie warcaby)
Chiński warcaby wykonane w javie z prostym GUI działąjące na zasadzie serwer klient z kilkoma trybami rozgrywki. Projekt obsługuje zapis wykonywanych ruchów do sql-owej bazy danych i możliwość ich odtworzenia oraz grę przeciwko niezbyt inteligentnemu botowi

## Technologie
* Język: Java
* Sieć: Sockets
* Baza danych: SQL/JDBC
* Interfejs: JavaFX

## Struktura
   W głównym źródle znajdują się klasy obsługi samej gry oraz pliki inicjujące gracza, serwer i bota 
* `BazaDanychMK2/` – Obsługa bazy danych.
* `Komunikacja/` – Kontrolery GUI oraz wątki serwera, gracza i bota.
* `Plansza/` – Obkiety planszy i pola.
* `Zasady/` - Obsługuje różne konfiguracje gry w zależności od wybranego trybu

## Krótko o bocie
Bot urzywa prostego algorytmu gdzie stara się zrobić najdłuższy ruch swoim pionkiem jednocześnie starając się trzymać swoje pionki w grupie aby móc skorzystać z mechaniki przeskakiwania
