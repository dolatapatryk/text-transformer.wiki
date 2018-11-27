## GET /options/
  * Zwraca jsona z predefiniowanymi przez nas opcjami transformacji oraz ich opisami
  * Przykładowanie zapytanie:

    `localhost:8080/options/`
  * Przykładowa odpowiedź:

    `[
      {
        "name": "inverse",
        "description": "pozwala odwrócić tekst i zachować wielkość liter na odpowiednich pozycjach"
    },
    {
        "name": "upper",
        "description": "pozwala na zamiane całego tekstu do wielkich liter"
    } ]`