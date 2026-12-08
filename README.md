# Weiterleitung musik.grammarbox.de → musik-trainer.de

Der Musiktrainer läuft unter https://musik-trainer.de/ (Code im Repo `ehma80/singtrainer`).

Dieses Repo bedient nur noch die alte Adresse **musik.grammarbox.de**:

- `index.html` (und gleich `404.html` für alle Unterseiten wie `/leer/` oder `/nachbau`) leitet zur gleichen Seite auf der neuen Adresse weiter
  und nimmt alles mit, was auf dem Gerät gespeichert ist (Profile, Fortschritt, Anmeldung, Lehrkraft-Passwort, Einstellungen).
  Das steht nur im Link-Teil hinter `#` und geht an keinen Server. Ein `#…` aus dem alten Link (Passwort-Mail, Klassen-Link, Paket-Link) kommt mit.
- `sw.js` löscht den alten Offline-Speicher der App auf dieser Adresse.

Die noch ältere Adresse singtrainer.grammarbox.de wird nicht mehr von GitHub bedient (DNS-Eintrag bei Alfahosting löschen oder umleiten).

Bläser-Link: https://musik-trainer.de/?bereich=blaeser
