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