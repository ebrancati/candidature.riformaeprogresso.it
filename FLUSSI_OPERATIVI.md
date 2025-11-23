# Flussi Operativi

Si riportano di seguito i diagrammi relativi al funzionamento del sistema dal punto di vista degli utenti e amministratori.

---

## 1. Flusso Utente

```mermaid
flowchart TD
    %% Inizio processo
    Start([Utente accede al sito])
    Start --> Step1[Utente visita il link di prenotazione</br>es. /book/giornalista]

    %% Caricamento disponibilità
    Step1 --> Sys1[Sistema carica slot orari disponibili da DynamoDB]
    Sys1 --> Step3[Utente visualizza il calendario con date e orari disponibili]

    %% Selezione slot
    Step3 --> Step4[Utente seleziona data e orario in cui prenotarsi]
    Step4 --> Step5[Utente compila il form: nome, cognome, email, telefono, note]
    Step5 --> Step6[Utente carica CV in formato PDF o Word]

    %% Salvataggio CV
    Step6 --> Sys3[Sistema salva CV in S3 e genera un codice identificativo]
    Sys3 --> Step7[Utente conferma la prenotazione]

    %% Verifica e workflow automatico post-conferma
    Step7 --> Sys2[Sistema verifica in DynamoDB se data e orario selezionati sono ancora liberi]
    Sys2 --> Sys4[Sistema crea evento in Google Calendar e genera automaticamente link Google Meet]
    Sys4 --> Sys5[Sistema salva in DynamoDB tutti i dati della prenotazione: nome, cognome, email, telefono, data, orario, riferimento CV, note, link videocall]
    Sys5 --> Sys6[Sistema invia email all'admin con tutti i dati della prenotazione e link per scaricare il CV]
    Sys6 --> Sys7[Sistema invia email all'utente con: conferma, link videocall, link per cancellare, link per riprogrammare]

    %% Ricezione email
    Sys7 --> Step8[Utente riceve l'email con: conferma appuntamento, link videocall Google Meet, link per cancellare, link per riprogrammare]

    %% Decisione dell'utente
    Step8 --> Decision{Utente vuole modificare qualcosa?}
    Decision -->|No, va bene così| End([Il giorno dell'appuntamento utente usa il link Google Meet per entrare in videocall])

    %% Flusso cancellazione
    Decision -->|Vuole cancellare| C1[Utente clicca sul link cancellazione ricevuto via email]
    C1 --> C2[Utente conferma la cancellazione]
    C2 --> SysC1[Sistema elimina l'evento da Google Calendar]
    SysC1 --> SysC2[Sistema elimina il CV da S3]
    SysC2 --> SysC3[Sistema segna la prenotazione come cancellata in DynamoDB]
    SysC3 --> SysC4[Sistema libera lo slot orario rendendolo nuovamente disponibile]
    SysC4 --> SysC5[Sistema notifica gli amministratori e invia email di conferma cancellazione all'utente]
    SysC5 --> EndC([Fine])

    %% Flusso riprogrammazione
    Decision -->|Vuole riprogrammare| R1[Utente clicca sul link riprogrammazione ricevuto via email]
    R1 --> R2[Utente visualizza calendario aggiornato con disponibilità in tempo reale]
    R2 --> R3[Utente sceglie nuova data e orario]
    R3 --> SysR1[Sistema libera il vecchio slot orario in DynamoDB]
    SysR1 --> SysR2[Sistema prenota il nuovo slot con la nuova data e orario]
    SysR2 --> SysR3[Sistema aggiorna l'evento in Google Calendar con il nuovo orario]
    SysR3 --> SysR4[Sistema salva la prenotazione aggiornata con la nuova data e orario]
    SysR4 --> SysR5[Sistema notifica gli amministratori e invia email all'utente con nuova conferma e link videocall]
    SysR5 --> End

    style Step8 fill:#e8f4ea,stroke:#5a8f6a,stroke-width:2px
    style End fill:#e8f4ea,stroke:#5a8f6a,stroke-width:2px
    style Sys1 fill:#f5f5f5,stroke:#666
    style Sys2 fill:#f5f5f5,stroke:#666
    style Sys3 fill:#f5f5f5,stroke:#666
    style Sys4 fill:#f5f5f5,stroke:#666
    style Sys5 fill:#f5f5f5,stroke:#666
    style Sys6 fill:#f5f5f5,stroke:#666
    style Sys7 fill:#f5f5f5,stroke:#666
    style SysC1 fill:#f5f5f5,stroke:#666
    style SysC2 fill:#f5f5f5,stroke:#666
    style SysC3 fill:#f5f5f5,stroke:#666
    style SysC4 fill:#f5f5f5,stroke:#666
    style SysC5 fill:#f5f5f5,stroke:#666
    style SysR1 fill:#f5f5f5,stroke:#666
    style SysR2 fill:#f5f5f5,stroke:#666
    style SysR3 fill:#f5f5f5,stroke:#666
    style SysR4 fill:#f5f5f5,stroke:#666
    style SysR5 fill:#f5f5f5,stroke:#666
    style EndC fill:#f5e6e6,stroke:#8b4545
```

