Life OS v2 — statische PWA
1. ZIP entpacken. Ordnerinhalt über HTTPS auf einem statischen Webhost veröffentlichen (z.B. GitHub Pages, sofern Konto und Nutzungsbedingungen passen).
2. URL in Safari öffnen, Teilen > Zum Home-Bildschirm.
3. Automationen > Standardabläufe hinzufügen oder eigene erstellen. Kalenderdatei exportieren und in Apple Kalender importieren; Kalender-Mitteilungen aktivieren. Importierte Termine werden nicht automatisch aktualisiert. Doppelte Importe vermeiden.
4. Lokale Daten werden pro Website gespeichert. Altes Finanz-/Aufgaben-Backup vor Umzug exportieren und danach importieren. Erinnerungen sind getrennt gespeichert; ICS dient als Export, nicht als vollständiges Backup.
5. Browser-Mitteilungen benötigen Berechtigung; lokale Erinnerungen funktionieren nur bei aktiver App. Kein Server, kein echtes Web Push, keine Cloud-Synchronisation und kein MCP vorhanden. ChatGPT-Automationen separat einrichten.
Test lokal am Computer: python -m http.server 8000 (im entpackten Ordner), dann http://localhost:8000.
