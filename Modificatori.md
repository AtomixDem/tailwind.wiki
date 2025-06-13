# 🧩 Guida ai Modificatori in Tailwind CSS

Tailwind offre un'ampia gamma di **modificatori** (o "pseudo-classi") per gestire stati interattivi, form, posizioni, dati e altro. Possono essere usati da soli o impilati per creare combinazioni avanzate.

---

## 🎯 `hover:`
Applica lo stile quando l’utente passa con il cursore sopra l’elemento.

```html
<button class="bg-blue-500 hover:bg-blue-700">Hover Me</button>
```

---

## 🔍 `focus:`
Si attiva quando un elemento (tipicamente un input) è selezionato o attivo tramite tastiera o click.

```html
<input class="border focus:outline-none focus:ring-2" />
```

---

## 👆 `active:`
Riferito allo stato in cui un elemento viene cliccato (mentre si tiene premuto).

```html
<button class="bg-green-500 active:bg-green-700">Click Me</button>
```

---

## ☑️ `checked:`
Si usa con checkbox o radio button selezionati.

```html
<input type="checkbox" class="checked:bg-blue-500" />
```

---

## 🧱 `first:` / `last:`
Applica lo stile solo al primo o all’ultimo elemento figlio.

```html
<ul>
  <li class="first:text-red-500 last:text-blue-500">Voce</li>
</ul>
```

---

## 🔢 `odd:` / `even:`
Usato in liste o griglie per alternare gli stili su righe dispari o pari.

```html
<tr class="odd:bg-gray-100 even:bg-white">...</tr>
```

---

## 📭 `empty:`
Si attiva quando l’elemento non contiene alcun contenuto.

```html
<div class="empty:hidden">Non mi vedrai se sono vuoto</div>
```

---

## 🚫 `disabled:`
Stile per input, button o form disabilitati.

```html
<button class="disabled:opacity-50" disabled>Non cliccabile</button>
```

---

## 👥 `group` e `group-hover`
Permette di attivare gli stili di un elemento figlio quando il genitore ha l’interazione.

```html
<div class="group hover:bg-gray-100">
  <p class="group-hover:text-blue-500">Testo</p>
</div>
```

---

## 🔧 `group-*` personalizzati
Puoi creare gruppi con nomi personalizzati per gestire più interazioni.

```html
<div class="group/mygroup hover:bg-gray-200">
  <p class="group-hover/mygroup:text-pink-500">Cambia con hover</p>
</div>
```

---

## 🪞 `before:` e `after:`
Usa questi modificatori con `content` per aggiungere contenuti decorativi.

```html
<p class="before:content-['👉'] before:mr-2">Elemento con before</p>
```

---

## ✏️ `placeholder:`
Stilizza il testo segnaposto degli input.

```html
<input placeholder="Scrivi qui..." class="placeholder:text-gray-400" />
```

---

## 🏷️ `data-*` attributes
Puoi stilizzare gli elementi in base ai loro attributi `data-*`.

```html
<button data-state="open" class="data-[state=open]:bg-green-500">Apri</button>
```

---

## 🧠 Stack dei modificatori
I modificatori possono essere **impilati** per comportamenti complessi.

```html
<button class="hover:disabled:bg-gray-400 group-hover:focus:ring-2">Avanzato</button>
```

---

## ✅ Conclusione

Grazie ai modificatori, Tailwind ti permette di gestire interazioni, stati ed effetti avanzati con poche classi, mantenendo il codice leggibile e potente.