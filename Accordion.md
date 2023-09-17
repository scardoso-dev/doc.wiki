<div align="center">
  <h1>Documentation pour la création d'un Accordion</h1>
</div>

## Introduction
Un accordion est un élément d'interface utilisateur qui permet de masquer ou de montrer du contenu supplémentaire lorsque l'utilisateur interagit avec un bouton de bascule. Cette documentation vous guidera pour créer un accordion en utilisant HTML et des attributs personnalisés.

<br>

<div align="center">

| Fonctionnalité                            | Disponibilité |
| ----------------------------------------- | -------------- |
| Animation à l'ouverture                    | <div align="center">✅</div>   |
| Animation à la fermeture                  | <div align="center">✅</div>   |
| Prévention du cliqueur fou                | <div align="center">✅</div>   |
| Activation de l'animation avec attribut   | <div align="center" style="background-color:red; padding:2px; border-radius:50%;">❌</div>   |
| Fermeture automatique du dernier ouvert  | <div align="center">✅</div>   |

</div>

## Sommaire

- [Introduction](#introduction)
- [Informations sur les data attributes](#informations-sur-les-data-attributes)
- [Informations sur les classes](#informations-sur-les-classes)
- [Exemple de code](#exemple-de-code)

<br>

### Informations sur les data attributes
> * _**data-accordion-parent**_ <br><br>
Le `data-accordion-parent` doit contenir l'ID du conteneur qui englobe les éléments `.accordion__container`. Il permet de fermer automatiquement l'accordion ouvert lorsqu'on clique sur un autre .accordion_button.

<br>

> * _**data-accordion-collapse**_<br><br>
Le `data-accordion-collapse` contiendra l'id du panel de l'accordion (la partie qui doit s'ouvrir lorsqu'on clique).

<br>

### Informations sur les classes 
Les classes `accordion__container`, `accordion_button `, `panel hidden` sont obligatoires pour le bon fonctionnement du composant UI. 

<br>

## Exemple de code
Voici un exemple de code pour créer un accordion :
```
<div id="accordionsExample">
  <div class="accordion__container">
    <button data-accordion-collapse="accordionExample" type="button" class="accordion_button">
      <span class="title">titre</span>
        <svg data-accordion-icon class="icon_arrow" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd"></path></svg>
    </button>
    <div id="accordionExample" class="panel hidden" data-accordion-parent="accordionsExample">
    </div>
  </div>
</div>
```

<br>

<div align="right">
<i>Documentation rédigée par <code>Samuel CARDOSO</code>.</i>
</div>