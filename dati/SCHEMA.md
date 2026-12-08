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



    # Schema del database Segnale

Il database del sito è ospitato su Supabase, nello schema `public`.
Le tabelle `sedi` ed `eventi` contengono i dati delle sedi e degli eventi
del festival.

## Tabella `sedi`

| Campo | Tipo PostgreSQL | Null | Vincoli / descrizione |
|---|---|---:|---|
| `id` | `bigint` (`int8`) | No | Chiave primaria |
| `nome` | `text` | Sì | Nome della sede |
| `indirizzo` | `text` | Sì | Indirizzo della sede |
| `luogo` | `text` | Sì | Informazioni aggiuntive sul luogo |
| `immagine` | `text` | Sì | Percorso o URL dell’immagine |
| `immagine_alt` | `text` | Sì | Testo alternativo dell’immagine |
| `latitudine` | `double precision` (`float8`) | Sì | Latitudine della sede |
| `longitudine` | `double precision` (`float8`) | Sì | Longitudine della sede |

## Tabella `eventi`

| Campo | Tipo PostgreSQL | Null | Vincoli / descrizione |
|---|---|---:|---|
| `id` | `bigint` (`int8`) | No | Chiave primaria |
| `titolo` | `text` | Sì | Titolo dell’evento |
| `data` | `text` | Sì | Data dell’evento |
| `orario` | `text` | Sì | Orario dell’evento |
| `categoria` | `text` | Sì | Categoria dell’evento |
| `descrizione` | `text` | Sì | Descrizione dell’evento |
| `immagine` | `text` | Sì | Percorso o URL dell’immagine |
| `immagine_alt` | `text` | Sì | Testo alternativo dell’immagine |
| `sede_id` | `bigint` (`int8`) | Sì | Chiave esterna verso `sedi.id` |

## Relazioni

La chiave esterna `eventi_sede_id_fkey` collega `eventi.sede_id` a
`sedi.id`.

Ogni evento può essere associato a una sede. Poiché `sede_id` ammette valori
nulli, un evento può non avere una sede assegnata; il sito mostra in quel
caso il fallback “Sede da definire”.

## Accesso e sicurezza

Row Level Security (RLS) è attiva sulle tabelle `sedi` ed `eventi`.
Le policy consentono la lettura dei dati, senza autorizzare operazioni di
scrittura pubbliche. Il ruolo `anon` dispone dei permessi `SELECT` sulle due
tabelle:

```sql
grant select on sedi to anon;
grant select on eventi to anon;