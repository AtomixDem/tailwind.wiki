# 🌙 Guida alla Dark Mode in Tailwind CSS

Tailwind CSS supporta la **dark mode** in modo flessibile, sia con il rilevamento automatico del tema del sistema operativo che tramite classi personalizzate. Puoi anche salvare lo stato del tema usando JavaScript o CSS.

---

## 🖥️ Dark Mode legata al sistema operativo

Tailwind usa per default il `media` strategy, cioè rileva automaticamente se l’utente ha attivato la dark mode nel sistema operativo.

### ✅ Come funziona:

```js
// tailwind.config.js
module.exports = {
  darkMode: 'media', // usa le preferenze del sistema (default)
}
```

### 🌚 Uso nel codice HTML:

```html
<div class="bg-white text-black dark:bg-black dark:text-white">
  Ciao in Light o Dark Mode!
</div>
```

---

## 🎛️ Dark Mode tramite classi (class strategy)

Puoi controllare manualmente il tema tramite una **classe** personalizzata sul tag `<html>` o un contenitore.

### ✅ Configurazione:

```js
// tailwind.config.js
module.exports = {
  darkMode: 'class', // abilita la modalità tramite classe
}
```

### 🔧 Esempio HTML:

```html
<html class="dark">
  <body class="bg-white text-black dark:bg-gray-900 dark:text-white">
    Contenuto con tema controllato a mano
  </body>
</html>
```

Puoi aggiungere o rimuovere la classe `dark` via JavaScript per cambiare il tema.

---

## 💾 Salvare lo stato del tema con JavaScript

Puoi salvare la preferenza dell’utente (light o dark) nel `localStorage` e applicarla al caricamento della pagina.

### 📜 Esempio JavaScript:

```js
// Imposta il tema
function setTheme(theme) {
  localStorage.setItem('theme', theme);
  document.documentElement.classList.toggle('dark', theme === 'dark');
}

// Applica il tema salvato all’avvio
const savedTheme = localStorage.getItem('theme');
if (savedTheme) {
  document.documentElement.classList.toggle('dark', savedTheme === 'dark');
}
```

Puoi anche creare un pulsante toggle per cambiare dinamicamente:

```html
<button onclick="toggleTheme()">Cambia tema</button>
<script>
function toggleTheme() {
  const current = localStorage.getItem('theme') === 'dark' ? 'light' : 'dark';
  setTheme(current);
}
</script>
```

---

## ✅ Conclusione

Tailwind CSS rende semplice implementare la dark mode in modo automatico o manuale. Scegli la strategia più adatta al tuo progetto e offri ai tuoi utenti un’interfaccia più accessibile e personalizzabile.
