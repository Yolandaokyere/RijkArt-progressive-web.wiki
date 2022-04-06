# Setting up service workers
Met service workers kan er offline content worden geladen, achtergrond synchronisatie plaatsvinden en push notificaties van de web worden doorgevoerd.
Hiervoor word gebruik gemaakt van de cashe-opslag
De volgende stappen zijn vereist voor het opzetten voor een goede basis:
1. Het fetchen en registreren 
1. Het installeren en activeren van cashen
1. Custom responses naar request

# Registeren
Eerst moet de service worker geregistreerd worden. Dit gebeurt in een apart mapje: **app.js**.
![2022-04-06](https://user-images.githubusercontent.com/97689634/161864773-22049d51-c133-463d-b199-fe57b75adbf5.png)
![2022-04-06 (1)](https://user-images.githubusercontent.com/97689634/161864880-894f0a7a-8cb0-4b60-9eb9-3c82292af76f.png)

# Installeren/Activeren
Vervolgens moet de service worker geinstaleerd en activeert worden. 
Registratie ongedaan maken en de pagina opnieuw verversen geeft:
1. ![2022-04-06 (4)](https://user-images.githubusercontent.com/97689634/161906650-7e1d8748-136b-49c0-a861-c42f269ea196.png)
1. ![2022-04-06 (10)](https://user-images.githubusercontent.com/97689634/161910992-68d29733-f1f3-4324-bfb3-52f1365997da.png)
1. ![2022-04-06 (11)](https://user-images.githubusercontent.com/97689634/161911877-84e9cd59-ab12-4440-a672-22a032cb3418.png)

# Cashen
* Vervolgens moeten de pages geschreven worden naar een cashefile om gebruik te maken van de offline-opties van serviceWorker. 
* Hierbij maak ik gebruik van de **cashe-api** (foto 1 + 2)
* De pages die ik wil meenemen naar de opslag zitten in de 'casheAssets'
* Dit cashe gebeuren moet tijdens de installatie van de cashe-worker. Deze istallatie kan snel klaar zijn daarom heb ik de functie 'waitUntil' in de cashe functie geplaats zodat, de cashe-worker past stopt als het cashen voldaan is.(foto 3)
1. ![2022-04-06 (7)](https://user-images.githubusercontent.com/97689634/161908356-14fe4ddf-df27-49f0-b7d9-4134f5515f46.png)
1. ![2022-04-06 (8)](https://user-images.githubusercontent.com/97689634/161908792-c65ae37b-2aeb-44f2-b88b-5d5126aad262.png)
1. ![2022-04-06 (31)](https://user-images.githubusercontent.com/97689634/162048229-dc6aebdd-de43-4013-a9f5-00462b193035.png)

# Foutmeldingen
* '**cashes is not defined**' dit omdat ik in de code '**cashes**' noteer i.p.v. '**caches**'
* Ooit is er een succesvolle cache-fetch methode geschreven. Deze cache wordt nu elke keer door de browser gebruikt bij het herladen van de pagina.
* De browser haalt geen nieuwe data meer op maar maakt gebruikt van cache-file versie 2. (foto 1)
* De nieuwe cache-file versie 3 kan niet worden opgehaald. Deze geeft een 304 melding wat deels goed is (foto 2 + 3)
* De cache-fetch methode moet ik zodanig aanpassen dat deze nieuwe informatie ophaalt en weergeeft vanuit de cache-file.
* Er worden verschillende versies van de cache-files weergeven. Ook moet ik een methode gebruiken om **oude cache te vervangen met nieuwe**. 
* Het goede is dat de browser offline weergeven kan worden met de eerder opgehaalde cach, versie 2. (foto 4)
1. ![2022-04-06 (30)](https://user-images.githubusercontent.com/97689634/162046933-97ae0053-9e6a-45d2-ba73-b8182032861e.png)
1. ![2022-04-06 (27)](https://user-images.githubusercontent.com/97689634/162047400-4c50c182-2214-4dcc-ba4d-4b67a1805ca3.png)
1. ![2022-04-06 (32)](https://user-images.githubusercontent.com/97689634/162049009-92fa91c5-56e9-48e5-a3ed-fea6f98aa36d.png)
1. ![2022-04-06 (33)](https://user-images.githubusercontent.com/97689634/162052297-24044897-7ce6-4bc6-9616-7d3cff69975c.png)

# Resources 
* https://pwa-workshop.js.org/2-service-worker/#introduction-to-web-workers
* https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers
* https://riptutorial.com/javascript/example/2020/register-a-service-worker