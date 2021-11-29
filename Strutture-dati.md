# Strutture dati

## Tipi di Persone
Ogni persona è registrata nel sistema con i suoi dati anagrafici (uguali per tutti) e con il dettaglio del suo ruolo nel sistema:
1. `Utente`: è l'utente registrato nel sistema che può inserire dati
2. `Allenatore`: è uno degli allenatori di una Squadra (specifica di squadra)
3. `Giocatore`: è uno dei giocatori di una Squadra (specifica di squadra)
4. `Referente`: è uno dei referenti di una Squadra (specifica di squadra)

## Problemi da risolvere
- Negli indirizzi c'è bisogno di separare l'indirizzo, la località, il cap ecc..


## Defaults
- Tutti gli ID chiave primaria sono registrati col nome *id*
- Tutti gli URL DEVONO ESSERE ASSOLUTI


### `PersonaJSON`
L'anagrafica di una persona registrata nel sistema.
Contiene:
- `integer` *id*: il codice della persona nel db
- `string` *nome*: il nome della persona
- `string` *cognome*: il cognome della persona
- `string` *sesso*: il sesso della persona ('M' o 'F)
- `string` *luogonascita*: il luogo di nascita
- `datetime` *datanascita*: la data di nascita
- `string` *indirizzo*: l'indirizzo della persona
- `string` *email*: l'email della persona
- `URL` *foto*: l'url della foto tessera della persona
- `URL` *documento*: l'url della foto del documento della persona
- `string` *telefono*: il numero di telefono della persona


Esempio
```json
{
  "id":1,
  "nome":"Simone",
  "cognome":"Pascarosa",
  "sesso": "M",
  "luogonascita":"Perugia",
  "datanascita":"1984-11-24",
  "indirizzo":"Via della Concordia, 42",
  "email":"simone.pascarosa@gmail.com",
  "foto":"http://sportlab.cloud/starcup22/imgdb/simone.pascarosa_foto.jpg",
  "documento":"http://sportlab.cloud/starcup22/imgdb/simone.pascarosa_documento.jpg",
  "telefono":"3493731005"
}
```

### `UtenteJSON` -> estende `PersonaJSON`
Un utente registrato nel sistema.

Oltre ai dati di `PersonaJSON` contiene:
- `integer` *id*: attenzione, l'*id* è dell'utente, non di persona
- `integer` *persona_id*: il codice della persona nella entità persona
- `string` *ruolo*: specifica di un ruolo particolare nel sistema (serve?!?!?)
- `string` *nomeutente*: il nome utente
- `string` *password*: la password (in chiaro???)
- `GruppoJSON` *gruppo*: gruppo di appartenenza
- `boolean` *amministratore*: gruppo di appartenenza

Esempio:
```json
{
  "id":1,
  "nome":"Simone",
  "cognome":"Pascarosa",
  "sesso": "M",
  "luogonascita":"Perugia",
  "datanascita":"1984-11-24",
  "indirizzo":"Via della Concordia, 42",
  "email":"simone.pascarosa@gmail.com",
  "foto":"http://sportlab.cloud/starcup22/imgdb/simone.pascarosa_foto.jpg",
  "documento":"http://sportlab.cloud/starcup22/imgdb/simone.pascarosa_documento.jpg",
  "telefono":"3493731005",
  "persona_id":"1",
  "ruolo":"root",
  "nomeutente":"spasca",
  "password":"mamicaPens1ket3LOdica",
  "gruppo": {
    "id":1,
    "denominazione":"Oratorio Piergiorgio Frassati State Buoni se Potete",
    "UP":9,
    "ZP":2
  },
  "amministratore":true
}
```