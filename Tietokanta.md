## Alustaminen
Aja backend-kansiossa `npm run db:reset`

## Taulut
### Laws
| nimi              | tyyppi  | oletusarvo | rajoitteet                                 | viitteet   | kuvaus                              |
|-------------------|---------|------------|--------------------------------------------|------------|-------------------------------------|
| uuid              | UUID    |            | PRIMARY KEY                                |            | unique identifier
| title             | TEXT    |            | NOT NULL                                   |            | dokumentin otsikko
| number            | INTEGER |            | NOT NULL                                   |            | dokumentin numero
| year              | INTEGER |            | NOT NULL                                   |            | dokumentin julkaisuvuosi
| language          | TEXT    |            | NOT NULL CHECK (language IN ('fin', 'swe'))|            | dokumentin kieli
| content           | XML     |            | NOT NULL                                   |            | dokumentin sisältö
#### Rajoitteet
CONSTRAINT unique_document UNIQUE (number, year, language)