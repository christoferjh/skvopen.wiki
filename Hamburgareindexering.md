>http://skv-dev.chjh.eu/001/hamburgare/1234
returnerar 
    {"omvandlat":"true","vara":{"pris":54,"namn":"Hamburgare","namnPlural":"Hamburgare"},"kr":"1234","antalvaror":22.85185185185185}

>http://skv-dev.chjh.eu/001/omvandla/1234
returnerar
    {"omvandlat":"true","kr":"1234","antalvaror":{"hamburgare":{"vara":{"pris":54,"namn":"Hamburgare","namnPlural":"Hamburgare"},"antal":22,"kostnad":1188},"sodaburk":{"vara":{"pris":10,"namn":"Läskburk","namnPlural":"Läskburkar"},"antal":4,"kostnad":40},"godisnapp":{"vara":{"pris":1,"namn":"Godisnapp","namnPlural":"Godisnappar"},"antal":6,"kostnad":6}}}