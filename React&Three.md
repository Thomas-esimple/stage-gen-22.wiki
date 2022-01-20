In questo progetto si utilizzerà anche il TypeScript un !bellissimo linguaggio che corrisponde alla versione tipizzata di JavaScript. In TypeScript per definire i props è necessario definire un'interfaccia a cui riferirsi (un esempio nel r3f-cube-created commit)
## Struttura progetto ThreeJs
* Scena: dove verranno piazzati oggetti, luci e camera. Sostanzialmente ciò che l’utente vede; 
* Luci: di diversi tipi e che devono essere aggiunte alla scena; 

* Camera e renderer; 

* Un ciclo che renderizza frame per frame; 

L’oggetto che a sua volta definisce: 

* Geometria: forma dell’oggetto selezionato (ne esistono diversi tipi);
* Materiali: personalizzazione della geometria (cose come colori ecc.… come le geometrie ne esistono diversi tipi); 
* Mesh: si occupa di unire geometria e materiali in modo da ottenere l’oggetto visualizzato (il mesh creato va aggiunto alla scena per poterla visualizzare); 


## Come unire ThreeJs e React

**Creare il progetto**: npx create-react-app my-app 

**Download risorse necessarie**: npm install three @react-three/fiber 

(altre librerie utili ThreeType e react drei)

L’aver utilizzato il componente canvas (importato da fiber) permette di autodefinire camera e scena necessarie per il rendering. Inoltre renderizza in automatico frame per frame (senza il bisogno di fare un ciclo che renderizzi ogni frame come con il classico ThreeJs) 

* All’interno del Canvas definiamo tutte le informazioni relative alle luci (tramite args[] possiamo passare i parametri, come se si chiamasse un costruttore); 

* All’interno del Canvas definiamo anche il mesh che al suo interno possiede le rispettive geometrie e materiali 

## Spiegazione hooks 

* **UseState**: è un hook che permette di aggiungere lo state react a delle componenti di una funzione, ecco un esempio 
**Import: import {useState} from 'react';** 
Dichiarazione variabile (prima del return): **const [counter,setCounter] = useState(0);** (la variabile counter parte con valore pari a 0 e viene aggiornata tramite la funzione setCounter()); 
 
* **UseEffect**: Viene utilizzato per eseguire una funzione al momento di una modifica, ha 2 parametri: 
La funziona da eseguire; 
L’array che se viene modificato richiama la funzione; 
Nel caso in cui venga dato array vuoto la funzione verrà eseguita nel momento in cui la pagina viene ricaricata (poiché un array vuoto non cambia mai);
Nel caso in cui non venga specificato la funzione verrà eseguita ad ogni render; 

* **UseRef**: useRef è un hook che permette di salvare dei valori indipendentemente dal rendering, per fare un esempio se si volessero contare il numero di rendering di una pagina sarebbe impossibile usando il useEffect (poiché lo useEffect causa un nuovo render, quindi si entrerebbe in un loop). Mentre lo stato viene aggiornato durante il rendering (la modifica dello state causa un rendering), la proprietà .current del useRef rimarrà invariata. Questo può essere utile per conservare i vecchi valori dello state per esempio 

* **UseFrame():** esegue una determinata funzione alla crezione di ogni frame (per esempio 60 frame per secondo), ecco un esempio che alla generazione di ogni frame fa ruotare un cubo di 0.01 nella asse delle x e y. (esempio nel commit rotating mesh) 

## Importare modelli esterni (r3f-import-components commit)
**Trasformare glb file in JSX model**: npx gltfjsx public/file.gltf

Restituirà un file js dove vi è un Model creato con le info del glb.
## Piazzare modelli esterni (r3f-place-components commit)
Per includere quel Model all’interno del canvas sarà sufficiente metterlo all’interno di un Suspense con Fallback={null}.

## Creare modelli (r3f-cube-created commit)
Per creare dei modelli (è convenzione crearli in file esterni all'interno della cartella components) è sufficiente definire una mesh con al suo interno materiale e geometria.

Per inserire i valori (passandoli dalla app) sarà necessario definire una interfaccia che definirà la struttura del modello che stiamo creando.

## Aggiunta ombra (r3f-shadow commit)

* Definire la presenza delle ombre all’interno del Canvas: **Canvas shadows={{ type: BasicShadowMap }}**; 

* Aggiungere la proprietà **castShadow all’interno** del cubo (che farà ombra sul piano) e sulle luci (che permetteranno al cubo di fare ombre); 

* Aggiungere la proprietà **receiveShadow** all’interno del piano che riceverà l’ombra in modo che possa mostrarla; 

* Diminuire l’intensità della luce porta un’ombra più scusa (poiché l’ombra è il punto in cui la luce non arriva); 

* Portare la luce sopra al quadrato creerà una ombra più piccola;
  
## Animazioni: Da definire
# [Documentazione ufficiale](https://docs.pmnd.rs/react-three-fiber/getting-started/your-first-scene)