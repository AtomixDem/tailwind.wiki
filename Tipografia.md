# Guida alla Tipografia in Tailwind CSS

Questa guida copre l'utilizzo delle utility di **tipografia** in Tailwind CSS: dimensioni, peso, allineamento, altezza, spaziatura e altro.

---

## Font-family
Esistono 3 tipi principali di font-family:
- **Sans Serif** (neutro) -> `font-sans`
- **Serif** (decorato) -> `font-serif`
- **Mono Space** (macchina da scrivere) -> `font-mono`

## Dimensioni del testo (`text-{size}`)

Tailwind offre classi per controllare la dimensione del testo:

| Classe         | Dimensione (rem) | Uso Comune                |
|----------------|------------------|---------------------------|
| `text-xs`      | 0.75rem          | Note, testi piccoli       |
| `text-sm`      | 0.875rem         | Testo secondario          |
| `text-base`    | 1rem             | Corpo del testo           |
| `text-lg`      | 1.125rem         | Testo leggermente più grande |
| `text-xl`      | 1.25rem          | Titoli piccoli            |
| `text-2xl`     | 1.5rem           | Titoli medi               |
| `text-3xl`     | 1.875rem         | Titoli principali         |
| ...            | ...              | ...                       |
| `text-9xl`     | 8rem             | Display molto grande      |

---

## Peso del testo (`font-{weight}`)

| Classe           | Peso     |
|------------------|----------|
| `font-thin`      | 100      |
| `font-extralight`| 200      |
| `font-light`     | 300      |
| `font-normal`    | 400      |
| `font-medium`    | 500      |
| `font-semibold`  | 600      |
| `font-bold`      | 700      |
| `font-extrabold` | 800      |
| `font-black`     | 900      |

---

## Stile del testo

- **Corsivo**: `italic`
- **Normale**: `not-italic`
- **Maiuscolo**: `uppercase`
- **Minuscolo**: `lowercase`
- **Capitalizzato**: `capitalize`

---

## Allineamento

- `text-left`
- `text-center`
- `text-right`
- `text-justify`

---

## Altezza della linea (`leading-{value}`)

Controlla la spaziatura verticale tra le righe:

- `leading-none` → 1
- `leading-tight` → 1.25
- `leading-snug` → 1.375
- `leading-normal` → 1.5
- `leading-relaxed` → 1.625
- `leading-loose` → 2

---

## Spaziatura tra lettere (`tracking-{value}`)

Controlla la spaziatura orizzontale tra le lettere:

- `tracking-tighter`
- `tracking-tight`
- `tracking-normal`
- `tracking-wide`
- `tracking-wider`
- `tracking-widest`
> Posso essere utilizzate anche classi con il `-` davanti, che indica un valore negativo dello styling.
> Per esempio, `-tracking-wide` equivale a `letter-spacing: -0.025em;`

---

## Decorazioni e trasformazioni

- **Sottolineato**: `underline`
- **Barrato**: `line-through`
- **Nessuna decorazione**: `no-underline`
- **Ombra del testo** (con plugin): `text-shadow`

---

## Liste

Tailwind ti consente di stilizzare le liste usando classi utili per:
- Tipo di lista
- Posizione dei marker
- Stile dei marker
> Per "marker" si intende il trattino (-) il pallino (•) di una lista.

### Tipi di lista:

|  Classe          | Descrizione                          |
|------------------|--------------------------------------|
| `list-none`      | Nessun marker visibile               |
| `list-disc`      | Marker a pallino (predefinito `<ul>`)|
| `list-decimal`     | Numerazione (predefinito `<ol>`)     |

Esempio:
```html
<ul class="list-disc pl-5">
  <li>Elemento 1</li>
  <li>Elemento 2</li>
</ul>
```

### Posizione dei marker:

|  Classe             |  Descrizione                             |
|---------------------|------------------------------------------|
| `list-inside`       | Il marker è dentro il contenitore        |
| `list-outside`      | Il marker è fuori (comportamento default)|

Esempio:
```html
<ul class="list-decimal list-inside">
  <li>Elemento interno</li>
  <li>Altro elemento</li>
</ul>
```

---

## Trasformazioni del testo

