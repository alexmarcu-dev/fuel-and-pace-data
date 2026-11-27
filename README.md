# Fuel & Pace — date publice

Lista de curse pe care aplicația Fuel & Pace o descarcă (cel mult o dată pe zi):
`https://raw.githubusercontent.com/alexmarcu-dev/fuel-and-pace-data/main/races.json`

Cum actualizezi o dată:
1. Schimbă `date` (YYYY-MM-DD) la cursa respectivă și pune `"confirmed": true` dacă organizatorul a anunțat-o.
2. Pune ziua de azi la `updated`.
3. Commit pe `main`. Telefoanele preiau lista în cel mult 24 de ore.

Aplicația validează fișierul; dacă un câmp e greșit, îl ignoră și păstrează lista pe care o are.
O verificare săptămânală caută datele anunțate și propune modificările ca pull request, cu sursele.
