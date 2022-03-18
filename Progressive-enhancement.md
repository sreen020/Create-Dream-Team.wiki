In deze applicatie heb ik meerdere kleinere PE toegepast. Ik vond het lastig om ze te bedenken maar tijdens een gesprek met Danny kwamen we op een goed idee.

Dit zijn de progressieve enhancements:
- Front-end form validatie
- Straatnaam en stad worden automatisch ingevuld 
- Drag and drop van spelers naar het veld (web api)


## Formulier
In de ideale situatie zou je ook nog een back-end validatie hebben. Maar voor mijn A1 heb ik die nog niet uitgewerkt.

Bij alle velden in dit formulier wordt gevalideerd wanneer de gebruiker typt. Je krijgt de error dus real-time te zien. Er zit wel verschil tussen sommige velden. Hieronder zie je de verschillen:

### Tekstvelden
Wanneer de gebruiker begint met typen komt er een succes icon in beeld. Wanneer de waarde leeg is komt er een warning icon met de beschrijving van de error.

<img width="800" src="https://user-images.githubusercontent.com/55760122/158995671-70701a8d-eeef-4d62-b597-949c2da5cf45.png">
<img width="800" src="https://user-images.githubusercontent.com/55760122/158995673-d09084ec-90a5-46eb-9728-6289268b427a.png">

### Email
Een Email moet een bepaald patroon hebben. Wanneer de gebruiken een onjuiste email invoert die je de onderstaande error. Wanneer de email valide is, krijgt de gebruiker weer het succes icoon te zien.

<img width="800" src="https://user-images.githubusercontent.com/55760122/158995676-a4ee0c0e-1347-47ef-a01f-abfc2863ebb9.png">
<img width="800" src="https://user-images.githubusercontent.com/55760122/158995680-cface237-e0d2-4bc5-8933-8be82f8fbade.png">

### Wachtwoord
Op dit moment heb ik nog weinig eisen aan het wachtwoord gesteld. Ze moeten alleen een waarden hebben en de waarde van beide wachtwoord velden moeten gelijk zijn. Wanneer dit niet het geval is, krijg je weer een error

<img width="800" src="https://user-images.githubusercontent.com/55760122/158995683-f4586bd2-509e-4ce2-8405-68b778c538a0.png">
<img width="800" src="https://user-images.githubusercontent.com/55760122/158995686-89085034-01a3-4659-bf1c-9616ea207bd4.png">



## Straatnaam autofill

Zie: <a href="https://github.com/sreen020/Create-Dream-Team/wiki/Third-party-API">deze pagina</a>


## Drag and drop
Binnen deze applicatie is het mogelijk om spelers op de door jouw gekozen positie te slepen. Dit gebeurt m.b.v. de drag and drop webapi. 
Natuurlijk heb je wel javascript nodig om dit te kunnen uitvoeren

Wanneer de gebruiker geen javascript gebruikt is deze functionaliteit nog steeds te gebruiken. In plaats van de drag and drop komen hier nu select velden waarmee de gebruiker de naam kan selecteren die in de linker kolom staat. 

<img width="800" src="https://user-images.githubusercontent.com/55760122/159006153-e6c9164e-87ef-4a10-84d7-d1f0b9b74bfa.png">


Wanneer de gebruiker wel javascript gebruikt ziet het dit anders. Er staan nu posities in het veld. De gebruiker kan een speler uit de linker kolom pakken en slepen naar de positie waar hij deze speler wilt hebben. Deze speler komt dan op deze positie te staan. Wanneer je iets wilt aanpassen kan hem gewoon weer oppakken en terug slepen naar de "drop here" kolom die verschijnt tijdens het slepen.

<img width="800" src="https://user-images.githubusercontent.com/55760122/159006630-44c4c9f0-aac8-4cc3-a560-e8242525a67c.png">
