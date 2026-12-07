---
title: "Aritmetica"
description: "Combinare le variabili con la matematica, facendo sì che i valori si relazionino e dipendano tra loro tramite addizione, sottrazione, moltiplicazione e divisione."
en_md5: 7ce54754a3ca29896609a01a51b12377
---

Finora, quando abbiamo creato variabili, abbiamo usato solo valori semplici: un numero come `50` o una stringa come `"yellow"`. Le variabili diventano molto più potenti quando possiamo usarle in combinazione tra loro. In questo modo possiamo stabilire quanto il rettangolo deve essere distante dal bordo sinistro dell'area di disegno.

Nella programmazione possiamo usare la matematica di base, addizione, sottrazione, moltiplicazione e divisione, e possiamo usare nei calcoli le variabili che abbiamo definito in precedenza.

Disegniamo un rettangolo centrato nell'area di disegno, con 10 di margine a sinistra ed a destra, e 20 di margine in alto ed in basso. Il risultato sarà un rettangolo più largo che alto.

<img
  class="concept-image"
  src="/static/images/concept-assets/arithmetic/rectangle-on-canvas.webp"
  alt="Un rettangolo blu centrato sull'area di disegno, a 10 di distanza da sinistra e da destra ed a 20 dall'alto e dal basso"
  width="399"
  height="400"
/>

Quando disegniamo un rettangolo, abbiamo bisogno di conoscerne il `left` (sinistra), il `top` (alto), la `width` (larghezza) e la `height` (altezza), oltre al suo colore. Quindi possiamo iniziare scrivendo tutto questo.

Ora dobbiamo calcolare i valori del rettangolo: posizione e dimensioni. Impostiamo quindi i parametri.
Il valore di `left` è 10, mentre `top` è 20.
La `width` corrisponde alla larghezza dell'area di disegno (100), meno i 10 di margine a sinistra ed i 10 a destra: in totale 80.
La `height` è l'altezza dell'area (sempre 100), meno i 20 di margine superiore ed i 20 inferiori: quindi 60.

```javascript
let left = 10
let top = 20
let width = 80
let height = 60

rectangle(left, top, width, height, "blue")
```

Ora possiamo impostare i valori del rettangolo: `left` = 10, `top` = 20, `width` = 80 e `height` = 60. Se però decidiamo di spostarlo più verso l'interno, ad esempio 20 dai lati sinistro e destro e 30 dai lati superiore ed inferiore, dobbiamo ricalcolare tutto da capo. La larghezza diventa 100 − 20 − 20, mentre l'altezza diventa 100 − 30 − 30. È un processo ripetitivo e richiede più calcoli del necessario. Per evitare di farli ogni volta, possiamo lasciare che sia il computer ad occuparsene automaticamente.

Possiamo impostare la `width` come 100 meno il `left` meno il `left`, e la `height` come 100 meno il `top` meno il `top`, perché il margine superiore ed inferiore sono uguali. Oppure possiamo scriverlo come 100 meno `left` per due, o 100 meno `top` per due.

```javascript
let width = 100 - left * 2
let height = 100 - top * 2
```

Ora, se cambiamo il valore di `left` o `top`, anche `width` e `height` cambieranno di conseguenza. Le variabili iniziano quindi a dipendere l'una dall'altra. E lo stesso vale per l'area di disegno: finora è 100, ma cosa succede se il nostro canvas diventa 200×200? A questo punto conviene creare una variabile chiamata `canvasSize` ed impostarla a 100. In questo modo `width` diventa `canvasSize` − `left` × 2, e `height` diventa `canvasSize` − `top` × 2. Così tutto si aggiorna automaticamente quando cambiamo i margini.

```javascript
let canvasSize = 100
let left = 20
let top = 30
let width = canvasSize - left * 2 // 60
let height = canvasSize - top * 2 // 40

rectangle(left, top, width, height, "blue")
```

Pensiamo a quello che fa Jiki quando scriviamo let `height` uguale `canvasSize` meno `top` per due. Beh, inizia prendendo la scatola `top` dallo scaffale, ci trova dentro 30, tira fuori la sua calcolatrice tascabile e fa 30 per due, e si fa un appunto mentale di 60.

<img
  class="concept-image"
  src="/static/images/concept-assets/arithmetic/flow-of-images-1.webp"
  alt="Jiki prende la scatola top dallo scaffale e calcola 30 per due fa 60"
  width="377"
  height="400"
/>

E poi prende la scatola `canvasSize` dallo scaffale, ci trova dentro 100, e calcola che 100 meno 60 fa 40. Ed ora sa che in realtà quello che stiamo dicendo è let `height` uguale 40. Quindi obbedisce al let, prende una nuova scatola, ci scrive sopra `height`, e poi ci mette dentro 40. E più tardi, quando usa `height`, tira fuori di nuovo il 40.

<img
  class="concept-image"
  src="/static/images/concept-assets/arithmetic/flow-of-images-3.webp"
  alt="Jiki prende una nuova scatola, scrive height sopra e ci mette dentro 40"
  width="462"
  height="400"
/>

Una volta che hai tutto funzionante in un esercizio, divertiti a cambiare i valori delle variabili e vedi cosa succede. Osserva come crescono e come si riducono. Prenditi il tuo tempo, rifletti sulle relazioni tra le cose.
