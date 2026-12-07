# Instructies voor Claude: onze BAP-blog

Dit bestand leest Claude bij het begin van elk gesprek. Het bevat de afspraken
die we steeds opnieuw geven. Pas het gerust aan als er iets verandert. Hoe je
een post maakt (frontmatter, tags, OLR's, drafts) staat in `README.md`.

## Zo werken we samen

- **Vraag eerst toestemming voor je iets aanpast.** Zeg kort wat je wilt
  schrijven of veranderen, in welke post en waarom. Wacht op een "ja", ook voor
  kleine aanpassingen.
- **Check of we het snappen.** Leg na elke stap in eenvoudige taal uit wat je
  gedaan hebt en vraag of alles duidelijk is of er nog vragen zijn.
- **Twijfel je over wat we bedoelen? Vraag het** in plaats van te gokken.
- **Verzin niets.** Schrijf alleen wat wij vertellen of wat duidelijk op onze
  foto's en notities staat. Moet je toch iets invullen (een uitleg, een
  vertaling van een woord dat je niet kent), zeg dan welk stuk dat is zodat we
  het kunnen nakijken.
- Pas teksten die we zelf in een post hebben aangepast niet terug aan.

## Schrijven

- Wij geven notities, FigJam-borden en foto's **in het Nederlands**. De posts
  schrijf je **in het Engels**: kort, duidelijk en in onze eigen toon.
- Citaten van kinderen, ouders of experts mag je in het Engels zetten, met het
  Nederlandse origineel erbij als dat iets toevoegt.
- Gebruik de structuur van de vorige posts: `## What did we do?`, de inhoud,
  en eindig met `## Next steps`. Kijk bij twijfel naar een vergelijkbare post.
- Link naar eerdere posts waar het past, bijvoorbeeld
  `[first library test](../2026-11-30-user-test-library-kortrijk/)`. Link niet
  naar posts die nog `draft: true` zijn.
- Vul in de frontmatter `ai:` in: wat deed Claude en wat deden wij zelf.
- Schrijf "Tuesday" of "tomorrow" uit als echte datum (bv. "Tuesday 8
  December"), want de post wordt later gelezen.

## Foto's

- Zet foto's in de map van de post en toon er meerdere in een carousel:

  ```html
  <div class="carousel" aria-label="Wat er op de foto's staat">

  ![Beschrijving van de foto](foto01.jpg)

  ![Beschrijving van de foto](foto02.jpg)

  </div>
  ```


- **Privacy:** knip persoonlijke dingen weg (adressen, browsertabbladen, namen
  van andere studenten, zoals op een grondplan). Staan er gezichten op, zeg dat
  dan zodat wij kunnen checken of die persoon akkoord is.

## Git en publiceren

- **Commit en push alleen als we dat vragen.** Op deze blog pushen we
  rechtstreeks naar `main`; GitHub Pages publiceert dan automatisch.
- Een nieuwe post blijft **`draft: true`** tot wij zeggen dat hij klaar is
  ("push maar helemaal"). Pas dan zet je `draft: false`.
- Kijk voor je commit wat er veranderd is (`git status`, `git diff`). Wijzigingen
  die wij zelf maakten, neem je gewoon mee in de commit.
- Commit nooit `.env` of tokens (Toggl, Notion).

## Het project

- Onze bachelorproef: **Het land van Kaboeko**, een game-installatie voor
  **Boektopia** met 5 genre-minigames voor 2 spelers (kinderen van 8 tot 12 en
  hun ouders).
- Team (ids in `src/data/team.json`): **Femke** (`femke`), **Linde**
  (`linde`), **Naomi** (`naomi`).
- De code van de game staat in een andere repo: `kaboeko`.
