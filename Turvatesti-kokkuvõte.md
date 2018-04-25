## SQL Injection 

Testisime oma veebilehel ligipääsu märkmetele.   
Proovisime järgmist URLi: http://localhost:8080/notes/id/0%20OR%206 
   
See peaks tagastama note, mis on id'ga 0, aga saime tulemuseks Access Denied (HTML kood 403) 

## HTML tag'i lisamine märkmena
Kui lisada JavaScripti märkmesse, siis salvestades kuvab veebileht kogu lisatud teksti, koos tag'idega

## Teise kasutaja andmetele ligipääs
Kasutajad ei näe omavahelisi andmeid, sest paroolid on kaitstud ja andmebaasid lokaalsed praegu.

