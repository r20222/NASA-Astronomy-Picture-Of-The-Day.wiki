Ik ben erachter gekomen dat je berichten kan stylen in het formulier door gewoon zoiets simpels als `<h1 style="background-color:DodgerBlue;">Hello World</h1>` toe te voegen in het bericht. Dit word Cross Site Scripting genoemd. Ik heb er op wikipedia over gelezen en op deze manier kunnen er ook vervelende dingen naar je website worden upgeload. Daarom is het belangrijk om hiervoor beveiliging toe te voegen.

Met de volgende npm package kan je XSS voorkomen:
[express-xss-sanitizer](https://www.npmjs.com/package/express-xss-sanitizer)