API integration v.5 RAPPORT


Jag har skapat en app men fyra olika activites. De består av en login-sida, profil-sida, dashboard och game API sida. Appen följer en enkel navigationsstruktur där man först loggar in och kommer till dashboarden. Därifrån kan man gå vidare till profilsidan för att uppdatera sin profil eller till API-sidan för att hämta ett random spel. Backstacken är implementerad så att man med bakåtknappen rör sig stegvis bakåt. Det finns också en logout-funktion som rensar stacken och tar användaren tillbaka till startsidan.

Jag har implementerat API:et “RAWG”. Jag använder deras endpoint “/games” som ger tillgång till en stor databas av spel. Jag gör ett API-anrop med hjälp av “Volley”, gör responset till ett JSON-objekt och sedan hämtar ut värdena jag vill använda i min app.


För att rendera ut bilden från API:et har jag använt mig av ett externt dependecy som heter “Glide”. Den tar url:en från bilden och laddar in den i appen.

Jag har även hanterat landscape mode i alla activites så det ser bra ut när man använder telefonen i sid-läge. 



