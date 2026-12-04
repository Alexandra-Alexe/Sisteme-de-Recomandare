# Lab 06 - Recommender Systems - Recombee

## 1. Descrierea laboratorului

În cadrul acestui laborator am continuat lucrul cu platforma Recombee și cu dataset-ul din domeniul cinematografic (`movies_clean.csv`), care conține 4000 de filme încărcate în laboratorul anterior.

Scopul laboratorului este generarea utilizatorilor și a interacțiunilor de tip vizualizare, precum și obținerea recomandărilor de filme pentru un utilizator.

## 2. Generarea utilizatorilor și a interacțiunilor

- **Număr de utilizatori sintetici:** 20 (`user_001` – `user_020`).
- **Utilizator demonstrativ:** `demo_user`.
- **Număr total de utilizatori:** 21.
- **Număr total de interacțiuni trimise:** 153.
- **Tipul interacțiunilor:** `AddDetailView`.
- **Crearea automată a utilizatorilor:** `cascade_create=True`.
- **Generarea aleatorie:** `RANDOM_SEED = 42`.

Interacțiunile au fost generate utilizând ID-urile filmelor din dataset-ul `movies_clean.csv`.

## 3. Trimiterea interacțiunilor în Recombee

Interacțiunile au fost trimise folosind SDK-ul oficial Recombee pentru Python și cereri de tip `Batch`, în două loturi:

- Primul lot: 100 de interacțiuni.
- Al doilea lot: 53 de interacțiuni.

Implementarea a fost realizată în fișierul `recombee_interactions.py`.

## 4. Recomandările obținute

Pentru utilizatorul `demo_user` a fost apelată metoda `RecommendItemsToUser`, utilizând parametrul `return_properties=True`.

Au fost obținute următoarele 5 recomandări:

| ID film | Titlu | Gen | Scor | An |
|---|---|---|---|---|
| 2087 | Sneakers | Comedy | 7.1 | 1992 |
| 1648 | Home Alone | Comedy | 7.6 | 1990 |
| 1448 | Field of Dreams | Drama | 7.5 | 1989 |
| 1135 | Death Wish 4: The Crackdown | Action | 5.4 | 1987 |
| 3915 | Jay and Silent Bob Strike Back | Comedy | 6.8 | 2001 |

## 5. Verificarea în Recombee Admin UI

În platforma Recombee au fost verificați cei 21 de utilizatori creați în secțiunea Users.

De asemenea, în secțiunea Interactions a utilizatorului `demo_user` au fost confirmate interacțiunile de tip Detail View.

## 6. Concluzii

Scriptul Python a fost executat fără erori, utilizatorii și interacțiunile au fost înregistrate în Recombee, iar sistemul a returnat recomandări de filme pentru utilizatorul demonstrativ.