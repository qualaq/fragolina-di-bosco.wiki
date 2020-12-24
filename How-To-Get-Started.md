# Iniziare a contribuire

## Setup della repo

### Collaboratori
Se sei un collaboratore, puoi fare push e creare nuovi branch direttamente in questa repository principale.

 1. Clona la repository in locale `git clone git@github.com:qualaq/fragolina-di-bosco.git` _se vuoi usare SSH_.
 2. Ricordati di impostare `git config --local user.name "<tuo username>"` e `git config --local user.email "<username>@users.noreply.github.com"` se non vuoi che il tuo vero indirizzo email compaia nei commit.

## Contribuire

Per contribuire segui i seguenti passi:

### 1. Issue
Prima di iniziare a lavorare, apri una **Issue** specificando a cosa lavorerai, qual è il problema che intendi risolvere
o la funzionalità che implementerai.

La pagina della issue è il posto in cui si discuterà eventualmente di come implementare una modifica.

### 2. Commit
Lavora al progetto in un branch che descriva le modifiche che stai realizzando.

Apri tutti i branch da `main` e ricordati di sincronizzarli regolarmente con le modifiche che `main` avrà nel frattempo.

Nei messaggi di commit fai riferimento alla issue con le parole _close, closes, fix_ o _fixes_ e il numero della issue (con il `#` come prefisso).

### 3. Pull Request
Quando hai terminato di lavorare apri una PR dal branch che hai creato referenziando la issue che intendi risolvere.

### 4. Review
Un collaboratore diverso da chi ha aperto la PR farà una review del codice indicando eventuali punti da correggere.

### 5. Merge
Nella fase di merge è preferibile utilizzare come strategia **squash** ed eliminare il branch originale.