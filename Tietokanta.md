## Alustaminen
Aja backend-kansiossa `npm run db:reset`

## Taulut
### Laws
| nimi              | tyyppi  | oletusarvo                              | rajoitteet      | viitteet   | kuvaus                              |
|-------------------|---------|-----------------------------------------|-----------------|------------|-------------------------------------|
| uuid              | UUID    |                                         | PRIMARY KEY     |            | unique identifier
| title             | TEXT    |                                         |                 |            | dokumentin otsikko
| number            | INTEGER |                                         |                 |            | dokumentin numero
| year              | INTEGER |                                         |                 |            | dokumentin julkaisuvuosi
| language          | TEXT    |                                         |                 |            | dokumentin kieli
| content           | XML     |                                         |                 |            | dokumentin sisältö