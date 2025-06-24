## Taulut
### Laws
| nimi              | tyyppi  | oletusarvo | rajoitteet                                 | viitteet   | kuvaus                              |
|-------------------|---------|------------|--------------------------------------------|------------|-------------------------------------|
| uuid              | UUID    |            | PRIMARY KEY                                |            | unique identifier
| title             | TEXT    |            | NOT NULL                                   |            | dokumentin otsikko
| number            | TEXT    |            | NOT NULL                                   |            | dokumentin numero
| year              | INTEGER |            | NOT NULL                                   |            | dokumentin julkaisuvuosi
| language          | TEXT    |            | NOT NULL CHECK (language IN ('fin', 'swe'))|            | dokumentin kieli
| is_empty          | BOOLEAN |            | NOT NULL                                   |            | onko dokumentti tyhjä
| content           | XML     |            | NOT NULL                                   |            | dokumentin sisältö
#### Rajoitteet
CONSTRAINT unique_act UNIQUE (number, year, language)

### Images
| nimi              | tyyppi  | oletusarvo | rajoitteet                                 | viitteet   | kuvaus                              |
|-------------------|---------|------------|--------------------------------------------|------------|-------------------------------------|
| uuid              | UUID    |            | PRIMARY KEY                                |            | unique identifier
| name              | TEXT    |            | NOT NULL UNIQUE                            |            | kuvan nimi
| mime_type         | TEXT    |            | NOT NULL                                   |            | mediatyyppi
| content           | BYTEA   |            | NOT NULL                                   |            | kuvan sisältö

### Judgments
| nimi              | tyyppi  | oletusarvo | rajoitteet                                 | viitteet   | kuvaus                              |
|-------------------|---------|------------|--------------------------------------------|------------|-------------------------------------|
| uuid              | UUID    |            | PRIMARY KEY                                |            | unique identifier
| level             | TEXT    |            | NOT NULL                                   |            | dokumentin otsikko
| number            | TEXT    |            | NOT NULL                                   |            | dokumentin numero
| year              | INTEGER |            | NOT NULL                                   |            | dokumentin julkaisuvuosi
| language          | TEXT    |            | NOT NULL CHECK (language IN ('fin', 'swe'))|            | dokumentin kieli
| is_empty          | BOOLEAN |            | NOT NULL                                   |            | onko dokumentti tyhjä
| content           | XML     |            | NOT NULL                                   |            | dokumentin sisältö
#### Rajoitteet
CONSTRAINT unique_judgment UNIQUE (number, year, language)

### Common_names
| nimi              | tyyppi  | oletusarvo | rajoitteet                                 | viitteet   | kuvaus                              |
|-------------------|---------|------------|--------------------------------------------|------------|-------------------------------------|
| uuid              | UUID    |            | PRIMARY KEY                                |            | unique identifier
| common_name       | TEXT    |            | NOT NULL                                   |            | dokumentin arkinimi
| number            | TEXT    |            | NOT NULL                                   |            | dokumentin numero
| year              | INTEGER |            | NOT NULL                                   |            | dokumentin julkaisuvuosi
| language          | TEXT    |            | NOT NULL CHECK (language IN ('fin', 'swe'))|            | dokumentin kieli
#### Rajoitteet
CONSTRAINT unique_name UNIQUE (number, year, language, common_name)

### Keywords
| nimi              | tyyppi  | oletusarvo | rajoitteet                                 | viitteet   | kuvaus                              |
|-------------------|---------|------------|--------------------------------------------|------------|-------------------------------------|
| id                | TEXT    |            | NOT NULL                                   |            | sanan id finlexistä
| keyword           | TEXT    |            | NOT NULL                                   |            | asiasana
| law_uuid          | UUID    |            |                                            |            | sanaan liittyvän lain uuid
| language          | TEXT    |            | NOT NULL CHECK (language IN ('fin', 'swe'))|            | asiasanan kieli