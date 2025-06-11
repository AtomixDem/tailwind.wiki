# 🌄 Guida completa al background in Tailwind CSS

Tailwind CSS offre molte utility per gestire gli sfondi (`background`) in modo rapido ed efficiente.

---

## 🎨 1. Colori di sfondo (`bg-{color}`)

Usa `bg-{color}-{scale}` per assegnare un colore allo sfondo.

### Esempi:
```html
<div class="bg-blue-500 text-white p-4">Sfondo blu</div>
<div class="bg-gray-100">Sfondo grigio chiaro</div>
```

I colori seguono lo schema:  
`bg-{nome_colore}-{scala}` (es. `bg-red-200`, `bg-green-700`, ecc.)

---

## 🖼️ 2. Immagini di sfondo (`bg-[url()]`)

Puoi usare un'immagine come sfondo con `bg-[url()]` (necessita Tailwind 3+).

### Esempio:
```html
<div class="bg-[url('https://source.unsplash.com/random')] h-64 w-full bg-cover bg-center">
  Contenuto
</div>
```

---

## 🎯 3. Posizione dello sfondo (`bg-{position}`)

| Classe             | Posizione              |
|--------------------|------------------------|
| `bg-top`           | `background-position: top`           |
| `bg-center`        | `background-position: center`        |
| `bg-bottom`        | `background-position: bottom`        |
| `bg-left`          | `background-position: left`          |
| `bg-right`         | `background-position: right`         |
| `bg-left-top`      | `background-position: left top`      |
| `bg-right-bottom`  | `background-position: right bottom`  |

---

## 🔁 4. Ripetizione dello sfondo (`bg-{repeat}`)

| Classe            | Comportamento                    |
|-------------------|----------------------------------|
| `bg-repeat`       | Ripete in entrambe le direzioni  |
| `bg-no-repeat`    | Non ripete                      |
| `bg-repeat-x`     | Ripete solo in orizzontale       |
| `bg-repeat-y`     | Ripete solo in verticale         |
| `bg-repeat-round` | Adatta per riempire senza tagli  |
| `bg-repeat-space` | Spazio tra le ripetizioni        |

---

## 📐 5. Dimensione dello sfondo (`bg-{size}`)

| Classe         | Dimensione                          |
|----------------|--------------------------------------|
| `bg-auto`      | dimensione automatica               |
| `bg-cover`     | copre tutto il contenitore          |
| `bg-contain`   | l’immagine si adatta senza tagli    |

---

## 🌈 6. Gradienti (`bg-gradient-to-{dir}`)

Combina `bg-gradient-to-*` con `from-*`, `via-*` e `to-*`.

| Direzione           | Classe              |
|---------------------|---------------------|
| Alto → Basso        | `bg-gradient-to-b`  |
| Basso → Alto        | `bg-gradient-to-t`  |
| Sinistra → Destra   | `bg-gradient-to-r`  |
| Destra → Sinistra   | `bg-gradient-to-l`  |
| Diagonale ↘️        | `bg-gradient-to-br` |
| Diagonale ↖️        | `bg-gradient-to-tl` |

### Esempio:
```html
<div class="bg-gradient-to-r from-purple-400 via-pink-500 to-red-500 text-white p-4">
  Gradiente colorato
</div>
```
