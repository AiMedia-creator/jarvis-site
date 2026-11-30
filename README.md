# Jarvis – öffentliche Seite

Drei statische Seiten ohne Build-Schritt: Startseite (`index.html`), Datenschutzerklärung (`datenschutz.html`) und
Impressum (`impressum.html`), dazu `styles.css`. Keine Cookies, kein Tracking, keine Inhalte von Dritten.

Die Seiten sind die Startseite und die Datenschutzerklärung, die im Google-OAuth-Zustimmungsbildschirm von Jarvis
verlinkt sind. Die Datenschutzerklärung beschreibt, was der Jarvis-Code mit Daten tut (Stand 30.11.2026). Sie ist ein
sachlicher Entwurf und ersetzt keine rechtliche Prüfung. Ändert sich im Code, welche Daten wohin gehen, muss sie
angepasst werden.

Lokale Vorschau:

```bash
python3 -m http.server 8792 --directory site
```

Veröffentlicht über GitHub Pages aus dem Repository `AiMedia-creator/jarvis-site` (Branch `main`, Wurzelverzeichnis).
Die Quelle ist dieser Ordner im Jarvis-Projekt; nach einer Änderung den Inhalt dorthin übertragen und pushen.
