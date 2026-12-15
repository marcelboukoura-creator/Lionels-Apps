# Lios Sammelkarten

Statischer Export für GitHub Pages. Der Quellcode bleibt im privaten Origin-Repository:

https://origin.cursor.com/git/mb-f5vb6/Lios-Sammelkarten.git

Gebaut mit `STATIC_EXPORT=1` und `NEXT_PUBLIC_BASE_PATH=/Lionels-Apps/sammelkarten`.

Die Erkennung liest den Namensstreifen und die Sammelnummer und sucht die Karte direkt bei TCGdex. Die Euro-Preise sind Cardmarket-Indizes (niedrig, Schnitt, Hoch) mit Datum. pokemontcg.io ist nur der Ersatz, wenn TCGdex nichts liefert. Es wird kein API-Schlüssel verwendet.
