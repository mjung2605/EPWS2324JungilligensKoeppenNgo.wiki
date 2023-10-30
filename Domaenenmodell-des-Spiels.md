# Domänenmodell

## Spieler:

**Attribute**:
* Spielername
* Ressourcen (Geld, Saatgut, Werkzeuge)
* Umweltverschmutzungsgrad

**Beziehungen**:
* Besitzt Farm
* Kauft/Versendet Ressourcen

## Farm:

**Attribute**:
* Farmname
* Felder (Liste von Feldobjekten)
* Tiere (Liste von Tierobjekten)

**Beziehungen**:
* Gehört Spieler
* Produziert Nahrungsmittel

## Feld

**Attribute**:
* Bodenqualität
* Bepflanzte Pflanzenart
* Ernteertrag
**Beziehungen**:
* Gehört Farm


## Tier:

**Attribute**:
* Tierart (z.B., Kühe, Hühner)
* Gesundheitszustand
* Produktion (z.B., Milch, Eier)

**Beziehungen**:
* Gehört Farm

## Pflanze:

**Attribute**:
* Pflanzenart (z.B., Weizen, Mais)
* Wachstumsstadium
* Ernteertrag
**Beziehungen**:
* Gehört Feld


## Umweltauswirkungen:

**Attribute**:
* Klimawandel-Effekt (z.B., Dürre, Starkregen)
* CO2-Emissionen
* Umweltverschmutzung

**Beziehungen**:
* Beeinflusst Felder, Tiere und Pflanzen
* Große Unternehmen:

**Attribute**:
* Unternehmensname
* Profitorientierung
* Umweltauswirkungen

**Beziehungen**:
* Kauft Farmen auf
* Beeinflusst Umweltverschmutzung