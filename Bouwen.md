## DatoCMS
Om de website dynamisch te maken wat betreft data, heb ik ervoor gekozen om gebruik te maken van een headless CMS. Een headless CMS is een contentmanagementsysteem dat de backendfunctionaliteit biedt voor het creëren, beheren en leveren van content, maar zonder de bijbehorende frontend presentatielaag, waardoor ontwikkelaars meer flexibiliteit hebben bij het implementeren van de gebruikersinterface. Mijn oorspronkelijke plan was om Prismic te gebruiken, voornamelijk vanwege de gratis optie en de eenvoudige gebruikersinterface. Op aanbeveling van een oud-student (S.O. Daan) heb ik echter besloten om DatoCMS te gebruiken. De voordelen van DatoCMS zijn:

* Gebruikers per project: DatoCMS biedt een onbeperkt aantal gebruikers per project, wat betekent dat je zoveel teamleden kunt toevoegen als nodig is om samen te werken aan het beheren en bijwerken van de content. Prismic heeft echter een beperking op het aantal gebruikers per project, wat kan resulteren in extra kosten als je meer teamleden wilt toevoegen dan het toegestane aantal in je abonnement.

* Gebruikersinterface (UI): DatoCMS staat bekend om zijn intuïtieve en gebruiksvriendelijke gebruikersinterface. Het biedt een gestroomlijnde en moderne UI die het gemakkelijk maakt voor gebruikers om content te maken, te bewerken en te beheren zonder veel training. Aan de andere kant wordt Prismic soms bekritiseerd vanwege de complexiteit van de gebruikersinterface. Sommige gebruikers vinden de UI minder intuïtief en gebruiksvriendelijk, wat kan resulteren in een steile leercurve voor nieuwe gebruikers.

* Flexibiliteit in contentmodellering: DatoCMS biedt een zeer flexibel contentmodelleringsysteem waarmee gebruikers complexe contenttypes kunnen maken en relaties tussen verschillende contentitems kunnen definiëren. Dit geeft ontwikkelaars meer vrijheid en controle bij het structureren van content, waardoor ze beter kunnen voldoen aan de specifieke eisen van hun projecten.

* Krachtige integraties: DatoCMS heeft een uitgebreide reeks integraties met populaire tools en frameworks zoals React, Vue.js en GraphQL. Dit maakt het gemakkelijk voor ontwikkelaars om DatoCMS te integreren in hun bestaande ontwikkelingsstack en efficiënt gebruik te maken van moderne frontendtechnologieën.

* Hoogwaardige media-ondersteuning: DatoCMS biedt krachtige media-ondersteuning, waaronder automatische optimalisatie van afbeeldingen en video's, waardoor ontwikkelaars gemakkelijk rijke mediacontent kunnen beheren en leveren zonder zich zorgen te hoeven maken over prestaties of compatibiliteit.

### Installatie
Ik heb de volgende link gebruikt om de basis van mijn project op te zetten: [DatoCMS Blog](https://www.datocms.com/blog/how-to-build-a-svelte-blog-with-a-headless-cms). Na mijn ervaring merkte ik dat het niet heel anders was dan wat ik gewend ben met bijvoorbeeld Prismic.

## Formspree
Voor de contactpagina moest ik een formulier maken zodat er contact opgenomen kan worden met de opdrachtgever. Ik was eerst van plan om dit aan te pakken met een npm-package. Nodemailer is een module voor Node.js-applicaties waarmee je eenvoudig e-mails kunt verzenden. Maar na aanbeveling van een student (S.O. Emona) heb ik toch besloten om gebruik te maken van Formspree. Dit voornamelijk omdat het makkelijker te implementeren was en er een UI achter zit die de opdrachtgever ook kan gebruiken.

### Installatie
Het enige wat ik hoef te doen is de API-link toe te voegen in het form action veld.

```html    
<form action="https://formspree.io/f/xkndgeyj" method="POST">
      <input
        type="text"
        name="name"
        id="full-name"
        placeholder="Naam"
        required
      />
      <input name="subject" placeholder="Onderwerp" required />

      <input type="email" name="email" placeholder="Email@email.com" required />

      <textarea name="message" placeholder="Typ hier uw bericht..." required
      ></textarea>

      <button type="submit">Verstuur bericht</button>
    </form>
```