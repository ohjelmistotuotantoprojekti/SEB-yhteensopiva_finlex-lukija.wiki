# Periaate
Backend tarjoaa REST-API rajapinnan lakien hakemiselle. Oikeuskäytäntö haetaan graafisen käyttöliittymän kautta erikseen. Tämän vuoksi lainsäädäntö endpointit palauttavat lähtökohtaisesti XML-muotoa, kun taas oikeuskäytäntötiedostoja käsitellään HTML-muotoisina.  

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
[
    {
        "name": "1 luku - Yleiset säännökset",
        "id": "chp_1__heading",
        "content": [
            {
                "name": "1 § - Lain tavoite",
                "id": "chp_1__sec_1__heading",
                "content": []
            },
            {
                "name": "2 § - Lain soveltamisala",
                "id": "chp_1__sec_2__heading",
                "content": []
            },
            {
                "name": "3 § - Määritelmät",
                "id": "chp_1__sec_3__heading",
                "content": []
            },
            {
                "name": "4 § - Kansainväliset sopimukset",
                "id": "chp_1__sec_4__heading",
                "content": []
            },
            {
                "name": "5 § - Euroopan unionin direktiivit",
                "id": "chp_1__sec_5__heading",
                "content": []
            },
            {
                "name": "6 § - Saamelaiskulttuurin suoja",
                "id": "chp_1__sec_6__heading",
                "content": []
            },
            {
                "name": "7 § - Varovaisuusperiaate",
                "id": "chp_1__sec_7__heading",
                "content": []
            },
            {
                "name": "8 § - Ympäristötietoisuuden edistäminen",
                "id": "chp_1__sec_8__heading",
                "content": []
            }
        ]
    },
    {
        "name": "2 luku - Luonnonsuojelun viranomaiset ja muut toimijat",
        "id": "chp_2__heading",
        "content": [
            {
                "name": "9 § - Luonnonsuojelun valtion viranomaiset",
                "id": "chp_2__sec_9__heading",
                "content": []
            },
            {
                "name": "10 § - Luonnonsuojelun asiantuntijaviranomaiset",
                "id": "chp_2__sec_10__heading",
                "content": []
            },
            {
                "name": "11 § - Kunta",
                "id": "chp_2__sec_11__heading",
                "content": []
            },
            {
                "name": "12 § - Suomen luontopaneeli",
                "id": "chp_2__sec_12__heading",
                "content": []
            }
        ]
    }
]
```

## Listaa kaikki oikeuskäytäntöpäätökset tietyltä vuodelta  
- Metodi: GET  
- Polku: /api/judgment/year/:year/:language/:level  
- Parametrit:  
  - year: vuosiluku  
  - language: kieli ('fin' tai 'swe')  
  - level: tuomioistuin ('kho' eli korkein hallinto-oikeus tai 'kko' eli korkein oikeus)  
- Vastaus:  
```json
[
    {
      "docYear": 2005,
      "docNumber": 13,
      "docLevel": "kho"
    }
]
```

## Hae oikeuskäytäntöpäätös vuodella, numerolla ja tasolla  
- Metodi: GET  
- Polku: /api/judgment/id/:year/:number/:language/:level  
- Parametrit:  
  - year: vuosiluku  
  - number: päätöksen numero
  - language: kieli ('fin' tai 'swe')  
  - level: tuomioistuin ('kho' eli korkein hallinto-oikeus tai 'kko' eli korkein oikeus)  
- Vastaus: [HTML-dokumentti](view-source:https://finlex.fi/en/case-law/supreme-administrative-court/precedents/2005/13)

## Hae oikeuskäytäntöpäätösten sisällöstä 
- Metodi: GET  
- Polku: /api/judgment/keyword/:keyword/:language
- Parametrit:  
  - keyword: hakusana
  - language: kieli ('fin' tai 'swe')  
- Vastaus:  
```json
[
    {
      "docYear": 2005,
      "docNumber": 13,
      "docLevel": "kho"
    }
]
```