---

## 2. Flusso Amministratore

```mermaid
flowchart TB
    %% Inizio
    Start([Amministratore])
    Start --> Login[Admin accede al pannello admin con username e password]

    %% Creazione template
    Login --> S1[Admin crea template di disponibilità specificando giorni settimanali e orari disponibili e se necessario imposta specifici giorni come non disponibili]
    S1 --> Sys1[Sistema salva in DynamoDB il template orario]

    %% Creazione link
    Sys1 --> S2[Admin crea link di prenotazione: URL, nome, durata colloquio]
    S2 --> S2B[Admin associa il link ad un template di disponibilità]
    S2B --> Sys3[Sistema si assicura che l'URL non sia già presente in DynamoDB]
    Sys3 --> Sys4[Sistema salva in DynamoDB il link di prenotazione]

    %% Sistema pronto
    Sys4 --> Ready[Setup completato]
    Ready --> Manage{Gestione Quotidiana}

    %% Gestione quotidiana
    Manage --> M1[Admin riceve email di notifica per ogni nuova prenotazione]
    Manage --> M2[Admin visualizza il CV caricato da un candidato utilizzando l'apposito link presente nell'email notifica ricevuta o apposito link su evento Google Calendar]
    Manage --> M3[Admin consulta Google Calendar per visualizzare tutti gli appuntamenti]

    M2 --> ViewCV[Sistema serve il CV da S3]
    ViewCV --> M2A[Admin visualizza o scarica il CV]

    %% Riepilogo automazioni
    M1 --> Auto[Quando un candidato interagisce con la piattaforma prenotando/rischedulando/cancellando una prenotazione, le seguenti operazioni sono completamente automatiche]
    M2A --> Auto
    M3 --> Auto

    Auto --> A1[Sistema salva le prenotazioni effettuate dai candidati e salva tutti i dati inseriti, gestisce anche cancellazioni e riprogrammazioni]
    Auto --> A2[Sistema crea o aggiorna eventi in Google Calendar]
    Auto --> A3[Sistema genera i link Google Meet automaticamente]
    Auto --> A4[Sistema invia email di notifica a utenti e admin]

    %% Fine
    A1 --> End
    A2 --> End
    A3 --> End
    A4 --> End

    style Ready fill:#e8f4ea,stroke:#5a8f6a,stroke-width:2px
    style End fill:#e8f4ea,stroke:#5a8f6a,stroke-width:2px
    style Sys1 fill:#f5f5f5,stroke:#666
    style Sys3 fill:#f5f5f5,stroke:#666
    style Sys4 fill:#f5f5f5,stroke:#666
    style ViewCV fill:#f5f5f5,stroke:#666
```
