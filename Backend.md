# Periaate
Backend tarjoaa REST-API rajapinnan.

# Endpointit
## Listaa lait tietyltä vuodelta
- Metodi: GET
- Polku: /api/statute/year/:year
- Parametrit:
  - year: vuosiluku
- Vastaus:
```json
[
    {
        "docYear": 2024,
        "docNumber": 244,
        "docTitle": "Laki jolla on nimi"
    },
    {
        "docYear": 2024,
        "docNumber": 245,
        "docTitle": "Laki jolla on toinen nimi"
    }
]
```

## Listaa lait tietyn hakusanan perusteella
- Metodi: GET
- Polku: /api/statute/keyword/:keyword
- Parametrit:
  - keyword: hakusana
- Vastaus:
```json
[
    {
        "docYear": 2024,
        "docNumber": 244,
        "docTitle": "Laki jolla on nimi"
    },
    {
        "docYear": 2024,
        "docNumber": 245,
        "docTitle": "Laki jolla on toinen nimi"
    }
]
```

## Näytä tietty laki vuoden ja numeron perusteella
- Metodi: GET
- Polku: /api/statute/id/:year/:number
- Parametrit:
  - year: vuosiluku
  - number: dokumentin numero
- Vastaus: [XML-dokumentti](https://data.finlex.fi/assets/tieliikennelaki.xml)
