# Analyseren 🕵🏻

Ontwerp en maak voor een opdrachtgever een interface waar gebruikers blij van worden. Deze leertaak hoort bij sprint 11 "Pleasurable UI". Dit is een leertaak die je in een team uitvoert voor een opdrachtgever. Je leert hoe je met een team een interactieve website kan ontwerpen en maken.

### Planning

Op maandag zijn we begonnen met het analyseren van de leertaak en een planning te maken, ook hebben we een [projectboard](https://github.com/users/lisavanmansom/projects/4/views/1) gemaakt. Verder hebben we ook afspraken gemaakt hoe we te werk gaan.

**Taken week 1:**
Responsive design + fetch
Playlist toevoegen + redesign
Homepage redesign

**Maandag 13.05**
planning + taakvaerdeling

**Dinsdag 14.05**
practicum + fectch klaar

**Woensdag 15.05**
begin homepage

**Donderdag 16.05**
Verder aan persoonlijke taken

**Vrijdag 17.05**
Pull request  + branches - homepage af

### Code conventies

Door code conventies op te stellen zorgen we ervoor dat het document overzichtelijk en geordend is.

#### Inpringen
Bij het inspringen hebben we afgesproken dat we het laten inspringen per element.

```
        <div class="header-allstories">
            <div class="header-title"><h3>All stories</h3>
            <a href="/allstories"><p>Show all stories</p></a></div>

            <form action="/" method="get">

                <% language.forEach(language => { %>
                <button title="language" type="button">
                  <img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>" width="25" height="10"
                  onerror="this.onerror=null;this.src='Placeholder-2.png';" alt="language flag">
                  <%- language.language %>
                </button>
                <% }) %>

            </form>
        </div>
```
#### Comments
We gaan gebruik maken van comments waar het nodig is, bij JS is het een must, en bij CSS gebruiken we het om duidelijk te maken wat de code betekent en wat er wordt aangeroepen.

```
  /* colourpalette */
  /*--------b---w------ */
  --white: #F5FAFF;
  --black: hsla( 0, 0%, 0%,1);
```

#### Annotatie css

Het CSS bestand delen we in door generieke css, de root, en font-face bovenaan in het document te zetten. Daaronder komt specifiekere css, voor de specifiekere css maken we gebruik van css nesting. Omdat nesting niet door elke browser wordt gesupport maken we ook gebruik van generieke css.

##### generieke css

Bovenaan de pagina staat generieke CSS, dit staat zoveel mogelijk als DRY-code

```
* {  margin: 0; padding: 0; box-sizing: border-box; scrollbar-width: none; list-style: none;}
*::-webkit-scrollbar {display: none;}


h1, h2, h3, 
h4, h5, h6 {
  font-family: "poppins";
  font-weight: 200;
  color: var(--white);
}
```

##### nesting css

Voor de specifiekere css maken we gebruik van nesting.

```
.sug-circle {
      width: 580px;
      height: 580px;
      font-size: 0.8em;
      letter-spacing: .2em;
      animation: rotate-center 30s linear infinite both;
      position: absolute;
      z-index: 10;
      text-transform: uppercase;
      pointer-events: none;
       
       svg {
          display: block;
          overflow: visible;
          color: var(--white);
          fill: var(--method-1-l);
          font-family: var(--primary-font);
       }
     }
```

#### Naamgeving

Bij de naamgeving van de bestanden maken we gebruik van onderkast en '-' tussen woorden in.

##### Classnames

Bij classnames maken we gebruiker van een '-' tussen worden en maken we geen gebruik van bovenkast.

```
    <section class="sug-playlist">
```

#### Javascript annotatie

Bij de Javascript hebben we afgesproken dat comments een must is, hierdoor maken we het duidelijk voor elkaar wat er gebeurd bij het stukje code.

### Kampvuursessie 1

**Wat willen jullie opleveren?**

Een goede werkende responsive website met een homepage en een lessons-page met een clientside fetch. Onze focus ligt op enhancen, we willen PE als default zodat de website voor iedereen toegankelijk is.

**Hoe ver zijn jullie?**

Op dit moment hebben we een homepage redesign gemaakt, de lessons-page is grotendeels PE gemaakt, er moeten nog een aantal kleine aanpassingen zodat het PE de default is.

**Wat moet er nog worden gedaan?**

De lessons-page moet nog responsive worden gemaakt en een aantal aanpassingen om het helemaal PE te maken. Aan de homepage gaan we ook nog verder werken.

**Hoe gaat de samenwerking? Wat gaat goed? Wat kan beter?**

De samenwerking gaat tot nu toe goed. We hebben op maandag duidelijk afspraken en code conventies gemaakt waardoor het voor iedereen duidelijk is. Misschien kan de communicatie not wat beter en kunnen we misschien vaker standups doen zodat het duidelijk is waar iedereen mee bezig is.

### Teamcanvas

#### Doel (gezamenlijk  doel)

Een website presenteren die meerdere animaties bevat maar wel PE is.

Responsive design, PE als default in de webpages.

#### Wat vinden wij belangrijk?

Dat we eerlijk zijn over de opdracht en vragen als iets niet lukt.

#### Roles & skills & weaknesses + strengths 

We verdelen de taken aan de begin van de week, hierdoor veranderd de dynamiek in het team en kunnen we beter feedback op elkaar geven. We doen een standup elke maandag, woensdag en vrijdag. We hebben afgesproken dat we taken kunnen verdelen op de maandag tijdens de standup, als het eventueel nodig is kunnen we nader de taken opnieuw verdelen tijdens latere standups.

Ook hebben we allemaal een persoonlijkheidstest gedaan om de strengths en weaknessen te identificeren van elkaar, hierdoor kunnen we beter inschatten wat we van elkaar verwachten en inzien hoe een persoon is. Ook laat het zien dat we te maken hebben met diversiteit en hiermee rekening kunnen houden. 


Sterke punten:

Lisa: Eerlijk, Zelfverzekerd, Vriendelijk, Positief;  
Hadil: Positief, Eerlijk, Behulpzaam, Eerlijk;  
Patrick: Eerlijk en Direct, Behulpzaam, Verantwoordelijk, Flexibel;  
Misah: Eerlijk, respectvol, Creatief, Behulpzaam;
  
Zwakke punten:

Lisa -> Koppig, Snel afgeleid;  
Hadil -> Chaotisch, Snel afgeleid ;  
Patrick -> Koppig, Zelfstandig;  
Misah -> Afgesloten, Afwezig.  

**Doordat we allemaal verschillende sterke en zwakke punten hebben we een aantal vragen beantwoord als voorbereiding van het samenwerken:**

**Welke strenghts in het team helpen om het doel te bereiken?**

Door de diversiteit van elk teamlid, die gaat tot efficiëntie naar analytisch, zorgt iedereens eigen strenght ervoor om het doel te bereiken. Door het te combineren van de values, afspraken en onze strenghts toe te passen in het teamproject zijn wij ervan overtuigd dat wij hierdoor het doel gaan bereiken die wij voor ogen hebben.

**Wat zijn potentiële valkuilen voor het project?**

Doordat we niet echt vaak met elkaar hiervoor omgingen is de kans er dat er een voorval komt waarbij een miscommunicatie is. Om dit te voorkomen hebben we afgesproken dat we via de teams groepchat updates aan elkaar geven. 

# Ontwerpen 🎨

### Sitemap & wireflow

Met het ontwerpen zijn we begonnen met een sitemap/uml-diagram te maken van de pagina's hiermee maken we een duidelijk overzicht van de routes die we willen gebruiken. Vanuit de sitemap hebben we wireframes gemaakt van bepaalde pagina's (playlist, all-playlists, route via nav).

<img width="750" alt="Scherm­afbeelding 2024-05-13 om 12 56 20" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/752781ab-154e-43c1-bf08-78ff80f1a1d9">

# Integreren ✈️

Live zetten
Ik ga mijn website live gezet met behulp van render:

Op de Render website:
* Klik op new +;
* Kies Web Service;
* Build en deploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live;
