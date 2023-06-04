# performance-audit

In deze deeltaak doe ik een Performance Audit met PageSpeed Insights, een open-source tool om de performance van websites te testen en te verbeteren op een bestaande website. Ik koos hiervoor de website nike.nl. 

https://pagespeed.web.dev/analysis/https-www-nike-com-nl/uloba815ph?form_factor=desktop

## Largest Contentful Paint (LCP)
Largest Contentful Paint is een test voor het meten van de laadsnelheid, Het laat zien of de inhoud voor, na of tijdens het laden van de pagina plaats vind.

### Hoe kan je het verbeteren?
Om de LCP te optimaliseren is het niet gebruiken van Javascript een oplossing, of te minste zo weinig mogelijk Javascript gebruiken. Dit kan veel laadtijd besparen. Ook CSS verwijderen die niet wordt gebruikt kan al een verschil maken.

### Analyse
![image](https://github.com/Davidvboxt/performance-matters-performance-audit/assets/112856021/def9e66c-a60e-4b87-95eb-e705f4ec5749)

## Cumulative Layout Shift (CLS)
Wat is CLS? Cumulative Layout Shift (CLS) meet de visuele stabiliteit van een webpagina tijdens het laden. Het meet de onverwachte verschuiving van elementen op de pagina, wat kan leiden tot een slechte gebruikerservaring. Een afbeelding met een hoge resolutie zonder de hoogte en breedte op te geven kan bijvoorbeeld de opmaak van je pagina verstoren.

### Hoe kan je het verbeteren?
Wat helpt om het te verbeter is het meegeven van een width en een height in de html. Ook het bestandsformaat van .png naar .webp kan al veel data besparen. WebP helpt door het te verwerken in lage bestandsformaten om het voor trage netwerken snel te houden.

### Analyse
![image](https://github.com/Davidvboxt/performance-matters-performance-audit/assets/112856021/7dba98ee-e401-441a-aaab-17db9409fb33)


## First Contentful Paint (FCP)
De First Contentful Paint meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven. Denk hier bijvoorbeeld aan foto's of tekst.

### Hoe kan je het verbeteren?
Iets wat kan helpen is het weghalen van css dat niet gebruikt wordt. Het gehele CSS code wordt namelijk als eerste ingeladen door de browser voordat er überhaupt enige content te zien valt. Bij Javascript zou verkleining een mogelijkheid kunnen zijn om de site te optimaliseren. Een voorbeeld van een Javascript compressie tool is Terser.

### Analyse
![image](https://github.com/Davidvboxt/performance-matters-performance-audit/assets/112856021/21d68e75-2aef-4e4c-833c-b0a8cc880322)

## Speed Index (SI)
Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is. 

De tijd die maximaal gevraagd word is 3,4 seconden. Langer dan die 3,4 seconden betekent langere laadtijd en verminderde prestaties. De speed index van nike is 4,4 seconden.

![image](https://github.com/Davidvboxt/performance-matters-performance-audit/assets/112856021/1bb4d349-1cc2-4240-a551-2e20afcd79d8)


## Total Blocking Time (TBT)
Total Blocking Time (TBT) meet hoeveel tijd een webpagina blokkerend gedrag vertoon. Dit kan ervoor zorgen dat de pagina tijdelijk niet reageert op de interacties van de gebruiker.

### Hoe kan je het verbeteren?
Zo min mogelijk JavaScript en externe scripts gebruiken.

### Analyse
![image](https://github.com/Davidvboxt/performance-matters-performance-audit/assets/112856021/ee80d417-a60c-4e9c-a383-456aa76cf435)

