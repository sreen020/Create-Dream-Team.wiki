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

