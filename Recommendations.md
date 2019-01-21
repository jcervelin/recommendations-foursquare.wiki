## Call Recommendations API

REQUEST

**limit** is the limit of nodes the foursquare API can bring.

**name** is the name to be search.


``` Javascript
curl -X GET "http://localhost:8080/api/recommendations?limit=10&name=London" -H "accept: */*"
```
RESPONSE
``` Javascript
[
  {
    "name": "Hyde Park",
    "fullAddress": "Serpentine Rd (Park Ln), London, Greater London, W2 2TP, United Kingdom"
  },
  {
    "name": "Hampstead Heath",
    "fullAddress": "E Heath Rd, London, Greater London, NW3 2PT, United Kingdom"
  },
  {
    "name": "Regent's Park",
    "fullAddress": "Chester Rd, London, Greater London, NW1 4NR, United Kingdom"
  },
  {
    "name": "Primrose Hill",
    "fullAddress": "Primrose Hill Rd, London, Greater London, NW3 3DS, United Kingdom"
  },
  {
    "name": "Greenwich Park",
    "fullAddress": "Maze Hill (Charlton Way), Greenwich, Greater London, SE10 9NF, United Kingdom"
  },
  {
    "name": "St James's Park",
    "fullAddress": "The Mall (Horse Guards Rd), London, Greater London, SW1A 2BJ, United Kingdom"
  },
  {
    "name": "Kensington Gardens",
    "fullAddress": "Kensington Rd (Bayswater Rd), London, Greater London, W2 3XA, United Kingdom"
  },
  {
    "name": "Royal Albert Hall",
    "fullAddress": "Kensington Gore, Queen's Gate, Greater London, SW7 2AP, United Kingdom"
  },
  {
    "name": "Borough Market",
    "fullAddress": "Southwark St, London, Greater London, SE1 1TL, United Kingdom"
  },
  {
    "name": "Royal Botanic Gardens (Royal Botanic Gardens, Kew)",
    "fullAddress": "Kew Rd, Kew, Greater London, TW9 3AB, United Kingdom"
  }
]
```