| Classe         | Descrizione                                      |
|----------------|--------------------------------------------------|
| `uppercase`    | Trasforma tutte le lettere in **maiuscolo**      |
| `lowercase`    | Trasforma tutte le lettere in **minuscolo**      |
| `capitalize`   | **Maiuscola la prima lettera** di ogni parola    |
| `normal-case`  | Rimuove tutte le trasformazioni precedenti       |

---

## Gestione dell'overflow del testo

Tailwind CSS fornisce utility per gestire il comportamento del testo quando supera lo spazio disponibile nel contenitore.

| Classe             | Descrizione                                     |
|--------------------|-------------------------------------------------|
| `truncate`         | Taglia il testo in eccesso e aggiunge "..."     |
| `overflow-ellipsis`| Alias di `truncate`, aggiunge i puntini di sospensione |
| `overflow-clip`    | Taglia il testo senza aggiungere puntini        |
| `whitespace-nowrap`| Impedisce il ritorno a capo, il testo resta su una sola riga |
| `break-words`      | Permette di andare a capo spezzando la parola  |
| `break-normal`     | Comportamento di rottura parole predefinito     |

---

##Comportamenti di visualizzazione

Tailwind CSS offre classi per controllare il comportamento di visualizzazione degli elementi, fondamentale per gestire layout e flusso del testo.

| Classe           | Descrizione                                    |
|------------------|------------------------------------------------|
| `block`          | Elemento a blocco, occupa tutta la larghezza disponibile |
| `inline`         | Elemento inline, si comporta come testo, non rompe linea |
| `inline-block`   | Inline ma con proprietà di blocco (dimensioni, margini) |
| `inline-flex`    | Inline con comportamento flexbox               |
| `flex`           | Elemento blocco con layout flexbox             |
| `hidden`         | Nasconde l’elemento (display: none)             |

---

## Allineamento verticale (`vertical-align`)

Tailwind CSS fornisce utility per controllare l’allineamento verticale degli **elementi inline**, **inline-block** e **table-cell** rispetto ad altri elementi nella stessa riga.

| Classe            | CSS equivalente         | Descrizione                                      |
|-------------------|-------------------------|--------------------------------------------------|
| `align-baseline`  | `vertical-align: baseline` | Allineato alla linea di base del testo (default) |
| `align-top`       | `vertical-align: top`      | Allineato alla parte superiore dell'elemento più alto |
| `align-middle`    | `vertical-align: middle`   | Allineato verticalmente al centro                |
| `align-bottom`    | `vertical-align: bottom`   | Allineato alla parte inferiore                   |
| `align-text-top`  | `vertical-align: text-top` | Allineato alla parte superiore del testo         |
| `align-text-bottom`| `vertical-align: text-bottom` | Allineato alla parte inferiore del testo     |
| `align-sub`       | `vertical-align: sub`      | Simula testo in posizione di pedice (subscript)  |
| `align-super`     | `vertical-align: super`    | Simula testo in posizione di apice (superscript) |

---

## Gestione della suddivisione delle parole (`word-break`)

Tailwind CSS fornisce utility per controllare **come** e **quando** spezzare le parole che superano lo spazio disponibile.

| Classe           | CSS equivalente            | Descrizione                                                                 |
|------------------|----------------------------|-----------------------------------------------------------------------------|
| `break-normal`   | `overflow-wrap: normal; word-break: normal;` | Comportamento di default: spezza solo agli spazi            |
| `break-words`    | `overflow-wrap: break-word;` | Permette di spezzare una parola lunga se necessario                         |
| `break-all`      | `word-break: break-all;`     | Spezza ovunque, anche nel mezzo delle parole                                |
| `truncate`       | `white-space: nowrap; overflow: hidden; text-overflow: ellipsis;` | Tronca il testo lungo con "…" (puntini)                                    |

---

## Plugin Tipografia (`@tailwindcss/typography`)

Aggiunge uno stile predefinito per contenuti ricchi come articoli o blog:

```bash
npm install @tailwindcss/typography
```

```js
// tailwind.config.js
plugins: [
  require('@tailwindcss/typography'),
]
```

```html
<article class="prose">
  <h1>Titolo</h1>
  <p>Contenuto dell'articolo...</p>
</article>
```