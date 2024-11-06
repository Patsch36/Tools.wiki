Hier ist eine Beschreibung des Skripts in Markdown, die für ein GitHub-Wiki geeignet ist:

---

# Bildskalierungsskript

Dieses Python-Skript dient dazu, Bilder zu skalieren, indem es den Benutzer auffordert, den Skalierungsfaktor und den Dateinamen als Eingabeparameter bereitzustellen. Das Skript verwendet die `Pillow`-Bibliothek, um die Größe des Bildes zu ändern und das Ergebnis zu speichern.

## Anforderungen

- Python 3.x
- `Pillow`-Bibliothek (für die Bildverarbeitung)

Installieren Sie `Pillow` mit folgendem Befehl:
```bash
pip install Pillow
```

## Funktionsweise

Das Skript liest ein Bild, skalieren es entsprechend dem angegebenen Skalierungsfaktor und speichert es unter einem neuen Dateinamen. Der neue Dateiname enthält den Skalierungsfaktor, um die Versionen zu unterscheiden.

### Parameter

Das Skript erwartet zwei Parameter:

1. **Dateiname** (`filename`): Der Pfad zum Bild, das skaliert werden soll.
2. **Faktor** (`factor`): Der Skalierungsfaktor, der angibt, wie viel das Bild vergrößert oder verkleinert werden soll. Ein Wert von `1.0` bedeutet keine Änderung der Größe.

### Verwendung

```bash
python script.py <Dateiname> <Faktor>
```

- **`<Dateiname>`**: Der Pfad zum Bild, das skaliert werden soll (z. B. `image.jpg`).
- **`<Faktor>`**: Der Skalierungsfaktor (z. B. `0.5` für eine Verkleinerung um die Hälfte oder `2` für eine Verdopplung der Größe).

### Beispiel

#### Beispiel 1: Bild um den Faktor 1.5 vergrößern

```bash
python script.py image.jpg 1.5
```

Dies skaliert das Bild `image.jpg` um den Faktor 1.5 und speichert es als `image_resized_1.5.jpg`.

#### Beispiel 2: Bild um den Faktor 0.5 verkleinern

```bash
python script.py image.jpg 0.5
```

Dies verkleinert das Bild `image.jpg` um den Faktor 0.5 und speichert es als `image_resized_0.5.jpg`.

### Fehlerbehandlung

Das Skript gibt eine Fehlermeldung aus, wenn:
- Der Dateiname ungültig oder das Bild nicht geladen werden kann.
- Der Skalierungsfaktor kein gültiger numerischer Wert ist.
  
## Code-Details

- **Bildverarbeitung**: Das Skript öffnet das Bild und berechnet die neue Größe basierend auf dem angegebenen Skalierungsfaktor. Die Methode `Image.Resampling.LANCZOS` wird verwendet, um die beste Qualität beim Skalieren zu gewährleisten.
- **Dateinamensbildung**: Der neue Dateiname setzt sich aus dem Originalnamen und dem Skalierungsfaktor zusammen (z. B. `image_resized_1.5.jpg`).