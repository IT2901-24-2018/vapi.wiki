Explain the dataflow and how the different components interact. 

The data in the DAU format is a combination of LatLong and UTM coordinates. The Google Maps API only takes latitude and longitude to display points on the map, so the majority of data has to be converted from UTM -> LatLong. The world zone we are using is 33N. 


### NVDB tips and tricks

#### Bruk av NVDB sitt API

Ved bruk av informasjon fra Nasjonal vegdatabank, skal det refereres til Statens vegvesen. Følgende tekst kan for eksempel benyttes:

> «Inneholder data under norsk lisens for offentlige data (NLOD) tilgjengeliggjort av Statens vegvesen.»

#### Koordinater
Et vegobjekt er koordinatfestet, som gjør at det kan vises på kart. Enten punkt-, linje- eller flategeometri. Koordinatene er lagret i projeksjonen UTM33 i NVDB-databasen, men det er også mulig å hente WGS84-koordinater gjennom NVDB API.

De fleste vegobjekter har en geometri som er utledet fra vegnettet, og er derfor plassert langs vegens senterlinje. Egengeometri blir mer og mer utbredt. Om et objekt har egengeometri eller ikke, er eksplisitt angitt i API-responsen.

`{
    "geometri": "POINT (271441.3500267718 7039309.464531345)"
}`

#### Vegreferanse
Et vegobjekt har vegreferanse, for eksempel Europaveg 6, E6, som er en administrativ betegnelse på vegen.

`{
    "vegreferanse": {
        "fylke": 16,
        "kommune": 0,
        "kategori": "E",
        "status": "V",
        "nummer" : 6,
        "hp": 1,
        "meter": 2024,
        "kortform" : "1600 Ev6 hp1 m2024"
    }
}`

 


https://www.vegvesen.no/nvdb/apidokumentasjon/#/get/vegobjekter 
http://api.vegdata.no/verdi/vegreferanse.html
https://www.vegvesen.no/nvdb/apidokumentasjon/#/verdi/geometri