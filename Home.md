# the-web-is-for-everyone-interactive-functionality

## Inhoudsopgave:
* 🔍 Analyseren
* 🎨 Ontwerpen
* 🔧 Bouwen
* 🚀 Integreren
* ✅ Testen
* ☑️ Definitions of done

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

Overzichts pagina gemaakt in Figma voor de achtergelaten data.
![Projectboard](https://user-images.githubusercontent.com/112857487/226671535-a25bb7e3-6c18-447a-9e04-71c08556f280.png)

Dialog voor het formulier waarin je de achtergelaten data kan opsturen naar de Rest API.
![image](https://user-images.githubusercontent.com/112857487/230122515-0c8df6f1-a624-45c1-8136-8cf0dafeb767.png)


Nieuwe schets voor het "Toolboard" voor de toegankelijkheids tool van Vervoerregio Amsterdam.
![Instrumentarium](https://user-images.githubusercontent.com/112857487/226671522-2aab6d33-679d-4eb1-a82b-6a99f2d4e4a7.png)

Voor het formulier waarbij je een website url kan toevoegen tussen de lijst van websites die je kan testen op toegankelijkheid heb ik een wireflow gemaakt in Figma.
![Wireframe](https://user-images.githubusercontent.com/112857487/226671458-fa3975bc-c486-45de-9137-9de3bfded0c8.png)

Alle designs uit Figma:

![image](https://user-images.githubusercontent.com/112857487/230122945-f7cdba9a-6373-464b-ada9-739390bf72cf.png)



## 🔧 Bouwen
Om goed de Progressive Enchancement toe te passen heb ik besloten om opnieuw te beginnen met mijn code. Ik ben in de bouwfase begonnen met het maken van een lege html pagina met daarop een werkend formulier.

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

Hieronder zie je een screenshot van hoe mijn website er nu uitziet zonder styling.

![image](https://user-images.githubusercontent.com/112857487/228498901-b99aa7ac-62e4-416c-aa8d-ca193a75ce23.png)


## 🚀 Integreren


## ✅ Testen


## ☑️ Definitions of done
Deze opdracht is done als:

[] Je hebt interactieve functionaliteit ontworpen en gemaakt met Node, Express en EJS en een REST API en client-side JS, CSS en HTML

[] Jouw gebruikers kunnen iets achterlaten op jouw website (user generated content)

[] Je website is online gepubliceerd

[] Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de Wiki

[] Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki

[] Je hebt comments in je Node-code waarmee de server-side code is uitgelegd

[] Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast
