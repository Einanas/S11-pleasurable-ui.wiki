# Analyse
Het idee eerst was dat we samen zouden werken aan een pagina, maar uiteindelijk hebben we besloten dat iedereen zijn eigen weg gaat




# week 1 

## Schetsen
Deze week hebben we besproken wat we hebben, wat we nog nodig hebben, wat we willen doen en wat we willen bereiken. We hebben een UML Diagram gemaakt die ik verder heb getekend:
![IMG_20240517_093648_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/131dd710-1896-4c82-9cb5-18640fb626bc)
Daarna heb ik samen met mijn team overlegd en besproken dat iedereen schetsen gaat maken. Dit zijn mijn oriëntatieschetsen:
![IMG_20240517_093706_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/00b7794c-435a-47bb-906c-f35056b35584)
![IMG_20240517_094416_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/14d62fb7-2e80-40da-a6f6-36dbed9a57e3)
![IMG_20240517_093730_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/547f1b71-85e3-447f-bf38-9e0c242e8187)
![IMG_20240517_093742_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/0f347478-c82b-4f55-aafc-6124e64d8018)
![IMG_20240517_093805_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/3e90ca33-a767-4bfc-8c39-39006798c6d8)
![IMG_20240517_093754_hdr~2](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/29668aa9-aeb5-4c0e-9bf9-9a244aadbebe)

Deze week hebben we veel gepraat over designs en over hoe we het willen aanpakken. Intussen tijds hebben we geleerd voor het eerst over Pullen, Mergen en Feature Branch creëren. MIjn eerste feature Branch was de `server.js`. Ik heb de oude code weggegooid en alleen laten staan wat iedereen nodig heeft.


# week 2 
Deze week zijn de taken verdeelt. Iedereen kiest een website waar je mee wilt werken. Ik wilde eerst met favorieten pagina werken maar ben uiteindelijk verder gegaan met uitleningen pagina. Ik was er aan het einde niet tevreden ermee want ik had er geen inspiratie voor maar ben er uiteindelijk er toch verder mee gegaan. Dit is hoe het op het laatst eruit zag:
![image](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/f6285187-5fa3-49e2-8128-3df695a568f8)
## Bouwen
Ik begon simpel en gebruikte alleen wat ik echt nodig had: 
[Hier is de link naar de rest van mijn HTML](https://github.com/Akikosophia/pleasurable-ui/blob/845eb73046a86f3fde7c26c2fad4a10e95f8f7b8/views/uitleningen.ejs#L17-L53)
```html
    <section class="">
        <article>
            <img src="https://fdnd-agency.directus.app/assets/<%= items.afbeelding %>" alt="<% items.title %> cover" height="200" width="150">
            <h2><%= items.title %> </h2>
            <p><%= items.auteur %></p>
            <p>datum inleveren:</p>
            <p>nog <date>3 dagen</date> om in te leveren</p>
        </article>
    </section>
```
Ik had ook op die html pagina gewerkt aan css in een `<style>` attribuut omdat ik bij het mergen niet wilde knoeien met de main als de rest ook ging mergen.

IK had in het begin veel problemen met error maar dat heb ik uiteindelijk kunnen wegwerken. Die fout lag aan mij omdat ik aan het begin van de Sprint bij het maken van de eerste Feature Branch vergeten was een Node `helpers` toe te voegen, elke site (volgens onze UML Diagram) een GET te schrijven met de benodigde data. 


# week 3 UI aangemaakt

## Bouwen 🛠️ 👩‍💻 
Deze week heb ik wat layout aanpassing gedaan van Uitleningen pagina omdat ik er toch niet tevreden was met wat ik vorige week had maar dat is eindelijk gelukt. Wat er bij is gekomen is een oude navigatie bar en ook heb ik 2 pleasurable UI gemaakt. De eerste is dat de content op het kaartje van links komt sliden. en als je met je muis erover heen gaat, dan draait mijn kaartje van links en naar rechts en dan uiteindelijk een draai maakt bij het springen in de lucht. Helaas kan ik geen video maken en alleen maar laten zien wat de zero state is:
Dit is mobile versie:
![image](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/4c4eaab3-10fe-47e1-b7a5-6dd9c24c2ec7)
Dit is Desktop versie:
![image](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/150c366e-5095-4ede-9bd3-698c1f19befb)

Bij de HTML heb ik weer kleine aanpassingen gebracht en de code korter en simpeler geschreven:
```html
<%- include('partials/head')%>
    <section class="">
        <article>
            <img aria-label="parcour" src="https://fdnd-agency.directus.app/assets/<%= items.afbeelding %>" alt="<% items.title %> cover" height="200" width="150">
            <h2><%= items.title %> </h2>
            <p class="auteur"><%= items.auteur %></p>
            <p class="tijd">datum inleveren: u heeft nog <date class="date">3 dagen</date> om in te leveren</p>
        </article>
     </section>
```

De reden dat ik `<date>` heb staan bij 3 dagen is omdat ik wilde uitproberen met JavaScript Enhancement om een tijdafloop te zetten met hoeveel dagen je nog overhebt om een je product in te leveren. Maar het ging moeilijk, ik heb wat codes uitgeprobeerd maar het ging uiteindelijk niet goed en ik wilde niet lang bij 1 probleem blijven.

Ik heb wat [keyframes](https://github.com/Akikosophia/pleasurable-ui/blob/8b94a6bdcad60ed14f2aaa7f5617d54d4a61b3c8/views/uitleningen.ejs#L141-L177) toegepast voor de img om het pleasureable te maken, en een beetje bij het inladen van de pagina voor de rest:
```css
        /* UI thingyyy */
       
        article {
            animation: slide-in-left 0.4s ease-out forwards;
        }
        h2 {
            animation-delay: 1s;
            animation: slide-in-left 0.9s ease-out forwards;
        }
        .auteur {
            animation: slide-in-left 0.8s ease-out forwards;
        }
        .tijd {
            animation: slide-in-left 0.7s ease-out forwards;
        }
        img {
	        animation: slide-in-left 0.6s ease-out forwards;     
        }
        /* Elke +1 op img komt met een delay van X seconde */
        @keyframes slide-in-left {
          0% {
                    transform: translateX(-1000px);
                opacity: 0;
          }
          100% {
                    transform: translateX(0);
                    opacity: 1;
          }
        }
```


# Testen
Bij het testen heb ik een zeer positieve resultaat bij Lighthouse Test:
![image](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/a434c701-0248-4a5f-b270-8cee0ee44f50)
![image](https://github.com/Einanas/S11-pleasurable-ui/assets/144671961/5e75819e-e924-45cc-a220-634099aa7039)
Het enige wat ik dus moet toevoegen/aanpassen is dat ik de suggesties moet aanpassen omdat er een `<ul>`, `<ol>` of `<menu>` ontbreekt rondom een aantal `<li>` attributen in de navigatie html.










