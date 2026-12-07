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
  let index = 1;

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

Amsterdam Student Association for **Interlinguistics**
{class="main-quote transition"}

Saluton! Welcome to the website of the interlinguistics association of Amsterdam. Founded in 2026, we are hoping to create our own *amikaro* with anyone and everyone who has an interest in interlinguistics, psycholinguistics, and more specifically constructed languages and learning these. In this association, we speak Dutch, English, and Esperanto. If you are curious about us, sign up on the form!

---

# Amikaro
*The story behind our name*

We first crossed paths last February in an Esperanto course at the University of Amsterdam. What started as a shared interest in the language eventually turned into the idea behind Amikaro.

The name comes from Esperanto, where amikaro means “a group of friends”. It’s the title of the textbook we used during the course, written by our professor, Dr. Federico Gobbo, to whom we owe everything we know about the language and interlinguistics.
