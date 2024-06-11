# Ontwerpen

[](https://m3.material.io/foundations/content-design/style-guide/ux-writing-best-practices)
## schetsen
## Font pairing

De opdrachtgever had aangegeven dat zij de combinatie van font pairing en minimalistisch kleurgebruik(in dit geval groen als accent kleur). Daarom wilde ik font pairing toepassen op een manier waar de detail geinspireerd zijn op haar vakgebied. Voor de heading heb ik gekozen voor een font die voornamelijk gebruikt wordt in het schrijven van literaire producten, op basis van mijn bron heb ik gekeken naar de volgend fonts:  
![image](https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/4c10212f-78cb-4ccb-9444-d06e1a98e331)

## WCAG 

Tijdens het maken van de blog overview pagina liep ik tegen een knelpunt aan. Er waren een aantal kleuren die niet goed zichtbaar waren ivm de achetergrond. Ik heb daarom een [Color contrast test](https://color.a11y.com/) gedaan. Hieronder zijn de resultaten:
![image](https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/44bb583b-654b-4e54-a3c9-f1f14e461478)


Om wat meer inspiratie te krijgen heb ik op [random a11y](https://randoma11y.com/) keken naar random kleuren die een goed contrast hebben met grijs. Mijn eerste optie was meteen mijn eerste keuze geworden omdat het perfect past bij het oude pallet. 

![image](https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/8ca59f13-2683-4ede-b596-a2d2dc7944a8)


Op basis van mijn nieuwe bevindingen heb ik de volgende kleuren gebruikt.

| Oude kleuren | Nieuwe kleuren |
|--------------|----------------|
| #3A5543      | #00FF7F        |
| #50795E      | #9ED09A        |
| #96AB9D      | #BFD9C8        |


##  Componenten
In SvelteKit kun je componenten maken volgens het principe van atomic design, wat betekent dat je UI-elementen opdeelt in atomen (kleinste eenheden zoals knoppen en invoervelden), moleculen (combinaties van atomen zoals een zoekbalk), organismen (complexere structuren zoals navigatiebalken), templates en pagina's. Door deze componenten te verbinden met data uit DatoCMS via API-integraties, kun je dynamische en herbruikbare elementen creëren. Dit zorgt voor een flexibele werking van de website, omdat je gemakkelijk content kunt beheren en componenten kunt aanpassen of uitbreiden zonder dat dit veel invloed heeft op andere delen van de site. Hierdoor wordt het onderhoud en de schaalbaarheid van de website verbeterd, wat zowel de gebruikerservaring als de ontwikkelervaring ten goede komt.
### Schetsen

<img src="https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/ae57efc0-6177-4bc0-a90d-17353adc611c" alt="drawing" width="300" height="400"/>

<img src="https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/5b89f186-410f-4a57-b1b8-3617b2757d81" alt="drawing" width="300" height="400"/>

<img src="https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/5b6f9f49-7850-4766-a7e2-4a3b44e3f258" alt="drawing" width="300" height="400"/>


### Sveltekit
![image](https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/8c0eaffd-057c-44cf-8acc-c67102a89f88)
Door de reviewcarrousel op te delen in moleculen en atomen zorg je ervoor dat onderdelen hergebruikt kunnen worden. In mijn geval heb ik de cards los van de cardcarrousel gemaakt, zodat de data die vanuit het CMS wordt geladen, ingeladen kan worden door middel van een `foreach` of, in het geval van SvelteKit, een `each`.

de componenten kan je inladen door de volgende code toe te passen:
``` <script>
import Reviews from "../lib/components/reviews/Reviews.svelte";
</script>

  <Reviews />
```

In de review.svelte wordt de data ingeladen en in kaartjes gezet door een each loop:
``` <script>
  import ReviewCard from "./ReviewCard.svelte";
  export let data;
  const reviews = data?.allReviews || [];
</script>

<section class="review">
{#each reviews as review }
   <ReviewCard
    naam="{review.name}"
    review="{review.content}"
    url="{review.afbeelding.url}"
  />
{/each}
 
</section>```

in de reviewCards word er rekening gehouden met dynamische content:
```<script>
    export let naam
    export let review
    export let url
</script>

<article class="card-img">
    <img src="{url}" alt="afbeelding van persoon">
  </article>

  <article class="card-content">
    <h3>{naam}</h3>
    <q>
      {review}
    </q>
  </article>
<style>
```


## Updates na feedback
<img src="https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/aaae1273-3717-493f-883f-bef15b97df44" alt="drawing" width="300" height="250"/>




### kleur
De opdrachtgever had aangegeven dat zij de zacht zwarte kleur niet echt mooi vindt. Ik heb tijdens ons gesprek aangegeven dat puur zwart op puur wit niet goed leesbaar is voor mensen met astigmatisme. Ook vond ze de kleur groen toch niet passen bij haar webssite, dit heb ik veranderd naar blauw op basis van de feedback.

![Screenshot 2023-11-23 140919](https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/08a6535d-fa6a-4758-a094-60dcf6cedc9f)

### vormgeving
Na feedback heb ik de afgeronde card vierkant gemaakt.

## itereren

Het maken van verschillende iteraties is een goede frontend design principe omdat het zorgt voor voortdurende verbetering en verfijning van het ontwerp. Door iteratief te werken, kunnen ontwerpers en ontwikkelaars regelmatig feedback verzamelen van gebruikers en belanghebbenden, wat helpt bij het identificeren van problemen en het verifiëren van oplossingen. Dit proces bevordert een gebruiksvriendelijke en effectieve interface door stapsgewijs aanpassingen te maken die gebaseerd zijn op concrete data en inzichten. Bovendien maakt iteratief ontwerpen het mogelijk om flexibel te reageren op veranderende vereisten en nieuwe ideeën, wat leidt tot een robuuster en beter afgestemd eindproduct.

[link naar figma](https://www.figma.com/design/dl9EFuXDZu9sTcvFdAIijA/Erica-van-Dooren?node-id=0-1&t=NPoRJo9D49BAYGmS-1)

<img src="https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/d328c501-b5a8-4436-b2a3-850c11db2790" alt="drawing" width="600" height="350"/>

iteraties van de homepage.alle iteraties van de designs


<img src="https://github.com/NBadeloe/free-space-erica-van-dooren/assets/48018083/8f70a196-9dad-4627-962c-faba6f9be626" alt="drawing" width="400" height="200"/>

alle iteraties van de designs



## Bronnen

[best google fonts](https://kinsta.com/blog/best-google-fonts/)
[font pairing](https://www.fontpair.co/all)
[libre caslon display](https://fonts.google.com/specimen/Libre+Caslon+Display)
[font pair playfair display & lato](https://www.fontpair.co/pairings/playfair-display-lato)
[arcade labs website als inspo]https://www.awwwards.com/sites/arcade-labs