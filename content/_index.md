---
title:
toc: false
---

<script type="module">
  import { animate, scrambleText } from 'https://esm.sh/animejs';

  const namen = [
    "Amsterdamse Studentenvereniging voor <b>Interlinguïstiek</b>",
    "Amsterdam Student Association for <b>Interlinguistics</b>",
    "Amsterdama Studentasocio por <b>Interlingvistiko</b>"
  ];

  const animatieDuur = 1200;
  const pauze = 10000;
  let index = 0;

  function transitie() {
    index = (index + 1) % namen.length;

    animate('.transition', {
        innerHTML: scrambleText({
            text: namen[index],
            duration: animatieDuur,
          }),
        loop: false,
        onComplete: () => {
          setTimeout(transitie, pauze);
        },
    });
  };

  
  setTimeout(transitie, pauze);
</script>

Amsterdamse Studentenvereniging voor **Interlinguïstiek**
{class="main-quote transition"}

Saluton! Welkom op de website van de interlinguïstiekvereniging van Amsterdam. We zijn opgericht in 2026, en we hopen onze eigen *amikaro* te maken met iedereen die geïnteresseerd is in interlinguïstiek, psycholinguïstiek, en meer specifiek kunsttalen en het leren van deze. Binnen deze vereniging spreken we Nederlands, Engels, en Esperanto. Nieuwsgierig geworden? Meld je dan aan via het aanmeldingsformulier!

---

# Amikaro
*Het verhaal achter onze naam*

We ontmoetten elkaar afgelopen februari voor het eerst tijdens het vak Esperanto op de Universiteit van Amsterdam. Wat begon als een gedeelde interesse in taal, groeide langzaamaan uit tot het idee voor Amikaro.

De naam komt uit het Esperanto, waarin Amikaro ‘een groep vrienden’ betekent. Het is bovendien de titel van het lesboek dat we tijdens het vak gebruikten, geschreven door onze professor dr. Federico Gobbo. Aan hem hebben we al onze kennis over Esperanto en interlinguïstiek te danken.




