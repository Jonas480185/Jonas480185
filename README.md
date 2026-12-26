<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Jonas480185/Jonas480185/main/assets/profil-mobil.svg">
  <img src="https://raw.githubusercontent.com/Jonas480185/Jonas480185/main/assets/profil.svg" width="100%" alt="Jonas Lunkwitz · Wirtschaftsinformatik an der Universität Münster">
</picture>

Ich entwickle Webanwendungen mit KI-Agenten und leite bei [Münster.AI](https://muensterai.com/) ein **fünfköpfiges Projektteam**. Für eine gemeinnützige Organisation in Münster bauen wir eine neue Website und vereinfachen den Weg zur Online-Spende.

Die Website von Münster.AI habe ich entwickelt und später [Münster.AI Science](https://muensterai.com/science) angebunden. Dort können Forschende der Universität Münster eigene Projekte für studentische Teams einreichen.

[LinkedIn](https://www.linkedin.com/in/jonas-lunkwitz/) · [Menta](https://github.com/Jonas480185/menta) · [Semester Cockpit](https://github.com/Jonas480185/semester-cockpit) · [Arbeitsweise](#wie-ich-mit-ki-arbeite)

## [Menta](https://github.com/Jonas480185/menta) · Ernährungstagebuch

Aus „200 g Lachs, 150 g Reis und Brokkoli“ macht Menta drei Einträge. Ein Parser erkennt Mengen und Einheiten. Die PostgreSQL-Suche findet passende Einträge unter **17.986 Lebensmitteln** und die App markiert geschätzte Portionen. Die Eingabe funktioniert [ohne Sprachmodell](https://github.com/Jonas480185/menta/blob/main/docs/entscheidungen/0005-texteingabe-ohne-llm.md).

<a href="https://github.com/Jonas480185/menta">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jonas480185/menta/main/docs/media/hero-dark.webp">
    <img width="100%" src="https://raw.githubusercontent.com/Jonas480185/menta/main/docs/media/hero-light.webp" alt="Menta auf dem Smartphone mit der erkannten Mahlzeit, dem Tagesbudget und dem Tagebuch vom Vortag">
  </picture>
</a>

**Was passiert, wenn sich ein Rezept ändert?** Menta speichert die Nährwerte jeder Portion direkt im Tagebucheintrag. Wenn ich heute das Rezept ändere oder lösche, bleiben die Werte von gestern erhalten.

[Architektur](https://github.com/Jonas480185/menta/tree/main/docs/entscheidungen) · [Datenintegrität](https://github.com/Jonas480185/menta/blob/main/src/server/services/logging/entry-integrity.test.ts) · [1.704 Tests und 5 E2E-Tests bestanden](https://github.com/Jonas480185/menta/actions/runs/51877642588)

## [Semester Cockpit](https://github.com/Jonas480185/semester-cockpit) · Lernplanung mit KI-Agenten

Im Cockpit plane ich meine Klausuren und Lernblöcke. Über das **Model Context Protocol (MCP)** können KI-Agenten in meiner privaten Instanz das passende Übungsblatt öffnen und festhalten, wo ich Hilfe brauchte. Ein neuer Chat kann an derselben Aufgabe weiterarbeiten.

[![Semester Cockpit mit den heutigen Lernblöcken und dem Zeitbudget für die Woche](https://raw.githubusercontent.com/Jonas480185/semester-cockpit/main/docs/media/hero.png)](https://github.com/Jonas480185/semester-cockpit)

**Wann beherrsche ich ein Thema?** Ein erledigter Lernblock zählt als Übung. Das Cockpit bestätigt ein Thema erst, wenn ich mich selbst als sicher einschätze und im letzten Test ohne Hilfe mindestens 80 % erreicht habe.

[Demo lokal starten](https://github.com/Jonas480185/semester-cockpit#lokal-starten) · [Datenmodell und MCP-Werkzeuge](https://github.com/Jonas480185/semester-cockpit/blob/main/docs/heute-und-fachchats.md)

## Wie ich mit KI arbeite

Ich lege fest, was die Anwendung können soll und woran ich das Ergebnis messe. **Claude Code und Codex** schreiben einen Großteil des Codes. Häufig lasse ich einen Agenten die Arbeit des anderen unabhängig prüfen.

Bei einem Website-Prototyp liefen alle Standardtests durch. Erst als Codex im Browser die Textabstände vergrößerte, fiel auf, dass bei 1.024 Pixeln Fensterbreite fast der gesamte Spendenbutton aus dem Bild rutschte.

Die Navigation wechselt jetzt früher ins kompakte Menü. Ein neuer Test prüft Schriftgrößen und Textabstände auf 15 Seiten. Die alte Version bestand **150 von 196 Prüfungen**, die korrigierte **196 von 196**.

---

Ich freue mich über Projektideen, Praktika und Werkstudentenstellen im Bereich KI und Softwareentwicklung. Schreib mir gerne auf [LinkedIn](https://www.linkedin.com/in/jonas-lunkwitz/).
