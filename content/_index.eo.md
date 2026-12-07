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
  let index = 2;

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

Amsterdama Studentasocio por **Interlingvistiko**
{class="main-quote transition"}

Saluton! Bonvenon al la paĝo de la interlingvistika asocio de Amsterdamo. Fondita en 2026, nia asocio celas krei propran Amikaron kun ĉiuj, kiuj interesiĝas pri interlingvistiko, psikolingvistiko kaj, pli specife, pri planlingvoj kaj ilia lernado. En nia asocio ni parolas la nederlandan, la anglan kaj Esperanton. Se vi scivolas pri ni, sekvu nian paĝon aŭ sendu al ni privatan mesaĝon!

---

# Amikaro
*La historio malantaŭ nia nomo*

Ni unue renkontiĝis pasintan februaron dum Esperanto-kurso ĉe la Universitato de Amsterdamo. Kio komenciĝis kiel komuna intereso pri la lingvo, iom post iom fariĝis la ideo malantaŭ Amikaro.

Nia inspiro por la nomo Amikaro venis de la Esperanto-lernolibro, kiun ni uzis dum la kurso, verkita de nia profesoro, Dr. Federico Gobbo, al kiu ni ŝuldas ĉion, kion ni scias pri la lingvo kaj interlingvistiko.

