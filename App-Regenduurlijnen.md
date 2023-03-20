# App Regenduurlijnen

## Introductie
Meteobase geeft op verzoek regenduurlijnen voor een gegeven klimaatscenario en jaargetijde. 
De functionaliteit is te vinden onder _Regenduurlijnen 2019_ in het menu _Statistiek_. Zoals het menu al suggereert bevat de app gegevens uit de in 2019 door STOWA gepubliceerde [statistieken.](https://www.meteobase.nl/meteobase/downloads/fixed/literatuur/STOWA_2019-19_neerslagstatistieken.pdf)

![image](https://user-images.githubusercontent.com/9431285/226476426-ded1772c-97d5-4486-9563-c507b15c5b2b.png)

De gebruiker selecteert een zichtjaar en bijbehorend hoekpunt in de selectielijsten. We merken op dat voor het jaargetijde alleen kan worden gekozen tussen Winterperiode en Jaarrond. De reden voor het ontbreken van zomerstatistieken is dat de jaarrond-statistieken identiek zijn aan de zomerstatistieken.

Door op de knop <bereken> te drukken wordt de grafiek met regenduurlijnen gevuld. De gebruiker kan de regenduurlijnen downloaden als afbeelding of in de vorm van een CSV-bestand. Optioneel kan een extra regenduurlijn voor een gewenste herhalingstijd worden toegevoegd.

![image](https://user-images.githubusercontent.com/9431285/226476188-c56c364f-5401-49eb-9627-93d9e68539dc.png)

## Werking van het script
Het script achter de regenduurlijnen-app is geschreven in Python en is [hier](https://github.com/SiebeBosch/Meteobase/tree/master/frontend/meteobase/python) te vinden. Het script berekent de neerslagstatistieken op basis van de kansverdelingsparameters zoals vastgelegd in [dit Excel-bestand](https://github.com/SiebeBosch/Meteobase/blob/master/frontend/meteobase/python/mbase_api/resources/Regenduurlijnparameters.xlsm). Een en ander uiteraard ook conform de statistieken uit STOWA, 2019.

## Implementatie
De app bestaat uit een Python-API, geschreven in [Flask](https://flask.palletsprojects.com/en/2.2.x/), geserveerd door de lichtgewicht [Waitress](https://github.com/Pylons/waitress)-server. Diezelfde server verzorgt ook de communicatie met de oppervlaktereductie-app.

De Waitress-server kan op de Meteobase-server worden gestart door python\run_wiwb.bat te starten.