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