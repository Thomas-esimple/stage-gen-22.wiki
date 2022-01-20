# [Tutorial](https://www.youtube.com/watch?v=MNE7hsP3JtY)
## Linguaggi utilizzati:
* Javascript (in futuro TypeScript);
* Porzioni di JSX (estensione JS simile a HTML che serve per descrivere i componenti;  
## **Initial commit** (nozioni di base)

Modificare App.js apporta modifiche all'applicazione React, ciò che è contenuto nel return verrà renderizzato e successivamente mostrato all'interno della pagina. La renderizzazione viene effettuata all'interno dell'index.js che si occupa di controllare se ciò che renderizza non crea problemi e di mostrare tutto all'interno dell'elemento con id 'root'.
Struttura App,js:
* Area import (in futuro anche di altri **componenti**);
* Funzione App cioè un **componente** react, cioè porzioni di codice che possono eseguire determinate operazioni (in questo caso visualizzare il contenuto della pagina);
* L'App viene **esportata** cosicchè possa venir renderizzata;
Ecco alcune differenze che si possono notare tra l'HTML e il JSX:
* Si utilizza className al posto di class;
* Style non prevede una stringa bensì un oggetto Javascript che si differenzia anche esso dal classico css (textAlign anzichè text-align per esempio);
* La possibilità di poter utilizzare del codice js semplicemente aprendo delle {}
* Il tag <img> necessita di una chiusura / <img />
## **Dynamic commit**

Innanzitutto tutte le funzioni sono state convertite in classi (questo per dare dinamicità alla pagina, le Card per esempio sono tutte differenti tra loro quindi non possono essere statiche. Anche se in futuro con React Three Fiber grazie agli hook sarà consigliato usare i componenti funzione anzichè componenti classe). 

Da ora in poi tutte le parti statiche della classe card saranno sostituite da delle variabili js, **possiamo vedere la classe App come la classe PADRE che passa i valori necessari alle classi FIGLIE** (Card per esempio). Per rendere le variabili inizializzabili dal padre è necessario scrivere **this.props.variabile** (in react i props sono i dati passati dal componente padre e ricevuti dal componente figlio). 
## **Refactor commit**

I class component possono avere un loro stato (cioè poter conservare variabili sotto forma di stringhe, numeri ecc.…).  

In questo caso abbiamo utilizzato la funzione map per creare un componente Card per ogni elemento contenuto all’interno della lista cards. 

**Inoltre viene creato un oggetto card (a cui passiamo la card corrente) i cui attributi verranno inizializzati direttamente all’interno di Card.js tramite this.props.card.attributo**. 
## **Delete commit**

La funzione creata (**handleDelete**) si occupa di aggiornare la lista dei componenti contenuti nello stato (cards) in modo tale da modificare lo stato corrente (aggiungendo la nuova lista cards senza l’elemento richiesto). 

**È importantissimo utilizzare la funzione setState** poiché avvisa react che deve aggiornare tutti i componenti della pagina web (sostanzialmente esegue nuovamente tutti i render() di tutti i componenti) oltre che prevenire problemi dovuti all’aggiornamento diretto dello state. 

Per rendere possibile il passaggio di una funzione da padre a figlio è sufficiente passarla come parametro al componente in questo modo: 

**<Card key={card.id} onDelete={this.handleDelete} card={card} /**

Successivamente all’interno della componente card è sufficiente aggiungere la funzione al momento dell’onClick. 
## **Final commit** (aggiunta contatore)
Analogamente alla funzione handeDelete ne è stata aggiunta un'altra collegata ad un bottone che incrementi le quantità
## Comandi utili
* npx create-react-app nomeApp : Creazione applicazione react
* npm install bootstrap : Istallazione librerie di Bootstrap
* npm start: Lanciare il progetto (porta locale 3000)
# [Documentazione ufficiale](https://reactjs.org/)