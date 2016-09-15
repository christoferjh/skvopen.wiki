>http://skv-dev.chjh.eu/001/hamburgare/1234
returnerar 
    {"omvandlat":"true","vara":"hamburgare","kr":"1234","antalvaror":22.85185185185185}

>http://skv-dev.chjh.eu/001/omvandla/1234
returnerar
    {"omvandlat":"true","kr":"1234","antalvaror":{"hamburgare":{"namn":"Hamburgare","antal":22,"kostnad":1188},"sodaburk":{"namn":"Läskburk","antal":4,"kostnad":40},"godisnapp":{"namn":"Godisnapp","antal":6,"kostnad":6}}}