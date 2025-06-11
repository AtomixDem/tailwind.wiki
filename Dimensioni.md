# 15. Dimensioni (`width` e `height`)

Tailwind offre un sistema semplice e potente per impostare larghezza e altezza con classi predefinite, incluse varianti minime, massime e responsive.

---

## 🔹 Larghezza (`width`)

| Classe       | Descrizione                             |
|--------------|------------------------------------------|
| `w-{n}`      | Larghezza fissa (es: `w-16` = 4rem)      |
| `w-px`       | 1px                                      |
| `w-full`     | 100% del contenitore                     |
| `w-screen`   | 100vw (larghezza intera dello schermo)   |
| `w-auto`     | Larghezza automatica                     |
| `w-1/2` ... `w-5/6` | Percentuali                        |
| `w-min`      | Larghezza minima del contenuto           |
| `w-max`      | Larghezza massima del contenuto          |
| `w-fit`      | Adatta al contenuto (usando `fit-content`) |

---

## 🔹 Altezza (`height`)

| Classe       | Descrizione                              |
|--------------|-------------------------------------------|
| `h-{n}`      | Altezza fissa (es: `h-20` = 5rem)         |
| `h-px`       | 1px                                       |
| `h-full`     | 100% del contenitore                      |
| `h-screen`   | 100vh (altezza intera dello schermo)      |
| `h-auto`     | Altezza automatica                        |
| `h-min`      | Altezza minima del contenuto              |
| `h-max`      | Altezza massima del contenuto             |
| `h-fit`      | Adatta al contenuto (usando `fit-content`) |

---

## 🔹 Min Width / Min Height

| Classe         | Descrizione                        |
|----------------|-------------------------------------|
| `min-w-0`      | Larghezza minima 0                 |
| `min-w-full`   | Min width: 100%                    |
| `min-w-fit`    | Min width: fit-content             |
| `min-w-max`    | Min width: max-content             |

| Classe         | Descrizione                        |
|----------------|-------------------------------------|
| `min-h-0`      | Altezza minima 0                   |
| `min-h-full`   | Min height: 100%                   |
| `min-h-screen` | Min height: 100vh                  |
| `min-h-fit`    | Min height: fit-content            |

---

## 🔹 Max Width / Max Height

| Classe         | Descrizione                        |
|----------------|-------------------------------------|
| `max-w-xs`     | `20rem` (320px)                    |
| `max-w-sm`     | `24rem`                            |
| `max-w-md`     | `28rem`                            |
| `max-w-lg`     | `32rem`                            |
| `max-w-xl`     | `36rem`                            |
| `max-w-2xl`    | `42rem`                            |
| `max-w-3xl`    | `48rem`                            |
| `max-w-4xl`    | `56rem`                            |
| `max-w-5xl`    | `64rem`                            |
| `max-w-6xl`    | `72rem`                            |
| `max-w-7xl`    | `80rem`                            |
| `max-w-full`   | 100%                               |
| `max-w-screen-sm` ... `max-w-screen-2xl` | Adatta alla dimensione dello schermo |

| Classe         | Descrizione                        |
|----------------|-------------------------------------|
| `max-h-0`      | Altezza massima 0                  |
| `max-h-full`   | 100%                               |
| `max-h-screen` | 100vh                              |
| `max-h-fit`    | Fit content                        |