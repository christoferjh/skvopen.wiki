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


