# Parsowanie-html

Projekt ćwiczeniowy (2019–2021): pobieranie stron HTML i wyciąganie linków (jsoup), z próbą tłumaczenia tekstu przez Google Cloud Translate (`ReaderTranslator`) i zapisu do plików.

## Uruchomienie

```bash
mvn -DskipTests package
java -jar target/downloaderHtml-1.0-SNAPSHOT.jar
```

Tłumaczenie wymaga konta Google Cloud – poświadczenia przez standardową zmienną `GOOGLE_APPLICATION_CREDENTIALS` (nigdy nie commituj pliku klucza).
