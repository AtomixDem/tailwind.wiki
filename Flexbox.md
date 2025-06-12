# Contenuto della guida sistemata in markdown

# 🚀 Flexbox con Tailwind CSS

Flexbox è un sistema di layout flessibile e moderno che consente di gestire l'allineamento, la distribuzione e l'ordine degli elementi in un contenitore. Tailwind CSS semplifica l'uso di Flexbox grazie a classi utility chiare e potenti.

---

## 📦 `flex`

Attiva il layout Flexbox sul contenitore. Gli elementi figli verranno gestiti in modo flessibile lungo un asse principale (orizzontale o verticale).

| Classe         | Significato                                                                 |
|----------------|------------------------------------------------------------------------------|
| `flex`         | Attiva il layout Flexbox                                                     |
| `flex-row`     | Disposizione orizzontale (default)                                           |
| `flex-col`     | Disposizione verticale                                                       |
| `justify-*`    | Allineamento orizzontale degli elementi (es: `justify-between`, `justify-center`) |
| `items-*`      | Allineamento verticale (es: `items-center`, `items-start`)                   |
| `flex-wrap`    | Permette agli elementi di andare a capo se non c'è spazio                    |
| `flex-nowrap`  | Impedisce il wrapping                                                        |
| `flex-initial` | L’elemento può ridursi ma non cresce oltre il suo contenuto (default)        |
| `flex-none`    | L’elemento non si ridimensiona e occupa solo lo spazio del contenuto         |
| `flex-auto`    | L’elemento cresce e si restringe in base al contenitore                      |
| `flex-1`       | L’elemento occupa tutto lo spazio disponibile in proporzione                 |

---

## 🔗 `gap`

Gestisce lo spazio tra gli elementi figli del contenitore. Funziona sia con `flex` che con `grid`.

| Classe     | Spazio             |
|------------|--------------------|
| `gap-0`    | Nessuno            |
| `gap-2`    | `0.5rem`           |
| `gap-4`    | `1rem`             |
| `gap-x-4`  | Spazio solo orizzontale |
| `gap-y-4`  | Spazio solo verticale   |

🧠 **Differenza tra `gap` e `margin`:** `gap` agisce solo tra gli elementi **interni**, mentre `margin` può agire anche verso l’esterno del contenitore.

---

## 🎯 `justify-*` (asse principale)

Controlla l’allineamento degli elementi lungo l’asse principale (di default orizzontale).

| Classe             | Effetto                                         |
|--------------------|--------------------------------------------------|
| `justify-start`    | Allinea gli elementi a sinistra                 |
| `justify-center`   | Centra gli elementi                             |
| `justify-end`      | Allinea gli elementi a destra                   |
| `justify-between`  | Spazio tra ogni elemento                        |
| `justify-around`   | Spazio uniforme attorno agli elementi           |
| `justify-evenly`   | Spazio uguale tra, prima e dopo gli elementi    |

---

## 🎯 `items-*` (asse secondario)

Controlla l’allineamento degli elementi lungo l’asse secondario (verticale per `flex-row`).

| Classe             | Effetto                                               |
|--------------------|--------------------------------------------------------|
| `items-start`      | Allinea in alto (o a sinistra su `flex-col`)         |
| `items-center`     | Centra verticalmente                                  |
| `items-end`        | Allinea in basso                                      |
| `items-stretch`    | Occupa tutta l'altezza disponibile                    |
| `items-baseline`   | Allinea al testo base                                 |

---

## 🔢 `order`

Imposta l'ordine visuale degli elementi all'interno del contenitore, indipendentemente dall'ordine nel DOM.

| Classe              | Ordine assegnato     |
|---------------------|----------------------|
| `order-none`        | `0` (default)        |
| `order-first`       | `-9999`              |
| `order-last`        | `9999`               |
| `order-1` ... `12`  | Da `1` a `12`        |

🧠 Utile per riordinare elementi a seconda della viewport (`responsive design`).

---

## 📏 `basis-*`

Definisce la dimensione "base" di un elemento in Flexbox, prima di applicare `grow` o `shrink`.

| Classe          | Effetto CSS               |
|------------------|---------------------------|
| `basis-1/2`      | `flex-basis: 50%`         |
| `basis-full`     | `flex-basis: 100%`        |
| `basis-0`        | `flex-basis: 0`           |
| `basis-[value]`  | Valore personalizzato     |

🧠 In combinazione con `flex-grow`, controlla come l’elemento cresce rispetto agli altri.
"""
