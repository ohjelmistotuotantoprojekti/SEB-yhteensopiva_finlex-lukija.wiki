# Periaate
Backend tarjoaa REST-API rajapinnan.

# Endpointit
## Listaa lait tietyltä vuodelta
- Metodi: GET
- Polku: /api/statute/year/:year/:language
- Parametrit:
  - year: vuosiluku
  - language: kieli ('fin' tai 'swe')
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
- Polku: /api/statute/keyword/:keyword/:language
- Parametrit:
  - keyword: hakusana
  - language: kieli ('fin' tai 'swe')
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

## Näytä tietty laki
- Metodi: GET
- Polku: /api/statute/id/:year/:number/:language
- Parametrit:
  - year: vuosiluku
  - number: dokumentin numero
  - language: kieli ('fin' tai 'swe')
- Vastaus: [XML-dokumentti](https://data.finlex.fi/assets/tieliikennelaki.xml)

## Näytä tietyn lain rakenne
- Metodi: GET
- Polku: /api/statute/structure/id/:year/:number/:language
- Parametrit:
  - year: vuosiluku
  - number: dokumentin numero
  - language: kieli ('fin' tai 'swe')
- Vastaus:
```json
{
  "1 luku - Yleiset säännökset": {
    "id": "chp_1__heading",
    "content": [
      {
        "1 § - Lain tavoite": {
          "id": "chp_1__sec_1__heading",
          "content": []
        }
      },
      {
        "2 § - Lain soveltamisala": {
          "id": "chp_1__sec_2__heading",
          "content": []
        }
      },
    ]
  },
  "2 luku - Toiset säännökset": {
    "id": "chp_2__heading",
    "content": [
      {
        "1 § - Lain toinen tavoite": {
          "id": "chp_2__sec_1__heading",
          "content": []
        }
      },
      {
        "2 § - Lain toinen soveltamisala": {
          "id": "chp_2__sec_2__heading",
          "content": []
        }
      },
    ]
  }
```
