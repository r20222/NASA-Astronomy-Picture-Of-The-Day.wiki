### NASA API

Op de website van [NASA](https://api.nasa.gov/) kan je gebruik maken vaan meerdere API's om een leuk project van te maken. Wel moet je eerst een API Key aanvragen. Dat kan gewoon op de website, waarna je de key opgestuurd krijgt per email. Voor dit project heb ik gebruik gemaakt van de APOD API.

### API bekijken

Om de API te bekijken moest ik in de url de key toevoegen. De API key is geheim en heb ik daarom in het dotenv bestand gezet. Om de API te bezoeken ziet die er als volgt uit: `https://api.nasa.gov/planetary/apod?api_key=${process.env.APOD}`. Met `${process.env.APOD} haalt die de key op uit het dotenv bestand. Nadat ik de routes had aangemaakt met express en de data uit de API had gefetcht kon ik de informatie uit de API in het EJS bestand weergeven.

### Datum Picker

In de API is er voor elke dag een nieuwe foto met een beschrijving. Ik wilde graag een datum-picker toevoegen waarmee je ook een andere dag kan bekijken. 

In het EJS bestand heb ik de volgende code gemaakt: 

```EJS
<form action="/day.ejs" method="get">
    <label for="day"></label>
    <input type="date" 
    id="day" 
    name="day"
    value="<%= apodData.date %>"
       min="2015-01-01" 
       max="<%= today.toISOString().split('T')[0] %>">
    <input type="submit" value="CHOOSE DAY 🚀">
  </form>
```

Met `value="<%= apodData.date %>"` haal je datum op die in de op dat moment gekoppelde api staat.

Bekijk de volgende code om te bekijken hoe dat werkt:

```JS
app.get('/day.ejs', (request, response) => {
  // haal aangegeven dag op
  const chosenDay = request.query.day

  const messagesUrl = `https://retoolapi.dev/kaI0zp/data`
  const apodUrl = `https://api.nasa.gov/planetary/apod?api_key=${process.env.APOD}&date=${chosenDay}`


  Promise.all([fetchJson(messagesUrl), fetchJson(apodUrl)])
  .then(([messages, apodData]) => {
    response.render('day', {messages: messages, apodData: apodData, chosenDay: chosenDay})
  })
 
})
```

Als je datum hebt gekozen met de datum picker komt die datum automatisch in de url te staan. Daardoor kan je die datum ophalen met `const chosenDay = request.query.day`. Als je dit gedaan hebt kan je daarna de API url aanpassen door de uitgekozen datum erbij te voegen om de specifieke data van die dag te laden ` const apodUrl = `https://api.nasa.gov/planetary/apod?api_key=${process.env.APOD}&date=${chosenDay}`.