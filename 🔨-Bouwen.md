# Spike 1

## Uiteindelijke idee
Ik heb in plaats van de cards, de footer gekozen. Ik vond het lava-lamp idee te leuk en wilde het graag maken, alleen zijn de kaartjes te klein voor het idee. Uiteindelijk heb ik ervoor gekozen om het lava lamp idee op de footer te doen. 

Ik heb in de footer 15 verschillende div's gemaakt met de classnaam `particle`. Dit moeten dan de bubbels voorstellen. 
```html
<div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="particle"></div>
  <div class="border"></div>
```

Ik heb daarna een svg gemaakt genaamd `bubble` om de bubbels te kunnen realiseren van het lava-lamp idee.
```html
<svg>
  <defs>
    <filter id="bubble">
      <feGaussianBlur in="SourceGraphic"
      stdDeviation="0" />
      <feColorMatrix in="name" mode="matrix"
      values="1 0 0 0 0
              0 1 0 0 0
              0 0 1 0 0
              0 0 0 30 -15" />
      <feBland in="SourceGraphic" />
    </filter>
  </defs>
</svg>
```

Ik heb daarna een animatie gemaakt genaamd `fall`.
```css
@keyframes fall {
    0% {top: -20%;}
    20% {top: 0%;}
    80% {top: 85%;}
    100% {top: 100%;}
  }
```

Hierna heb ik alle verschillende particles aangeroepen in de CSS en ieder een verschillende positie gegeven.
```css
.particle:nth-of-type(2n) {
    width: 60px;
    height: 60px;
  }

  .particle:nth-of-type(3n) {
    width: 120px;
    height: 120px;
  }

.particle:nth-of-type(1) {
    left: 30%;
    animation-delay: 1s;
  }

  .particle:nth-of-type(2) {
    left: 60%;
    animation-delay: 2s;
  }
```

# Spike 2
Ik heb voor het idee niet al te interessante code gebruikt omdat ik de focus meer heb gelegd op compositie. Ik heb wel voor het eerst gebruik gemaakt van grid. Ik ben nog beetje aan het leren hoe ik dit moet doen, maar tot nu toe is mijn ervaring met grid best positief. Ik ben nog niet toegekomen aan het animeren van de background, dit wilde ik later in de week nog toevoegen.

```css
main {
    display: grid;
    grid-template-rows: 1fr 1fr; 
    grid-template-columns: 1fr 1fr; 
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background: radial-gradient(at 30% -5%, #92f2f2, #d6cff1, rgba(255, 255, 255, 0) 25%), radial-gradient(at 50% 70%, #c4f2e5, rgba(255, 255, 255, 0) 30%), radial-gradient(at 70% 0%, #d6cff1, rgba(255, 255, 255, 0) 20%), linear-gradient(75deg, #92f2f2 5%, rgba(255, 255, 255, 0), #a8d0f0, rgba(255, 255, 255, 0), #eed5f2, rgba(255, 255, 255, 0), #d6cff1, rgba(255, 255, 255, 0), #c4f2e5 90%), radial-gradient(at 30% 50%, #92f2f2, rgba(255, 255, 255, 0) 30%), radial-gradient(at 30% 50%, #9cb9fc, rgba(255, 255, 255, 0) 30%), radial-gradient(at 100% 50%, #92f2f2, #c2dcf2, rgba(255, 255, 255, 0) 50%), linear-gradient(115deg, #92f2f2 5%, #a8d0f0 10%, #d6cff1, #eed5f2 20%, #a8d0f0, #a8d0f0 30%, #d6cff1, #c2dcf2 40%, #92f2f2, #a8d0f0 70%);
}
```