
# ClassName convention (e non solo)

1. Bem
2. Nested class con figli diretti >
3. Css module
4. Scss reset o scope mixin
5. Riflessioni varie

# Scopo

Lo scopo di questo studio è quello di trovare una convenzione per il naming delle classi css che ha i seguenti vantaggi:

- separazione fra js-class e css-class (ovvero fra l'accesso dell'elemento dom, e la sua stilizzazione)
- evitare eccessiva verbosità
- evitare l'ereditarietà non voluta fra elementi (classname overlap), in poche parole incapsulamento

# Soluzioni

## Bem
- risolve il problema dell'incapsulamento degli stili, ma crea eccessiva verbosità già di per se, e inoltre se si pensa di associare ad ogni element dom una classe di accesso da JS si può immaginare l'esplosione

## Nested Class con figli diretti ( > )

- si risolve il problema della verbosità, e si mantiene l'incapsulamento dello stile
- il contro è una struttura rigida del template html
- non si risolve totalemnte il problema dell'incapsulamento, quando si usa un name comune e qualcun altro definisce una property css mai ridefinita con un global name uguale questa viene ereditata

## Css module

Il css module è la soluzione ideale, soprattutto se la scelta del framework/libreria js lo include nativamente (vue.js, react.js)
Si perde la compatibilità della code base rispetto allo standard CSS3 (utilizzo dell'attribute compose per incapsulare le classi non è uno standard)

## Scss reset o scope mixin

Il problema dell'incapsulamento potrebbe essere risolto con la creazione di un mixin scss che scopizza il blocco css facendo un reset di tutte le proprietà di quel selettore.
Le difficoltà non sono poche... e la dimensione del file CSS finale ne risentirebbe abbastanza

## Riflessioni varie

### ...sulla separazione stile/selettore js

Utilizzando un framework come vue, che permette il 2 way binding, si limita di parecchio la necessità di accedere all'elemento DOM, per la logica di applicazione;
Viceversa il motore di rendering di un framework limita ancora di più la necessità di avere un accesso diretto al DOM, limitando quindi la necessità di assegnare ad elementi html selettori, come invece si dovrebbe fare con jQuery o Vanilla JS

### ...sugli attributi dell'elemento del DOM

- Si esclude l'utilizzo di attributo per selettore JS, le prestazioni sono drasticamente inferiori

- l'utilizzo di attributi custom come modificatore di stile invece è da prendere in considerazione, dando semantica allo stile (corrispondenza stato -> visualizzazione), la sceltà è compatibile con tutte le precedenti.

### ...esiste una property per resettare tutte (quasi) le properties del selettore
```
.selettore {
    all: unset;
}
```

ovviamente IE ed EDGE non la supportano

### ...sull'utilizzo di vue.js

- Si candida come scelta ideale, è leggero, potente, espressivo e non intacca la separazione di compiti fra html/css/js
- Risolve quasi del tutto il problema della separazione di classe stile/selettore
- Permette di usare i css module
- Permette la creazione di webcomponent (il modo definitivo per incapsulare gli stili)

### ...se la scelta dovesse ricadere nel non usare css module o web components (o bemmificatore) si potrebbe optare per un regolamento di associazione properties in modo tale da escludere class overlapping. Per esempio
- definire delle properties che nelle classi base devono sempre ridefinite (anche con unset) per tipologia di elemento stilato
- definire le properties di transition o transform in classi di stato/action da affiancare all'elemento piuttosto che nelle classi specifiche dello stesso

Ovviamente non essendo un CSSista puro potrei aver scritto delle fesserie (siate magnanimi)

## Conclusioni

Con la scelta di Vue si confina il problema del classNaming esclusivamente allo stile

Per superare BEM la scelta più semplice è quella dei css module, e uscire dalla convenzione BEM, per usare un naming atomico, più semplice e pulito, ma cmq sicuro e incapsulato.

...e/o usare i Web Component

Alternativa, usare ereditarietà diretta nella struttura dei css ( > )
ma nn si risolve il problema della possibile sovrapposizione di property mai ridefinite nella classe "scopata" che vengono settate in una classe omonima globale.
In questo scenario si dovrebbe adottare la convenzione di non definire classi base (title, content, image, video ...) globali, ma un minimo contestualizzate, main-title, header-title, etc..
( pericoloso se si usano tanti componenti di terze parti )
Rimane necessario dare un minimo di contesto alla classe più profonda.

Goback to BEM
con Sass possiamo usare un mixin (bem-mixin) per dare maggiore leggibilità al file scss.
Stessa cosa val per l'html dove possiamo usare posthtml-bem per generare l'html bemmizzato.


## Few more rules (imho):

- il body ha sempre una classe di layout e un modificatore, esempio:
    - view-module: definisce il tipo di layout per visualizzare un modulo
    - users o module-users: specificità del layout

- il content ha sempre una classe base e una di modo:
    - main-content: stile base
    - content-grid/content-list: significato semantico e non di property css

- usare attributi dell'elemento come modificatori di stile

- legare quando possibile (intelligentemente) i selettori in ereditarietà diretta ( > ) per dare un minimo di struttura

### References

- https://css-tricks.com/efficiently-rendering-css/
- http://ecss.io/appendix1.html
- http://clubmate.fi/oocss-acss-bem-smacss-what-are-they-what-should-i-use/
- https://github.com/karol-f/vue-custom-element#demo
- https://vue-loader.vuejs.org/en/features/css-modules.html

