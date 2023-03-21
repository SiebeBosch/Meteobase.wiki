# De SAT-DATA 2.0 dataset

## Introductie
Omwille van de reproduceerbaarheid van vroegere gegevens en modelresultaten hebben wij op verzoek van Hoogheemraadschap De Stichtse Rijnlanden de dataset SAT-DATA 2.0 ter beschikking gesteld op Meteobase. Versie 2.0 is de voorloper van versie 3.0 die eveneens op Meteobase wordt aangeboden. Versie 2.0 bevat de werkelijke verdamping en het verdampingstekort voor de jaren 2016, 2017 en 2018. De gegevens zijn vervaardigd door Vandersat, op basis van satellietmetingen. U vindt de documentatie [hier](https://www.meteobase.nl/meteobase/downloads/fixed/literatuur/20171101_Methodiek%20SAT-DATA_eLEAF_v4.pdf).

De data is te downloaden onder het menu _Rasterdata_ - _SAT-DATA 2.0_.

![image](https://user-images.githubusercontent.com/9431285/226554936-ba8aae12-7858-45c6-a7d1-a0d1f458c919.png)

Hier heeft de gebruiker de keuze voor de volgende soorten gegevens:

* Werkelijke verdamping
* Verdampingstekort

## Implementatie


![image](https://user-images.githubusercontent.com/9431285/226553103-175b0b42-9a73-4aea-b1a6-d0b10106c05a.png)

Om de downloads voor de gebruiker behapbaar te houden is de dataset opgedeeld in zes onderdelen:

* Werkelijke verdamping 2016
* Werkelijke verdamping 2017
* Werkelijke verdamping 2018
* Verdampingstekort 2016
* Verdampingstekort 2017
* Verdampingstekort 2018

![image](https://user-images.githubusercontent.com/9431285/226553246-b0f2b284-50d3-4d31-86c7-7a11142df1ed.png)

De bestanden worden aangeleverd in het gecomprimeerde 7zip-formaat. Binnen dit 7zip-bestand bevindt zich vervolgens weer per etmaal een .zip bestand met daarin een NetCDF-file (.nc) die de gevraagde gegevens bevat.




