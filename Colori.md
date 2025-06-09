# Guida ai Colori in Tailwind CSS

Questa guida fornisce una panoramica completa sui colori in Tailwind CSS, incluse le palette predefinite, l'utilizzo nelle classi utility e la personalizzazione tramite il file di configurazione.

## 1. Palette di Colori Predefinita

Tailwind CSS include una vasta gamma di colori predefiniti, organizzati in scale da `50` a `900`. Ecco alcuni dei colori principali:

| Nome Colore | Scala    | Esempio             |
|-------------|----------|---------------------|
| **Slate**   | 50 - 900 | `bg-slate-500`      |
| **Gray**    | 50 - 900 | `bg-gray-500`       |
| **Zinc**    | 50 - 900 | `bg-zinc-500`       |
| **Neutral** | 50 - 900 | `bg-neutral-500`    |
| **Stone**   | 50 - 900 | `bg-stone-500`      |
| **Red**     | 50 - 900 | `bg-red-500`        |
| **Orange**  | 50 - 900 | `bg-orange-500`     |
| **Amber**   | 50 - 900 | `bg-amber-500`      |
| **Yellow**  | 50 - 900 | `bg-yellow-500`     |
| **Lime**    | 50 - 900 | `bg-lime-500`       |
| **Green**   | 50 - 900 | `bg-green-500`      |
| **Emerald** | 50 - 900 | `bg-emerald-500`    |
| **Teal**    | 50 - 900 | `bg-teal-500`       |
| **Cyan**    | 50 - 900 | `bg-cyan-500`       |
| **Sky**     | 50 - 900 | `bg-sky-500`        |
| **Blue**    | 50 - 900 | `bg-blue-500`       |
| **Indigo**  | 50 - 900 | `bg-indigo-500`     |
| **Violet**  | 50 - 900 | `bg-violet-500`     |
| **Purple**  | 50 - 900 | `bg-purple-500`     |
| **Fuchsia** | 50 - 900 | `bg-fuchsia-500`    |
| **Pink**    | 50 - 900 | `bg-pink-500`       |
| **Rose**    | 50 - 900 | `bg-rose-500`       |

> Puoi controllare la palette dei colori completa [qui](https://tailwindcss.com/docs/colors).

Puoi utilizzare queste classi di colori con i seguenti componenti
- **text-color** -> `text-red-50`
- **background-color** -> `bg-red-50`
- **border** (bordo che occupa spazio tra gli elementi) -> `border-red-50`
- **outline** (bordo che non occupa spazio tra gli elementi) -> `outline-red-50`
- **ring** (versione ottimizzata di outline) -> `ring-red-50`
- **divide** (aggiungi bordi tra gli elementi figli all'interno di un contenitore) -> `divide-red-50`
> La sintassi di `divide` è:
> - Direzione: x (orizzontale) o y (verticale)
> - Colore: gray-200, red-500, ecc.
> ```html
> <div class="divide-y divide-gray-300">
>  <div>Elemento 1</div>
>  <div>Elemento 2</div>
>  <div>Elemento 3</div>
> </div>
> ```
- **accent** (colore degli elementi interattivi, come radio/checkbox) -> `accent-red-50`
> Utilizza `accent` per colorare gli elementi default di html (come radio/checkbox):
> ```html
> <input type="checkbox" class="accent-pink-500" />
> ```
- **custom color** (applicabile per ogni elemento sopra) -> `text-[#5a2222]`

## 3. Personalizzazione dei Colori

Puoi estendere o sovrascrivere la palette di colori nel file `tailwind.config.js`:

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        'brand-blue': {
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
        },
      },
    },
  },
};
```

Ora puoi usare `bg-brand-blue-500` e altre classi correlate.

## 4. Uso di Variabili CSS

Puoi definire variabili CSS e usarle all'interno di Tailwind:

```css
:root {
  --header-bg: #1e40af;
  --header-text: #ffffff;
}
```

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        'header-bg': 'var(--header-bg)',
        'header-text': 'var(--header-text)',
      },
    },
  },
};
```

```html
<header class="bg-header-bg text-header-text p-6">
  Intestazione personalizzata
</header>
```

## 5. Consigli e Best Practices

- **Usa le scale di colore** (p.es. `500`, `600`) per garantire coerenza nel design.  
- **Limita le personalizzazioni** per mantenere il file di configurazione pulito.  
- **Sfrutta plugin** come `@tailwindcss/forms` che adottano la palette di Tailwind.

## 6. Risorse Utili

- Documentazione ufficiale Tailwind CSS: https://tailwindcss.com/docs/customizing-colors  
- Generatore di palette: https://tailwind.ink/  
- Palette da colori esistenti: https://coolors.co/  