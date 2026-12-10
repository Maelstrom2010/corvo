# Corvo

Applicazione di messaggistica client-server in Java: chat private, gruppi, messaggi offline.
Progetto di apprendimento.

## Requisiti
- JDK 21
- Maven

## Compilazione ed esecuzione
    mvn package
    java -cp target/classes it.herrero.corvo.Main

## User story

### Utente
- Come utente voglio registrarmi con un nome utente così da essere riconoscibile
- Come utente voglio cercare un altro utente per nome così da iniziare una chat con lui
- Come utente voglio inviare messaggi di testo così da comunicare con i miei contatti
- Come utente voglio inviare immagini così da condividere foto
- Come utente voglio sapere se il destinatario ha letto il mio messaggio così da capire se aspettare una risposta
- Come utente voglio ricevere i messaggi arrivati mentre ero offline così da non perdere niente
- Come utente voglio modificare un messaggio appena inviato così da correggere un errore
- Come utente voglio cercare nella cronologia così da ritrovare un messaggio vecchio

### Amministratore di gruppo
- Come amministratore voglio creare un gruppo così da parlare con più persone insieme
- Come amministratore voglio aggiungere e rimuovere membri così da decidere chi partecipa

### Gestore del server
- Come gestore voglio vedere quali utenti sono connessi così da controllare lo stato del server

### Idee per il futuro
- Audio, GIF e sticker