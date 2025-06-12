# 🧱 Grid Layout con Tailwind CSS

Il sistema di layout `grid` di Tailwind CSS consente di creare strutture complesse e reattive, gestendo righe e colonne in modo efficiente.

---

## 🔲 `grid`

Attiva il layout a griglia sul contenitore. Gli elementi figli vengono posizionati automaticamente secondo la configurazione della griglia.

| Classe | Descrizione |
|--------|-------------|
| `grid` | Imposta il contenitore come griglia CSS. |
| `inline-grid` | Imposta il contenitore come griglia inline. |

---

## 📐 `grid-cols-*`

Definisce il numero di colonne nella griglia.

| Classe        | Descrizione |
|---------------|-------------|
| `grid-cols-1` | 1 colonna |
| `grid-cols-2` | 2 colonne |
| ...           | ... fino a `grid-cols-12` |
| `grid-cols-none` | Nessuna colonna definita |

---

## 🧭 `grid-rows-*`

Definisce il numero di righe nella griglia.

| Classe        | Descrizione |
|---------------|-------------|
| `grid-rows-1` | 1 riga |
| `grid-rows-2` | 2 righe |
| ...           | ... fino a `grid-rows-6` |
| `grid-rows-none` | Nessuna riga definita |

---

## 📏 `col-span-*` & `row-span-*`

Controlla per quante colonne o righe si estende un elemento.

| Classe          | Descrizione |
|-----------------|-------------|
| `col-span-1`    | L'elemento occupa 1 colonna |
| `col-span-2`    | L'elemento occupa 2 colonne |
| `row-span-1`    | L'elemento occupa 1 riga |
| `row-span-3`    | L'elemento occupa 3 righe |
| `col-span-full` | L'elemento occupa tutte le colonne |

---

## 🎯 `col-start-*` / `col-end-*`

Definisce dove inizia o finisce una colonna.

| Classe         | Descrizione |
|----------------|-------------|
| `col-start-1`  | Inizia dalla colonna 1 |
| `col-end-3`    | Termina prima della colonna 3 |
| `row-start-2`  | Inizia dalla riga 2 |
| `row-end-4`    | Termina prima della riga 4 |

Queste classi offrono un controllo preciso sul posizionamento manuale di un elemento nella griglia.

---

## 🔁 `grid-flow-*`

Definisce la direzione automatica in cui gli elementi vengono inseriti nella griglia.

| Classe              | Descrizione |
|---------------------|-------------|
| `grid-flow-row`     | Gli elementi fluiscono per righe (default) |
| `grid-flow-col`     | Gli elementi fluiscono per colonne |
| `grid-flow-row-dense` | Le righe si riempiono in modo più compatto |
| `grid-flow-col-dense` | Le colonne si riempiono in modo più compatto |

🧠 Utile per layout dinamici con contenuti variabili.

---

## ✅ Conclusione

Tailwind rende l'uso del Grid Layout semplice e potente. Con poche classi utility, puoi costruire layout reattivi e ben strutturati, con pieno controllo su righe, colonne e il posizionamento degli elementi.