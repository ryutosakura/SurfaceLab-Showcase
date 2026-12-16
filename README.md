# SurfaceLab

**Werkzeug zur Aufbereitung von 3D-Scan-Texturen für PBR-Materialien.**

Eine Scan-Textur hält die Farbe einer Oberfläche fest. Für ein PBR-Material braucht es zusätzlich Informationen darüber, wie rau oder metallisch einzelne Bereiche sind. SurfaceLab setzt bei der Albedo-Textur an und hilft dabei, daraus Roughness- und Metalness-Maps abzuleiten und gezielt zu bearbeiten.

So lassen sich beispielsweise blankes Metall, Patina und Ablagerungen auf einer gescannten Oberfläche unterschiedlich behandeln. In der interaktiven 3D-Vorschau lässt sich direkt beurteilen, wie sich die Änderungen auf Glanz und Reflexionen auswirken.

## Textur und Material-Maps vergleichen

Der Vergleich zeigt dieselbe Oberfläche als ursprüngliche Scan-Textur und als bearbeitete Material-Map. Am Beispiel von Bronze lässt sich nachvollziehen, welche Bereiche für die Materialbearbeitung getrennt erfasst wurden.

![Vergleich zwischen Scan-Textur und bearbeiteter Material-Map](screenshots/texturvergleich.png)

## Material in der 3D-Vorschau prüfen

Die bearbeiteten Maps werden auf das 3D-Modell angewendet. In der Vorschau lässt sich die Oberfläche aus verschiedenen Blickwinkeln betrachten und prüfen, wie sich die Materialeigenschaften auf das Erscheinungsbild auswirken.

![Dieselbe Scan-Oberfläche mit bearbeiteten PBR-Maps in der 3D-Vorschau](screenshots/3d-vorschau.png)

## Funktionen

- Roughness- und Metalness-Maps aus Scan-Albedo ableiten und bearbeiten
- Auswählen und erstellen von Materialabhängigen Presets
- Materialbereiche mit Pinsel, Zauberstab, Lasso und Polygon-Auswahl erfassen
- Anpassungen in Ebenen organisieren
- Albedo und Material-Maps über einen Vergleichsregler gegenüberstellen
- Die bearbeitete Oberfläche am geladenen 3D-Modell prüfen

## Entwicklungsstand

**Aktuell in Entwicklung.** Der Schwerpunkt liegt auf der gezielten Bearbeitung einzelner Materialbereiche und ihrer Beurteilung am 3D-Modell.

**Nächster Meilenstein:** Ein geführtes Tutorial für den ersten Start, das die zentralen Arbeitsschritte direkt in der Oberfläche erklärt.
