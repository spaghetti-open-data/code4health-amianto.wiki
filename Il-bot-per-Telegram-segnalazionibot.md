
### Perché un un bot per Telegram?

Perché consente di attivare un meccanismo di raccolta dati dal basso non obbligando gli utenti ad istallare un'ulteriore App. L'idea è di mettere a disposizione di chiunque ne abbia bisogno, siano essi data-journalist o PA impegnate nel rilevamento, un dataset di fotografie georeferenziate.

### Il funzionamento del bot
Ogni utente può inviare un numero illimitato di segnalazioni. Una segnalazione viene registrata quando un utente invia la propria posizione e subito dopo invia una foto.
L'invio della posizione si fa selezionando la graffetta

![](http://108.161.134.31:8800/static/img/clip.jpg)

e poi l'icona "Posizione"

![](http://108.161.134.31:8800/static/img/posizione.jpg)

Il bot registra la posizione e resta in attesa dell'invio di una foto

![](http://108.161.134.31:8800/static/img/posizionericevuta.jpg)

L'utente scatta, salva e invia la foto

![](http://108.161.134.31:8800/static/img/foto.jpg)

e il bot segnala l'avvenuta registrazione della **segnalazione**

![](http://108.161.134.31:8800/static/img/grazie.jpg)

### I comandi

Sono disponibili i seguenti comandi

* /info  - fornisce le informazioni di base per l'uso del bot
* /help  - sinonimo di /info
* /map   - restituisce l'indirizzo al quale si trova la mappa delle segnalazioni
* /stato - restituisce il numero delle segnalazioni registrate dall'utente