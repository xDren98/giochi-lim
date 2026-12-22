# 🌟 Piattaforma Giochi LIM - Scuola Gesù Eucaristico

Piattaforma didattica per la Lavagna Interattiva Multimediale (LIM), touchscreen, tablet e PC.
Tutti i giochi sono progettati per lezioni coinvolgenti nella scuola primaria, con pronuncia audio inglese, controlli touch e interfaccia ad alto contrasto.

---

## 📁 Struttura del Progetto (18 Giochi Interattivi)

```text
giochi-lim/
├── index.html                                  # Portale principale con menu per classi, ricerca e fullscreen
├── README.md                                   # Guida del portale
└── games/                                      # Cartella contenente i singoli giochi HTML
    ├── educational-speech.js                   # Motore pronuncia British English HD (/api/tts + fallback)
    ├── gioco_LIM_forme_geometriche.html        # Classe 1ª: Magic Shapes (Geometria & Inglese)
    ├── gioco_LIM_froggy_space.html             # Classe 1ª: Froggy's Space Adventure (In/Out, Left/Right, Front/Back)
    ├── gioco_LIM_spatial_indicators.html       # Classe 1ª: Where Is It? (Spatial Indicators)
    ├── gioco_LIM_body_parts.html               # Classe 2ª: My Body Parts (Abbinamento Parola-Immagine)
    ├── gioco_LIM_my_body_game.html             # Classe 2ª: My Body Game (Word Match & Missing Vowel a squadre)
    ├── gioco_LIM_body_adventure.html           # Classe 2ª: The Body Adventure (Simon Says, Monster Lab, Memory)
    ├── word_image_match.html                   # Classe 2ª: Word & Picture Match! (Days, Body, Animals, Food, School, Clothes)
    ├── gioco_LIM_clothes_infinito.html         # Classe 2ª: Clothes Quest! (Gioco Infinito Abbigliamento & Colori)
    ├── days_of_the_week.html                   # Classe 3ª: Days of the Week (Learn, Flashcards, Quiz, Order, Match)
    ├── gioco_LIM_verb_to_be.html               # Classe 3ª: To Be Explorers! (Gioco Infinito: Affermativa, Negativa, Interrogativa)
    ├── ninja_cat_prepositions.html             # Classe 4ª: Ninja Cat Prepositions (Team Scoreboard & Luoghi)
    ├── biology_quiz_lim.html                   # Classe 4ª: The Great Micro-Quiz (Scienze CLIL: Cellule, Virus, Batteri)
    ├── gioco_LIM_have_got.html                 # Classe 4ª: Have Got Heroes! (Gioco Infinito Verbo Avere: + / - / ?)
    ├── gioco_LIM_school_subjects.html          # Classe 5ª: School Subjects Challenge (Quiz, Orario, Speaking & Glossario)
    ├── gioco_LIM_daily_routine_invalsi.html    # Classe 5ª: A Day in English! — Missione INVALSI (4 Abilità)
    ├── gioco_LIM_avverbi_frequenza_infinito.html # Classe 5ª: Frequency Quest! (Gioco Infinito Avverbi di Frequenza)
    ├── gioco_LIM_present_simple_infinito.html  # Classe 5ª: Present Simple Arena! (Gioco Infinito 5 Sfide)
    └── gioco_LIM_jobs_workplace.html           # Classe 5ª: Jobs & Workplaces! (Gioco Infinito 16 Mestieri)
```

---

## 🚀 Come aggiungere un nuovo gioco

1. **Inserisci il file HTML** dentro la cartella `games/`, es. `games/mio_nuovo_gioco.html`.
2. Aggiungi il pulsante Home nel tuo gioco:
   ```html
   <a href="../index.html" class="btn-ctrl">🏠 Menu Giochi</a>
   ```
3. Registra il nuovo gioco nell'array `GIOCHI` all'interno di `index.html`.
4. Salva il file: la card comparirà automaticamente nel portale con i rispettivi filtri per classe!

## 🛠️ Tecnologie

- HTML, CSS e JavaScript vanilla, senza framework
- Web Speech API e sintesi vocale per la pronuncia inglese
- Deploy su Netlify

## ▶️ Come si usa

Apri `index.html` nel browser, oppure visita la versione pubblicata su Netlify. Dal portale puoi filtrare i giochi per classe, cercarli per nome e avviarli a schermo intero sulla LIM.

## 👤 Autore

Antonio Mello — [@xDren98](https://github.com/xDren98)
