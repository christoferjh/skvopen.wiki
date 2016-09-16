Komma igång:

* Installera node 6.5.0 från www.nodejs.org
* Klona repositoryt och gå in med kommandotolken i roten
* Installera alla beroenden med npm install (läsas automatiskt från package.json)

---
Varje gång som man gör git pull, kom ihåg att också köra npm install för att vara säker på att alla beroenden är rätt

---
För att köra tester med karma, skriv npm run test start

---

Vad som ingår
* Bower: Används för att hantera resurser såsom angular
* Express: webserver
* Mongo: databas
* Mongoos: databasmappning
* Karma: testrunner
* Angular2: webramverk

---
För att beräkna ut din skatt: 
HTTP-GET
localhost:23000/skv-api/{INKOMST},{KOMMUN},{FÖRSAMLING}
alternativ
localhost:23000/skv-api/{INKOMST},{KOMMUN}

Så om du tjänar 35000, bor i Nacka och är i församlingen Boo så blir URL:en
localhost:23000/skv-api/35000,NACKA,BOO

Detta kommer att returna ett JSON-objekt{grundavdrag: X , "tot"; X, "statlig": X, "totManad": X}

>http://skv-dev.chjh.eu/010/skv-api/monad/21000/NACKA  
>http://skv-dev.chjh.eu/010/skv-api/ar/252000/NACKA  
ger    {"jobbskatteavdrag":10158,"grundavdrag":22688,"landstingsskatt":27700,"kommunskatt":42720,"tot":60262,"statlig":0,"totManad":5021}


---
localhost:23000/livskvalitet returnar ett flertal JSON objekt. Ett exempel är :

{"nuvarandeskatt":{"jobbskatteavdrag":12998,"grundavdrag":12979,"landstingsskatt":44094,"kommunskatt":68003,"totkommunskatt":55005,"tot":99099,"statlig":0,"totManad":8258},"flyttskatt":{"jobbskatteavdrag":14059,"grundavdrag":12979,"landstingsskatt":44094,"kommunskatt":73551,"totkommunskatt":59492,"tot":103586,"statlig":0,"totManad":8632},"diff_totManad":{"omvandlat":"true","kr":374,"antalvaror":{"hamburgare":{"vara":{"pris":54,"namn":"Hamburgare","namnPlural":"Hamburgare"},"antal":6,"kostnad":324},"sodaburk":{"vara":{"pris":10,"namn":"Läskburk","namnPlural":"Läskburkar"},"antal":5,"kostnad":50},"descr":" 6 Hamburgare, 5 Läskburkar,"}},"diff_Kommunalskatt":{"omvandlat":"true","kr":373.9166666666667,"antalvaror":{"hamburgare":{"vara":{"pris":54,"namn":"Hamburgare","namnPlural":"Hamburgare"},"antal":6,"kostnad":324},"sodaburk":{"vara":{"pris":10,"namn":"Läskburk","namnPlural":"Läskburkar"},"antal":4,"kostnad":40},"godisnapp":{"vara":{"pris":1,"namn":"Godisnapp","namnPlural":"Godisnappar"},"antal":9,"kostnad":9},"descr":" 6 Hamburgare, 4 Läskburkar, 9 Godisnappar,"}},"diff_tot":{"omvandlat":"true","kr":4487,"antalvaror":{"solresa":{"vara":{"pris":4000,"namn":"Solresa","namnPlural":"Solresor"},"antal":1,"kostnad":4000},"hamburgare":{"vara":{"pris":54,"namn":"Hamburgare","namnPlural":"Hamburgare"},"antal":9,"kostnad":486},"godisnapp":{"vara":{"pris":1,"namn":"Godisnapp","namnPlural":"Godisnappar"},"antal":1,"kostnad":1},"descr":" En Solresa, 9 Hamburgare, En Godisnapp,"}},"isBetter":false}
