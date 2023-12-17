<img width="850" alt="developmentlifecycle-sover-sprint-5-versie2" src="https://github.com/driezie/fix-the-flow-interactive-website/assets/80174866/a4bf9dc8-93ca-4d6e-8e6c-a3425f96b55b">


# Development Lifecycle

### Intro
Als eerste ben ik gaan kijken welke pagina's ik wil bezoeken als klant. Ik wil ook er voor zorgen dat je een dropdown menu krijgt omdat het best veel links zijn over hetzelfde onderwerp. Hiervoor wil ik javascript gebruiken om dit uiteindelijk te kunnen maken. Dit hoort bij een van mijn user stories:
> "Als gebruiker wil ik kunnen navigeren op mijn telefoon door de pagina via een menu optie."

# Ontwerpen

### Wireflow & Breakdownschets
Ik heb voor de deeltaak en deze opdracht voor dit projectgever een wireflow gemaakt voor het bedrijf van [Funda](https://www.funda.nl/). Ik heb de mobile versies van de pagina gemaaakt (ik ben uiteindelijk vergeten een schets te maken voor de laptop versie). 

Ik heb meeste gebruik gemaakt van mijn oudere schetsen die ik voor [Funda](https://www.funda.nl/) heb gemaakt.

Voor meer informatie over de wireflow kan je vinden in ['Deeltaak wireflow'](https://github.com/driezie/fix-the-flow-wireflow/wiki/Deeltaak-wireflow).

# Bouwen

### Opzet
Voor de opzet gebruikte ik een groot deel van mijn oude project van [Sprint 4 | Look and Feel Corporate Identity](https://github.com/driezie/look-and-feel-corporate-identity) Gebruikt. Hier heb ik door middel van `<header/>`, `<main/>` & `<footer/>` de structuur gemaakt van de pagina. Bij dit project ben ik verder gegaan door eerst de mobiele uitbereiding te maken en daarna voor grotere schermen.


<img width="650" alt="section-devide-cover-sprint-5" src="https://github.com/driezie/fix-the-flow-interactive-website/assets/80174866/d335fc98-02f1-460b-9cf1-658fd0781896">


### Navigatie
Ik heb voor mijn menu op mobiel een hamburger menu gemaakt. Deze opent een menu die hele overlay van de scherm inneemt. Hier in krijg je verschillende dropdown menu's waarin je kan navigeren. Ik heb speciaal gekozen dat als je 1 dropdown opent, de andere dropdowns dicht gaan via mijn JavaScript script. Anders kan het zijn dat je veel te veel links hebt om door te kijken. Dit is goed kwa accessibility maar ook voor een algemeen iemand die even snel een link moet zoeken en dus niet alles hoeft door te lezen.

<img width="413" alt="image" src="https://github.com/driezie/fix-the-flow-interactive-website/assets/80174866/166dfaec-c3cb-450f-8528-296c946a7fc4">


# Filteren & Sorteren Pop-up
Voor het filteren van huizen & groepen wil ik een popup methode maken. Deze zal ongeveer hetzelfde eruit zien als een hamburger menu maar helemaal omgebouwd zodat het er goed uit ziet voor een filter en sorteer menu.

<img width="182" alt="image" src="https://github.com/driezie/fix-the-flow-interactive-website/assets/80174866/e06b3a5e-0db8-46c5-abe6-8feae83bb7ec">


Als ik op opslaan druk zullen alle filter opdrachten worden opgeslagen en zal de lijst aangepast worden door middel van de informatie die ik heb doorgegeven in de popup. Deze popup werkt hetzelfde voor een grotere scherm maar zal niet het hele scherm innemen maar een klein deel.

# Mediaquery
Als laaste wil ik nog flink wat aanpassingen doen aan de @media. Dit ziet er allemaal nog heel ongeorganiseerd uit en dit wil ik een stuk verbeteren. Alleen heb ik nu meer code nodig voor het maken en het fixen van de hamburger menu en filter/sorteer menu.

# Integreren
Ik heb mijn code in de repository op GitHub gezet. Ook staat de pagina live zodat iedereen deze kan bekijken.

[klik hier om naar de live url te gaan](https://driezie.github.io/fix-the-flow-interactive-website/)

# Codevoorbeelden
Bij de dropdown menu's heb ik een speciale manier gevonden hoe ik de dropdown wil laten werken. Ik heb speciaal gekozen om door middel van 1 dropdown open te hebben een goede functie te laten werken. Hier is een codevoorbeeld over mijn dropdown

```js
// Pakt alle dropdown buttons en voegt een event listener toe
const dropdownButtons = document.querySelectorAll(".dropdown-button");

// Hide all dropdowns initially
const hideAllDropdowns = () => {
    const dropdowns = document.querySelectorAll(".dropdown");
    // Verstopt alle dropdowns door middel van de "hidden" class
    dropdowns.forEach((dropdown) => dropdown.classList.add("hidden"));
    dropdownButtons.forEach((button) => {
        // Verwijdert de "active" class van alle dropdown buttons
        button.classList.remove("active");
        button.setAttribute("aria-expanded", "false");
        // verwijderd alle stylings van de svg voor rotatie
        const img = button.querySelector("img");
        img.classList.remove("rotate");
    });
};

// Verstopt alle dropdowns
hideAllDropdowns();

// Voegt een event listener toe aan alle dropdown buttons
// Dit betekent als je op een dropdown drukt dat eerst alle dropdowns worden verstopt en de dropdown die je hebt aangeklikt wordt geopend
dropdownButtons.forEach((button) => {
    button.addEventListener("click", (event) => {
        event.stopPropagation();
        const target = button.getAttribute("data-target");
        const isAlreadyOpen = !document.querySelector(target).classList.contains("hidden");
        // Gebruikt de vorige functie om vervolgens maar 1 dropdown open te hebben
        hideAllDropdowns();
        if (!isAlreadyOpen) {
            // geeft alle styling toe aan de geopende knop en dropdown en laat de svg roteren
            document.querySelector(target).classList.toggle("hidden");
            // voegt de "active" class van de gekozen dropdown toe
            button.classList.add("active");
            button.setAttribute("aria-expanded", "true");
            // voegt de rotate class toe aan de svg
            const img = button.querySelector("img");
            img.classList.toggle("rotate");

        }
    });
});


// resets the dropdown als je opnieuw menu opened
const menuOverlay = document.querySelector('#menu-overlay');
function toggleMenu() {
    menuOverlay.classList.toggle('hidden'); 
    hideAllDropdowns();
    document.querySelector('main').classList.toggle('hidden');
    document.querySelector('footer').classList.toggle('hidden');
}
```

# Feedback gekregen en verwerkt
Ik heb een aantal feedback opties gekregen van mijn opdrachtgever en een maar medestudenten, deze issues zal ik op de nieuwe pagina verbeteren zodat ik deze issues kan afronden en afsluiten.

# Testen

(gemaakt door [@WesleySchorel](https://github.com/WesleySchorel) 

### Wat heb je getest?
Ik heb de pagina en de navigatie van de Funda website getest. Ik ging kijken of ik snapte hoe ik mijn toekomstige droomhuizen kon delen met mijn partner.

### Hoe heb je het getest?
Ik heb gekeken naar wat er zichtbaar was op alle pagina's en heb een voor mij een logische route gevolgd. Ik heb gekeken of ik de knoppen begreep en of mijn taak zonder hulp van de developer voltooid kon worden.

### Wat kwam er uit de test?
Uit de test kwam dat de groep pagina niet heel duidelijk was dat het de groep pagina was. Ook dacht hij dat bij de test je 1 huis kon delen en dus niet de hele groep met de persoon.

> Senario 1 

**Taak:** Bekijk je lijst die je hebt gedeeld met lijst naam: "Toekomstige Droomhuizen" en je wilt de gehele lijst delen met je partner (Jelte).

**Senario:** ik (Lisanne) wil de lijst zien waar je je bewaarde huizen op slaat. Zoek hoe je naar deze pagina komt om uiteindelijk je lijst te kunnen delen en druk op de knop om de lijst te delen.

***

(gemaakt door [@](https://github.com/) 

### Wat heb je getest?
Ik moest van de taak de lijst delen voor mijn partner voor de lijst Toekomstige Droomhuizen

### Hoe heb je het getest?
Ik heb op de "Toekomstige Huizen" pagina gedrukt d

### Wat kwam er uit de test?
Dat ik uiteindelijk wel naar de deelknop kwam maar het was niet heel duidelijk waar de knop stond. Het zou ook wel fijn zijn om een deel knop te hebben in de groepen lijst zelf.

> Senario 1 

**Taak:** Bekijk je lijst die je hebt gedeeld met lijst naam: "Toekomstige Droomhuizen" en je wilt de gehele lijst delen met je partner (Jelte).

**Senario:** ik (Lisanne) wil de lijst zien waar je je bewaarde huizen op slaat. Zoek hoe je naar deze pagina komt om uiteindelijk je lijst te kunnen delen en druk op de knop om de lijst te delen.


