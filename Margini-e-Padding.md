# Margini e Padding

- **Margini**: sono la distanza tra un elemento e un altro elemento (quindi distanza esterna).
- **Padding**: è la distanza interna di un elemento dal suo bordo al suo contenuto.

## ❓ Come capiamo la misura effettiva di un padding o margin?

Quando vediamo scritto `p-10` oppure `m-10`, per capire il valore effettivo (in px o rem) possiamo eseguire un semplice calcolo:
- **Valore in px**: calcoliamo 10 (numero dopo `p-` o `m-`) moltiplicato per 4.
- **Valore in rem**: calcoliamo 10 (numero dopo `p-` o `m-`) diviso per 4.

> Per esempio `p-10` equivale a `2.5rem` o `40px`.

---

## 🔹 Margini (`margin`)

| Classe       | Lato interessato       | Esempio        |
|--------------|-------------------------|----------------|
| `m-4`        | Tutti i lati             | Margine di 1rem (4) su tutti i lati |
| `mt-4`       | Margine superiore        | `margin-top: 1rem` |
| `mb-4`       | Margine inferiore        | `margin-bottom: 1rem` |
| `ml-4`       | Margine sinistro         | `margin-left: 1rem` |
| `mr-4`       | Margine destro           | `margin-right: 1rem` |
| `mx-4`       | Orizzontale (left & right) | `margin-left/right: 1rem` |
| `my-4`       | Verticale (top & bottom)  | `margin-top/bottom: 1rem` |
| `m-auto`     | Margine automatico        | Per centrare orizzontalmente (utile in layout flex o block) |
| `-m-4`       | Margine negativo          | `margin: -1rem` |

---

## 🔹 Padding

| Classe       | Lato interessato       | Esempio        |
|--------------|-------------------------|----------------|
| `p-4`        | Tutti i lati             | Padding di 1rem su tutti i lati |
| `pt-4`       | Padding superiore        | `padding-top: 1rem` |
| `pb-4`       | Padding inferiore        | `padding-bottom: 1rem` |
| `pl-4`       | Padding sinistro         | `padding-left: 1rem` |
| `pr-4`       | Padding destro           | `padding-right: 1rem` |
| `px-4`       | Padding orizzontale      | `padding-left/right: 1rem` |
| `py-4`       | Padding verticale        | `padding-top/bottom: 1rem` |

---

## 📏 Spaziatura tra elementi figli

La utility `space` di Tailwind CSS permette di **inserire automaticamente margini** tra elementi **fratelli** (sibling), **senza aggiungere margini manualmente** a ogni elemento.

Classe | Direzione | Cosa fa
-- | -- | --
space-y-{n} | verticale (top) | Spazio tra colonne in colonna (flex-col)
space-x-{n} | orizzontale (left) | Spazio tra righe in riga (flex-row)
space-y-reverse | inverte la direzione dello space-y
space-x-reverse | inverte la direzione dello space-x

> Esempio:
> ```html
> <!-- Spaziatura orizzontale -->
> <div class="flex space-x-6">
>   <div>🔵</div>
>   <div>🟢</div>
>   <div>🔴</div>
> </div>
> ```
>
> Risultato:
> ```
> 🔵 <spazio di 6> 🟢 <spazio di 6> 🔴
> ```


