## Waarom deze API
Om de geo locaties uit de RDW dataset om te zetten naar plaatsnamen heb ik [OpenCage Geocoding API](https://opencagedata.com/api) gebruikt. In eerste instantie wilde ik de Google Maps API gebruiken, maar om een account aan te maken moet je je credicard gegevens invoeren en ik heb geen creditcard. Verder moest de request ook niet verplicht komen vanaf een https. Dit was voor mij ook noodzakelijk.

## Data request
Om een request te doen moet de URl er zo uitzien: https:/api.opencagedata.com/geocode/v1/json?q= **LAT** + **LNG** &key= **YOUR-API-KEY**

Deze API had echter wel twee beperkingen:
- max 2500 requests per dag
- max 1 request per seconde

