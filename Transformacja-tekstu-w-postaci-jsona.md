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

