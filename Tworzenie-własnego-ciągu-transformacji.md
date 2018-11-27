##  POST /create_transformation/

  * Wymaga w body jsona z modelem nowego ciągu transformacji
  * Jeśli wszystko się powiedzie otrzymamy stosowną odpowiedź
  * Przykładowe zapytanie:

    `localhost:8080/create_transformation/`
  * Przykładowy json w body: 

      `{ "name": "moja_transformacja", "transforms": ["inverse, "upper"] }`
  * Odpowiedź:

      `{ "status": "OK" }`

##  PUT /create_transformation/{name}

  * Aktualizuje własny ciąg transformacji o nazwie: {name} 
  * Wymaga w body jsona z tablicą nowych transformacji
  * Jeśli wszystko się powiedzie otrzymamy stosowną odpowiedź
  * Przykładowe zapytanie:

    `localhost:8080/create_transformation/moja_transformacja`
  * Przykładowy json w body: 

      `["inverse", "numberToText", "upper"]`
  * Odpowiedź:

      `{ "status": "OK" }`
