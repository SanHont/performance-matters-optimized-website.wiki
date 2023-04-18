# Performance Audit 17-04-2023

Voor de performance test heb ik de site van Nike gekozen, dit komt omdat ik hier slechte ervaringen op heb gehad! Het laden van de site duurt altijd heel erg lang en is heel vervelend. 

Op PageSpeed Insights heb ik een [perfomance test](https://pagespeed.web.dev/analysis/https-www-nike-com-nl-en/41ifrpso4q?form_factor=mobile) gedaan van Nike.
Hieruit blijkt de performance niet goed is, 25 van de 100. 


***


## Largest Contentful Paint (LCP)

LCP geeft een indicatie hoelang het duurt voordat het grootste contentblok is weergegeven, dit kan een afbeelding, video, foto's en andere elementen die de meeste ruimte innemen.

Uit de test komt naar voren dat er veel javascript niet gebruikt wordt, dit wordt wel mee geladen wanneer je de site bezoekt hierdoor. Als je dit zou verwijderen gaat de performance al omhoog met 4.6 seconden.

## Cumulative Layout Shift (CLS)

CLS geeft een indicatie in hoeverre de totale pagina verschuift terwijl alle content wordt geladen. Dit kan bijvoorbeeld komen doordat je met percentages werkt inplaats van vaste afmetingen.

Deze site krijgt een score van 0,03 dat is een mooie score, alles onder de 0,1 voldoet aan de performance.

## First Contentful Paint (FCP)

FCP geeft een indicatie hoelang het duurt voordat de eerste inhoud van de pagina wordt getoond. Dit is een belangrijke indicator omdat het je de gebruiker niet wil laten dat de pagina niks doet.

De website doet er 8,4 seconden over om de eerste inhoud te renderen, dit mag maximaal 2 seconden duren. Een suggestie is om in het html file om javascript te gebruiken ''defer'' neer te zetten, hierdoor wordt de javascript na de parsing geladen, dit zal al 1,2s opleveren in de performance.

## Speed Index (SI)

SI geeft een indicatie hoe snel de pagina is geladen, dit wordt gecontroleerd doordat elke 100ms wordt gekeken hoever de pagina is geladen tot dat deze volledig is geladen. 

De Nike site doet er in totaal 11,5s over om volledig te laden, dit is wel erg lang en kan door de bovenstaande tips versneld worden.


## Total Blocking Time (TBT)

Het geeft een indicatie hoe lang de blokkade van een pagina bij het laden duurt. Wanneer er sprake is van een blokkade, duurt het langer voordat de website alle mogelijkheden heeft voor de gebruiker.

Er staan dubbele javascript modules, je dit verwijderd zal de laad tijd met 2,24 seconden sneller worden. Ook worden javascript functies aan oudere browsers mee gerenderd wat niet gebruikt wordt, dit kan voorkomen worden door deze functies niet in te laden op deze website, hier win je dan één seconden mee.