# Proprietà di layout

Tailwind mette a disposizione diverse classi per gestire le proprietà del layout di un elemento.

---

## Differenze tra `border-box` e `content-box`:

La differenza tra `border-box` e `content-box` riguarda come viene calcolata la larghezza e l'altezza di un elemento HTML in CSS.

- `border-box`: Larghezza/altezza = contenuto + padding + bordi
- `content-box`: I padding e i bordi si aggiungono alla dimensione.

Proprietà | Contenuto | Padding e Border
-- | -- | --
`content-box` | 📏 width = solo contenuto | ➕ aggiunti esternamente
`border-box` | 📏 width = tutto incluso | ✅ già dentro la dimensione

## 📦 Display

| Classe        | Significato                |
|---------------|----------------------------|
| `block`       | Elemento a blocco          |
| `inline-block`| Blocchi che scorrono in linea |
| `inline`      | Comportamento inline       |
| `flex`        | Flexbox                    |
| `inline-flex` | Flex in linea              |
| `grid`        | Griglia CSS                |
| `hidden`      | Nasconde l’elemento        |

---

## 📐 `container` – Contenitore centrale

```html
<div class="container mx-auto">
```

- **`container`**: aggiunge una larghezza massima responsive.
- **`mx-auto`**: centra il contenuto orizzontalmente.

---

## 📦 `position`

| Classe       | Significato            |
|--------------|------------------------|
| `static`     | Posizionamento normale |
| `relative`   | Relativo al flusso     |
| `absolute`   | Posizionato rispetto al contenitore con `relative` |
| `fixed`      | Fisso nella viewport   |
| `sticky`     | Si blocca durante lo scroll |

---

## 🧲 `top`, `bottom`, `left`, `right`

Per spostare un elemento **posizionato** (es. `absolute`):

```html
<div class="absolute top-0 right-4">
```

---

## 🔄 `z-index` – Livello di sovrapposizione

| Classe      | Valore     |
|-------------|------------|
| `z-0`       | 0          |
| `z-10`      | 10         |
| `z-20` ...  | ...        |
| `z-auto`    | automatico |

---

## 📦 `flex` e `grid` (sistemi di layout)

### ➤ Flexbox

```html
<div class="flex justify-between items-center">
```

| Classe             | Descrizione                  |
|--------------------|------------------------------|
| `flex-row`         | Direzione orizzontale (default) |
| `flex-col`         | Direzione verticale          |
| `justify-*`        | Allineamento orizzontale     |
| `items-*`          | Allineamento verticale       |
| `flex-wrap`        | Permette il wrapping         |
| `gap-*`            | Spazio tra elementi          |

---

### ➤ Grid

```html
<div class="grid grid-cols-3 gap-4">
```

| Classe             | Descrizione                     |
|--------------------|----------------------------------|
| `grid-cols-*`      | Numero di colonne               |
| `col-span-*`       | Quante colonne occupa un elemento |
| `gap-*`            | Spazio tra righe e colonne       |
| `grid-rows-*`      | Righe personalizzate            |

---

## 🎯 `order` – Ordine degli elementi (Flex/Grid)

```html
<div class="order-1">Secondo</div>
<div class="order-2">Terzo</div>
<div class="order-0">Primo</div>
```

---

## 🔳 `visibility` e `overflow`

| Classe       | Significato             |
|--------------|-------------------------|
| `visible`    | Elemento visibile       |
| `invisible`  | Nascosto ma occupa spazio |
| `overflow-auto` | Scroll se necessario |
| `overflow-hidden` | Nascosto            |
| `overflow-scroll` | Scroll forzato      |

---

## 🎚 `aspect-ratio` (Tailwind ≥ 3.x)

```html
<div class="aspect-[16/9]">
```

Mantiene il **rapporto larghezza/altezza**.
