# Dokumentation

Es stehen mehrere Endpunkte zur Verfügung, diese können mit `HTTP GET` abgefragt werden. Die Endpunkte geben alle möglichen Ausgaben zurück, "Stuttgart" gibt also die Wahlkreise "Stuttgart I" und "Stuttgart II" zurück.

### Wahlkreis nach PLZ

**Endpunkt:** /getwkbyplz

Informationen über die Bundestagswahlkreise nach PLZ. 

**Variable zum übergeben:** `plz` (?plz=70190)

**Rückgabe:** JSON Objekt mit Wahlkreisnummer und Name, Informationen zu Landkreis und Bundesland.

### Wahlkreis nach Gemeinde

**Endpunkt:** /getwkbyname

Informationen über die Bundestagswahlkreise nach Gemeindename. 

**Variable zum übergeben:** `name` (?name=Stuttgart)

**Rückgabe:** JSON Objekt mit Wahlkreisnummer und Name, Informationen zu Landkreis und Bundesland, sowie Postleitzahlen im Wahlkreis.

### Wahlkreis nach Name

**Endpunkt:** /getwkbywkname

Informationen über die Bundestagswahlkreise nach Name. 

**Variable zum übergeben:** `name` (?name=Stuttgart)

**Rückgabe:** JSON Objekt mit Wahlkreisnummer und Name, Informationen zu Landkreis und Bundesland, sowie Postleitzahlen im Wahlkreis.

### Wahlkreis nach Wahlkreisnummer

**Endpunkt:** /getwkbywknum

Informationen über die Bundestagswahlkreise nach Nummer. 

**Variable zum übergeben:** `number` (?number=30)

**Rückgabe:** JSON Objekt mit Wahlkreisnummer und Name, Informationen zu Landkreis und Bundesland, sowie Postleitzahlen im Wahlkreis.

### Kreisverbände

**Endpunkt:** /getkv

Informationen über die Kreisverbände der Piratenpartei

**Variable zum übergeben:** `kreis` (?kreis=Landkreis...)

**Rückgabe:** JSON Objekt mit Kreisverband und Infos zum Verband.

### Bezirksverbände

**Endpunkt:** /getbzv

Informationen über die Bezirksverbände der Piratenpartei

**Variable zum übergeben:** `bezirk` (?kreis=Regierungsbezirk...)

**Rückgabe:** JSON Objekt mit Bezirksverband und Infos zum Verband.

### Landesverband

**Endpunkt:** /getlv

Informationen über die Landesverbände der Piratenpartei

**Variable zum übergeben:** `bundesland` (?kreis=Berlin)

**Rückgabe:** JSON Objekt mit Landesverband und Infos zum Verband.

### Landtagswahlkreise nach PLZ

**Endpunkt:** /getbwwkbyplz

Informationen über die Landtagswahlkreise nach PLZ.

**Variable zum übergeben:** `plz` (?plz=70190)

**Rückgabe:** JSON Objekt mit Informationen zum Landtagswahlkreis, Landkreis und Bezirk.

### Landtagswahlkreise nach Gemeinde

**Endpunkt:** /getbwwkbyname

Informationen über die Landtagswahlkreise nach Gemeinde.

**Variable zum übergeben:** `name` (?name=Welzheim)

**Rückgabe:** JSON Objekt mit Informationen zum Landtagswahlkreis, Landkreis und Bezirk.

### Landtagswahlkreise nach Wahlkreisname

**Endpunkt:** /getbwwkbywkname

Informationen über die Landtagswahlkreise nach Wahlkreisname.

**Variable zum übergeben:** `name` (?name=Stuttgart)

**Rückgabe:** JSON Objekt mit Informationen zum Landtagswahlkreis, Landkreis und Bezirk.




