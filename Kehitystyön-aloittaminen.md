# Riippuvuudet
1. Asenna [node version manager (nvm)](https://github.com/nvm-sh/nvm)
  - ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
    ```
2. Asenne node
  - ```bash
    nvm install 24
    ```
3. Kloonaa tämä repo koneellesi
4. Avaa terminaali repon juureen
5. Asenna noden moduulit
  - ```bash
    npm --prefix ./backend install
    npm --prefix ./frontend install
    ```

# Ympäristömuuttujat
Ympäristömuuttujat luetaan kehitystilassa `backend/.env` tiedostosta.
| Nimi       | Selitys  | Esimerkki | Oletusarvo |
|:-----------|:---:|:-----:|:-----:|
| PG_URI | Postgres-tietokannan osoite | postgres://postgres:postgres@localhost:5555/devdb | |
| TYPESENSE_HOST | Typesense-palvelun DNS-nimi | typesense.localdomain.invalid | localhost |
| TYPESENSE_PORT  |  Typesense-palvelun portti |  8108 | 8108 |
| TYPESENSE_API_KEY | Typesense-palvelun API-avain | ksjfbckeirbfinreling | |
| START_YEAR | Vuosi, josta eteenpäin haetaan tietoa Finlexistä | 2020 | 1700 |
| NODE_ENV | Suoritustilan määrittävä arvo (test, development, production) | production | |
| BASE URL | E2E testien pohjana käytettävä osoite | http://app.localdomain.invalid | http://localhost:3001 |

# Käynnistäminen
## Kehitystilassa
```bash
npm --prefix ./backend run dev > backend_dev.log 2>&1 &
npm --prefix ./frontend run dev > frontend_dev.log 2>&1 &

# Frontend: http://localhost:5173
# Backend: http://localhost:3001
```
## Tuotantotilassa
```bash
npm --prefix ./frontend run build
npm --prefix ./backend start > backend_prod.log 2>&1 &

# Frontend ja backend: http://localhost:3001
```
# Yksikkötestit
```bash
npm --prefix ./backend test
npm --prefix ./frontend test
```

# Linttaus
## Näytä virheet
```bash
npm --prefix ./backend run lint
npm --prefix ./frontend run lint
```
## Korjaa virheet
```bash
npm --prefix ./backend run lint:fix
npm --prefix ./frontend run lint:fix
```


