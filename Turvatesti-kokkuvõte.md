## SQL Injection 

Testisime oma veebilehel ligipääsu märkmetele.   
Proovisime järgmist URLi: http://localhost:8080/notes/id/0%20OR%206 

Spring security keelab autentimata URL-idel tegemast päringuid, mis ei ole seotud kas registreerumise, sisselogimise või Swagger UI kasutamisega.  
Seetõttu peaks päring tagastama note, mis on id'ga 0, aga saime tulemuseks Access Denied (HTML kood 403) 

Määratledes authentication headeri, mille saame sisselogimisel, SQL injection endiselt põrub, tagastades 404 Not Found.

## HTML tag'i lisamine märkmena
Kui lisada JavaScripti märkmesse, siis salvestades kuvab veebileht kogu lisatud teksti, koos tag'idega

## Teise kasutaja andmetele ligipääs
Kasutajad ei näe omavahelisi andmeid, sest paroolid on kaitstud ja andmebaasid lokaalsed praegu.

