Welcome to the RijkArt-progressive-web wiki!

## Introductie Node.js
Allereerst heb ik de Node.js app geïnstalleerd. Vervolgens heb ik in de progressive web.app folder een testfolder aangemaakt met daarin app.js. om de  'Hello world' in node.js te renderen. 
View > terminal > node app.js die rendert wat te zien is.

![2022-03-21 (5)](https://user-images.githubusercontent.com/97689634/159270593-51b576d9-79f8-4953-932b-61a6753b58a4.png)
![2022-03-21 (6)](https://user-images.githubusercontent.com/97689634/159271037-8385a53d-4db8-428b-a18e-ea0b9f09958c.png)
![2022-03-21 (13)](https://user-images.githubusercontent.com/97689634/159277534-83965ad5-4b35-4fe8-aa87-f790723eec2a.png)


Het probleem alleen is dat ik de gewijzigde wijzigingen niet live kan zien. Hiervoor heb ik 'npm install -g nodemon' geinstalleerd en vervolgens 'nodemon app.js'.
Nu zie ik wijzigen die ik maak als ik de HTML page reload. 'Yolanda' >> 'Yolandaaa'
![2022-03-21 (16)](https://user-images.githubusercontent.com/97689634/159279082-ccb06ee4-a3fc-486c-b445-77998a0236be.png)
![2022-03-21 (17)](https://user-images.githubusercontent.com/97689634/159279347-922ab8d6-8182-421f-9647-83db100be845.png)

## Render HTML via Node.js
Met behulp van een tutorial heb ik mijn index.html kunnen renderen in Node.js. Het script. Deze ziet er als volgt uit:
![2022-03-21 (18)](https://user-images.githubusercontent.com/97689634/159338276-4c213886-55b6-4d98-ad4d-dc3eb213dbe2.png)

## Creating a Node package.json 
**npm init -y** installeert een json package. 'y' skipt de vragen die kan later ingevuld worden. 
In de package.json file worden alle gegevens van de website verwerkt. Deze package wil ik doorzetten naar Github.
Ook heb ik **npm i date-fns** geinstaleerd. Dat geeft een package **dependencies**.
Ik merk al gauw dat ik heel wat node-modulen krijg bij het downloaden van de packages. Om ervoor te zorgen dat deze niet meegenomen worden naar Github voeg ik een **.gitignore** file toe met daarin de node_modules om deze buiten beschouwing te laten bij het fetchen naar Github.  
![2022-03-21 (22)](https://user-images.githubusercontent.com/97689634/159374235-866cd276-5404-4f90-b0ad-15883815da5c.png)
![2022-03-21 (24)](https://user-images.githubusercontent.com/97689634/159375585-318729ee-22a2-4759-8e6e-b97609d75c29.png)
![2022-03-21 (25)](https://user-images.githubusercontent.com/97689634/159376407-90d91a34-52d7-49a4-b69c-13de6af9137a.png)

Met de date-fns module kan ik de datum bij jaar-maand-dag en tijd loggen. Deze kan ik ook toevoegen aan package.json met **npm i nodemon --D**.
In de packackage start = node index, dev = nodemon index. Om package oftewel project op te starten hoef ik nu enkel alleen **npm run dev** in de terminal in te voeren. 
![2022-03-22](https://user-images.githubusercontent.com/97689634/159377905-22953dbf-53f7-48fb-8666-7a0aee3f5698.png)
![2022-03-22 (1)](https://user-images.githubusercontent.com/97689634/159378110-7d5fcaa0-78f9-4b80-9f59-bbcb0d6dee24.png)
![2022-03-22 (2)](https://user-images.githubusercontent.com/97689634/159378794-0cb941ea-eb53-40f4-a4f9-11b2f6c9a0ca.png)

## Creating scripts
**npm i uuid** om id te renderen. Deze heb ik gedownload in mijn package. Deze is handige om errors ect te catchen.

## Sources
https://www.youtube.com/watch?v=sJ7nDNNpOMA

https://www.youtube.com/watch?v=oGO_-DWTmKA

