- nom :Coelho--Danta
- prénom :Matias
- URL Netlify : https://ornate-beignet-c1628a.netlify.app

# Travail

N'oublier pas votre nom, prénom et l'URL de publication Netlify...

# Ouvrir manuellement le dialogue

Testez dans la console :

```js
lightBox = document.querySelector("#lightbox");

lightBox.showModal();

lightBox.close();
```

# Code CSS

Faire le code CSS pour la mise ne forme du dialogue (étant ouvert !).

Vous devez obtenir comme la vidéo sur Moodle.

[::backdrop](https://developer.mozilla.org/fr/docs/Web/CSS/::backdrop) pour la mise en forme du fond.

**Faire de nombreux commits pour chaque étape**

```css
/**
* Lightbox
*/

img[data-full-img] {
  cursor: pointer;
}

#lightbox {
  max-width: 90vw;
  max-height: 90vh;
  padding: 0;
  border: 0;
  background: transparent;
  overflow: hidden;
}
#lightbox[open] {
  animation: lightbox-open 600ms;
}
@keyframes lightbox-open {
  from {
    transform: scale(0.1);
  }
}

dialog#lightbox::backdrop {
  background: rgb(0 0 0 / 80%);
  animation: backdrop-fade-in 3s;
}
@keyframes backdrop-fade-in {
  from {
    opacity: 0;
  }
}

#lightbox img {
  display: block;
  max-width: 90vw;
  max-height: 90vh;
}
```

# Code JS

Pour montrer le dialogue, utiliser la méthode [showModal](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal) et fait qu'un click sur lui le ferme ([close](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/close)).

Faire qu'un clic sur une miniature ouvre l'image correspondante (attribut `data-full-img`). Lire le "data attribute" par la propriété [dataset](https://developer.mozilla.org/fr/docs/Web/API/HTMLElement/dataset)

**Faire de nombreux commits pour chaque étape**

```js
// *** LIGHTBOX ***

const lightBox = document.querySelector("#lightbox");

const lightBoxImg = document.querySelector("#lightbox img");

lightBoxImg?.addEventListener("click", () => lightBox.close());

document.body.addEventListener("click", (evt) => {
  if (!evt.target.matches("[data-full-img]")) return;
  lightBoxImg.src = evt.target.dataset.fullImg;
  lightBox.showModal();
});
```
