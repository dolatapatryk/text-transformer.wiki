# Transformacja tekstu w postaci Jsona
* POST /json/

  * Wymaga w body jsona z tekstem oraz transformacjami
  * Odpowiedź też w postaci jsona
  * Przykładowe zapytanie:

    `localhost:8080/json/`
  * Przykładowy json: 

      `{ "text": "MirEk", "transforms": ["inverse, "upper"] }`
  * Odpowiedź:

      `{ "text": "KERIM" }`

# Transformacja tekstu w normalnej postaci
* GET /{text}

  * Wymaga w path variable naszego tekstu oraz transformacji jako request param "**transforms**"
  * Odpowiedź w formacie json
  * Przykładowe zapytanie:

    `localhost:8080/MirEk?transforms=inverse, upper`
  * Odpowiedź:

      `{ "text": "KERIM" }`
* POST /{text}

  * Wymaga w path variable naszego tekstu oraz w transformacji w body
  * Odpowiedź jako zwykły tekst
  * Przykładowe zapytanie:

    `localhost:8080/MirEk`
  * Przykładowe body: 

      `["inverse", "upper"]`
  * Odpowiedź:

      `KERIM`

# Tworzenie własnego ciągu transformacji
