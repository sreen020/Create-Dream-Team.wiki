## Onderzoek
Om de juiste API te vinden voor mijn applicatie heb ik veel op internet gezocht. Zo kwam ik de website: https://rapidapi.com/ tegen. Deze bevat enorm veel gratis API’s. Mijn concept gaat over amateur voetbal dus welke API past hier nou bij? Ik heb de volgende API’s bekeken:

- Weer API (wel weer het is tijden de volgende wedstrijd)
- Eredivisie API (Misschien kan ik de teams ergens voor gebruiken)
- Adres check API (Zorgt voor een soepele register flow voor de gebruiker en ik kan de data valideren voor deze in de database komt)

## Implementatie
Ik heb uiteindelijk gekozen voor de Adres check API. Deze heb ik geïmplementeerd op de register pagina. De gebruiker kan zijn/haar postcode en huisnummer invullen en de straatnaam en stad worden automatisch ingevuld. Wanneer deze API deze gegevens niet kent kan de gebruiker geen account aanmaken. Hierdoor valideer ik de data voor deze in de database komt.

```
const validateAdres = () => {
  zipcode.value.length === 6 && houseNum.value && fetchAdres();

  async function fetchAdres() {
    const city = document.getElementById('city');
    const streetName = document.getElementById('street_name');

    const url = `https://postcode.tech/api/v1/postcode/full?postcode=${zipcode.value}&number=${houseNum.value}`;
    const options = {
      headers: {
        Authorization: 'Bearer ' + '02eac706-b8f3-455c-a1f5-3272692676a1',
      },
    };

    const response = await fetch(url, options);
    const data = await response.json();

    data.city ? (city.value = data.city) : (city.value = '');
    data.street ? (streetName.value = data.street) : (streetName.value = '');
  }
};

```

In de code hierboven zie je het volgende gebeuren:
- Wanneer de gebruiker 6 characters in het postcode veld en minimaal 1 cijfer in het huisnummer veld heeft ingevoerd, wordt de fetchAdres functie ge-invoked.
- In deze fetchAdres functie wordt data van de api gehaald, deze data komt overeen met de gegevens die zijn ingevoerd door de gebruiker
- Deze opgehaalde data vul ik nu in de “straatnaam” en “stad” velden


<img width="800" src="https://user-images.githubusercontent.com/55760122/158993235-9360b607-09d5-48dc-8cee-141ad87c177f.png">
<img width="800" src="https://user-images.githubusercontent.com/55760122/158993300-2e244f7e-5d06-4007-a802-f8a80ebddc5e.png">


