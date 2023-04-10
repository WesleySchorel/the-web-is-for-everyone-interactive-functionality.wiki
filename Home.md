# the-web-is-for-everyone-interactive-functionality

## Inhoudsopgave:
* [🔍 Analyseren](https://github.com/WesleySchorel/the-web-is-for-everyone-interactive-functionality/wiki#-analyseren)
* [🎨 Ontwerpen](https://github.com/WesleySchorel/the-web-is-for-everyone-interactive-functionality/wiki#-ontwerpen)
* [🔧 Bouwen](https://github.com/WesleySchorel/the-web-is-for-everyone-interactive-functionality/wiki#-bouwen)
* [🚀 Integreren](https://github.com/WesleySchorel/the-web-is-for-everyone-interactive-functionality/wiki#-integreren)
* [✅ Testen](https://github.com/WesleySchorel/the-web-is-for-everyone-interactive-functionality/wiki#-testen)
* [☑️ Definitions of done](https://github.com/WesleySchorel/the-web-is-for-everyone-interactive-functionality/wiki#%EF%B8%8F-definitions-of-done)

## 🔍 Analyseren
Toen ik aan deze leertaak begon werd het duidelijk dat de focus van deze sprint ligt op Progressive Enhancement, toegankelijkheid en testresultaten gebruiken voor het verbeteren van een ontwerp.

Ik heb in de analyse fase onderzocht hoe ik toegankelijke webformulieren kan maken. 
Deze sprint staat het teken van Progressive Enhancement, dus ik heb voordat ik begon gekeken hoe ik dit het beste kon toepassen. Ik besloot eerst te beginnen met html en hier alles in werkend te maken en daarna ben ik begonnen met de styling zodat als de css weg zou vallen mijn website volledig zou werken. Ik ben geweest naar de Deep Dive Donderdag over Progressive Enhancement om hier meer over te leren en een voorbeeld van Krijn te zien. Daarnaast heb ik alle workshops over Progresive Enchancement gevolgd.

Ik heb voordat ik ben gestart met de leertaak, de instructions eerst helemaal gelezen. En daarna de gedragscriteria en de definitions of done doorgenomen.

## 🎨 Ontwerpen
### Progressive Enhancement
Ik heb mijn website in verschillende lagen geschetst. Ik heb een schets gemaakt voor Progressive Enchancement, ik heb dit gedaan door een pagina te schetsen met een form zonder styling.

Je vind hieronder een schets voor de eerste laag:

![image](https://user-images.githubusercontent.com/112857487/230116796-1e7f17f8-312a-4523-8138-ccbfcae2027e.png)

### Nieuw Design
Ik heb op papier even snel een schets gemaakt waarop je het idee van het nieuwe design kan zien.

Het formulier met styling. Een dialog venster met styling.

![image](https://user-images.githubusercontent.com/112857487/230121431-bbf3e77a-2686-4c78-9d52-a6e27015be03.png)

Overzichts pagina om de gegevens op te halen die je in het formulier achterlaat.

![image](https://user-images.githubusercontent.com/112857487/230119441-1528be06-4012-4dc0-8edd-9400c529d2f7.png)

Op basis van de schets die ik op papier heb gemaakt ben ik het ontwerp van het vernieuwde design gaa maken in Figma.

### Figma designs
Ik heb een design voor een overzichts pagina voor het achterlaten van data in Figma. Ik heb dit design aan Sasha en Tom laten zien en besproken hoe ik het voor mij zag. Sasha heeft hier uiteindelijk inspiratie uitgehaald en zo streven we met zijn alle naar een toegankelijk design.
![Projectboard](https://user-images.githubusercontent.com/112857487/226671535-a25bb7e3-6c18-447a-9e04-71c08556f280.png)

Dialog voor het formulier waarin je de achtergelaten data kan opsturen naar de Rest API.
![image](https://user-images.githubusercontent.com/112857487/230122515-0c8df6f1-a624-45c1-8136-8cf0dafeb767.png)


Nieuwe schets voor het "Toolboard" voor de toegankelijkheids tool van Vervoerregio Amsterdam.
![Instrumentarium](https://user-images.githubusercontent.com/112857487/226671522-2aab6d33-679d-4eb1-a82b-6a99f2d4e4a7.png)

Voor het formulier waarbij je een website url kan toevoegen tussen de lijst van websites die je kan testen op toegankelijkheid heb ik een wireflow gemaakt in Figma.
![Wireframe](https://user-images.githubusercontent.com/112857487/226671458-fa3975bc-c486-45de-9137-9de3bfded0c8.png)

Alle designs uit Figma:

![image](https://user-images.githubusercontent.com/112857487/230122945-f7cdba9a-6373-464b-ada9-739390bf72cf.png)

### Design review Presentatie
Ik heb mijn designs gepresenteerd om zo ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden
![image](https://user-images.githubusercontent.com/112857487/230359207-9e1ad250-9e3c-445c-bfc0-5d0f30ca2704.png)


## 🔧 Bouwen
Om goed de Progressive Enchancement toe te passen heb ik besloten om opnieuw te beginnen met mijn code. Ik ben in de bouwfase begonnen met het maken van een lege html pagina met daarop een werkend formulier.  Een knelpunt die ik tegen gekomen was, was dat het posten niet in 1 keer lukte, maar na wat hulp heb ik het werkend gekregen.

```js
      <form action="/projectboard" method="post">
        <h2>Website toevoegen.</h2>
        <label>
          Selecteer Partner*
          <select required name="websiteId" id="websiteId" value="<%= locals.values?.websiteId ?? '' %>">
            <% websitesData.forEach(website=> { %>
              <option value="<%= website.id %>">
                <%= website.titel %>
              </option>
              <% }) %>
          </select>
        </label>
        <label>
          Website URL*
          <input required type="url" name="url" id="url" value="<%= locals.values?.url ?? '' %>">
        </label>

        <button type="submit">Toevoegen</button>
      </form>
```

Hieronder zie je een screenshot van hoe mijn website er nu uitziet zonder styling, de core functionality van mijn website in HTML.

![image](https://user-images.githubusercontent.com/112857487/228498901-b99aa7ac-62e4-416c-aa8d-ca193a75ce23.png)

Ik heb op mijn website met behulp van formulieren en NodeJS, het server-side afhandelen van het posten van data gemaakt. Hieronder zie je de code die hier voor zorgt.

```js
app.post('/projectboard', (request, response) => {
  console.log(request.body)
  postJson(`${url}/urls`, request.body).then((data) => {
    let newURL = { ...request.body }

    if (data.success) {
      response.redirect('/?urlPosted=true')
    } else {
      const errorMessage = data.message
      const newData = { error: errorMessage, values: newURL }

      response.redirect('/projectboard')
    }
  })
})
```

Daarna heb ik CSS toegevoegd voor feedback voor de gebruiker en om de huisstijl toe te passen. Ik heb hiervoor gekeken naar de schetsen en designs die ik had gemaakt en deze werkend gemaakt met CSS.

```css
form {
  display: flex;
  flex-direction: column;
  width: 100%;
  padding: 1rem;
}

form h2 {
  color: #000;
  font-weight: 600;
  font-size: 2rem;
  display: flex;
  flex-direction: column;
  margin: 0.3rem;
}

form label {
  color: #000;
  font-weight: 600;
  font-size: 1rem;
  display: flex;
  flex-direction: column;
  margin: 0.5rem;
}

form input {
  background-color: lightgray;
  border-radius: 12px;
  padding: 1rem;
}

input textarea {
  width: 100%;
  resize: none;
}

select {
  background-color: lightgray;
  border-radius: 12px;
  padding: 1rem;
}

details {
  width: 300px;
  background: #f2f2f2;
  padding: 10px;
  font-family: sans-serif;
}
details summary {
  font-weight: bold;
}
details summary::-webkit-details-marker {
  display: none;
}
details p {
  margin: 0;
  padding-left: 10px;
}
```

Hieronder vind je screenshots hoe mijn formulier eruit ziet met styling.

![image](https://user-images.githubusercontent.com/112857487/230127648-36904bca-1234-455b-b092-1915440e8748.png)


Ik heb geprobeert serverside Javascript toe tevoegen om de user expierience te verbeteren, maar dit was nog niet helemaal gelukt. Na een artikel hierover gelezen te hebben is het gelukt. 

Ik heb serverside JavaScript en CSS gebruikt om de User Experience te verbeteren. 
Voegt een rode rand toe en geeft een tekst met feedback voor de gebruiker.
```js
 const url = document.getElementById("url");

 url.addEventListener("input", (event) => {
   if (url.validity.typeMismatch) {
     url.setCustomValidity("Voeg een geldige link toe!");
   } else {
     url.setCustomValidity("");
   }
 });
```

```css

input:invalid {
  border: 2px solid red;
}

input:valid {
  border: 3px solid black;
}
```

## 🚀 Integreren
In de intergratie fase heb ik de Toolgankelijk Tool the-web-is-for-everyone-interactive-functionality (de website) voor Vervoerregio Amsterdam naar Github gepusht. Via cyclic.sh heb ik deze repo geselecteerd om zo mijn website via cyclic.sh online te zetten.

Ik liep hier wel tegen een probleem aan dat cyclic.sh maar 3 projecten ondersteund voor gratis hosting. Door de vorige 3 websites ben ik door mijn limiet heen en moest ik een andere optie hebben. Voor nu heb ik nog geen alternatief en heb ik de hosting van server side rendering overgezet naar dit project.

De link die cyclic genereerde was: [dull-red-frog-garb.cyclic.app/](https://dull-red-frog-garb.cyclic.app/)

## ✅ Testen
### Oude aparaten
Om er voor te zorgen dat de functionaliteit van mijn website voor iedereen toegankelijk is heb ik mijn website getest op verschillende browwsers en devices. 
Ik heb mijn website getest op deze devices:
* HP Laptop 16.1 Inch
* Asus laptop 14 Inch
* Macbook 15 Inch
* Een Amazon Kindle
* Een LG Nexus
* Een Ipad 1
* Samsung Tablet Tab A

Bij sommige aparaten merkte je weinig verschil als bij mijn eigen laptop. De Macbook en HP laptop kwamen vrijwel helemaal overeen met mijn eigen laptop, op de macbook was de scrolbar wat dunner dan op de windows laptops, maar dit maakte niet uit voor het design.

Ik merkte vooral dat de oudere aparaten er moeite mee kregen. Ik begon met het testen op een Samsung Galaxy S7 (2016), hier werkte alles prima op. Ik kwam geen problemen tegen. Ook merkte ik geen verschil op de LG Nexus. Op de Ipad 1 begonnen er meerdere problemen op te treden verschillende onderdelen uit de css wouden niet laden en de hex colour die ik gebruikte in mijn nav kon hij niet vinden. Door buttons op mijn website kon je nog wel blijven navigeren. 

Ik teste mijn website ook op de experimentele browser op de Kindle. Echter kreeg ik mijn website en de website van mede studenten niet aan de praat. 

Hieronder een paar fotos van de aparaten die ik getest heb.
![WhatsApp Image 2023-04-05 at 17 55 35 (2)](https://user-images.githubusercontent.com/112857487/230142937-806b51b9-c781-4064-acbd-0cd34372a161.jpeg)
![WhatsApp Image 2023-04-05 at 17 55 35 (1)](https://user-images.githubusercontent.com/112857487/230142940-499bda27-fc41-413d-ae2a-9c69fc4fb02c.jpeg)

Ik heb mijn website getest op deze browsers:
* Microsoft Edge
* Chrome
* Safari
* Kiwi
* Samsung Internet

De verschillen in de browsers op de computer waren niet erg groot. De opmaak van de formulieren zagen er vrijwel hetzelfde uit, maar voor de browsers op mobiel was het anders. Samsung Internet had een custom select styling. De website werkte wel.

Ik heb uiteindelijk al mijn bevindingen gepresenteerd voor mijn squad.
![MicrosoftTeams-image (10)](https://user-images.githubusercontent.com/112857487/230368187-cf276c65-2a2c-4aa0-8e75-961f96eae3bc.png)


### Toegankelijkheids test
Ik heb de website ook getest met Lighthouse en handmatig getest en er kwam een 95 score uit. Ik kan dus nog een paar dingen veranderen voor optimale toegankelijkheid. Ik zou de contrast nog moeten aanpassen hiervoor.
![image](https://user-images.githubusercontent.com/112857487/230177361-397f3a56-4130-4da6-a1ce-69abff81c939.png)
![image](https://user-images.githubusercontent.com/112857487/230177747-eda4c179-5e7c-4f39-baf7-e05ce26fddde.png)


### Retrospect
Ik heb de website tijdens de retrospect in week 3 van sprint 9 laten zien aan mijn studiegenoten en aan mijn opdrachtgever. Ik heb feedback ontvangen en ik ga deze feedback zetten in mijn issues zodat ik hier later mee verder kan. 
![image](https://user-images.githubusercontent.com/112857487/230375280-2f4e57eb-b7cf-4c85-9875-262627467a88.png)

## ☑️ Definitions of done
Deze opdracht is done als:

[✔️] Je hebt interactieve functionaliteit ontworpen en gemaakt met Node, Express en EJS en een REST API en client-side JS, CSS en HTML

[✔️] Jouw gebruikers kunnen iets achterlaten op jouw website (user generated content)

[✔️] Je website is online gepubliceerd

[✔️] Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de Wiki

[✔️] Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki

[✔️] Je hebt comments in je Node-code waarmee de server-side code is uitgelegd

[✔️] Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast
