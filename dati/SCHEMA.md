# Schema dei dati — Segnale

I dati degli eventi e delle sedi sono gestiti in un foglio Google pubblicato sul web in formato CSV. Il sito legge i dati pubblicati: per aggiornare eventi o sedi si modifica il foglio, senza cambiare i file del sito e senza fare un commit.

Il foglio contiene le schede `eventi` e `sedi`. La prima riga di ciascuna scheda contiene i nomi dei campi, che devono corrispondere a quelli usati dal sito. I valori del CSV vengono letti come testo.

## Eventi

La scheda `eventi` contiene un evento per riga. I campi sono quelli presenti nell’intestazione e nei dati di `eventi.csv`.

Il campo `sede_id` collega un evento alla sede corrispondente nella scheda `sedi`. Il valore deve corrispondere all’ID della sede. Se non esiste una sede corrispondente, il sito mostra **«Sede da definire»**.

## Sedi

La scheda `sedi` contiene una sede per riga. I campi sono quelli presenti nell’intestazione e nei dati di `sedi.csv`.

L’ID di ogni sede deve corrispondere al valore di `sede_id` degli eventi che si svolgono in quella sede.

## Relazione tra eventi e sedi

```mermaid
erDiagram
    SEDI ||--o{ EVENTI : ospita
    SEDI {
        string id
    }
    EVENTI {
        string sede\_id
        string immagine\_alt
    }