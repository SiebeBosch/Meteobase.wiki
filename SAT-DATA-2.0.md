# De SAT-DATA 2.0 dataset

## Introductie
Omwille van de reproduceerbaarheid van vroegere gegevens en modelresultaten hebben wij op verzoek van HDSR de dataset SAT-DATA 2.0 ter beschikking gesteld op Meteobase. Deze dataset bevat de werkelijke verdamping en het verdampingstekort voor de jaren 2016, 2017 en 2018. U vindt de documentatie [hier](https://www.meteobase.nl/meteobase/downloads/fixed/literatuur/20171101_Methodiek%20SAT-DATA_eLEAF_v4.pdf).

Inmiddels is SAT-DATA 3.0 volledig operationeel op Meteobase. Deze data is te downloaden onder het menu _Rasterdata _ - _Downloaden_.

![image](https://user-images.githubusercontent.com/9431285/226547770-397ff1c5-90b3-4bab-8ad7-9378f79a69e9.png)

Hier heeft de gebruiker de keuze voor de volgende soorten gegevens:

* Actuele evapotranspiratie
* Verdampingstekort

![image](https://user-images.githubusercontent.com/9431285/226547912-9d338538-df55-4726-94ff-29625d4633a4.png)

## Implementatie

De voorloper van SAT-DATA 3.0, namelijk SAT-DATA 2.0, staat integraal op Meteobase en is te vinden onder het menu _Rasterdata_ - _SAT-DATA 2.0_.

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




