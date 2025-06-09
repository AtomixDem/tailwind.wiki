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

## Tipi di lista

<head></head>
Classe | Descrizione
-- | --
list-none | Nessun marker visibile
list-disc | Marker a pallino (predefinito ul)
list-decimal | Numerazione (predefinito ol)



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