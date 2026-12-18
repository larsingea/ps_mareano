Datamodellen beskriver dekningsområdene for sjømåling. Hvert oppmålingsoppdrag er modellert som én objekttype, SurveyCoverage, med flategeometri og egenskaper for identifikasjon, tid, dataeier, utstyr, metode, spesifikasjon, oppløsning og kvalitet. Definisjonene er hentet fra produktarket for Dybdedata - dekning på Geonorge.

Modellen finnes i to varianter:

- **OGC API-modellen** bruker egenskapsnavnene slik de leveres fra Kartverkets OGC API Features-tjeneste (for eksempel *survey_id* og *data_quality*).
- **SOSI-modellen** følger SOSI-reglene for UML-modellering. Egenskapsnavnene er skrevet i lowerCamelCase (for eksempel *dataQuality*), og *survey_id* er erstattet av SOSI-standardtypen *Identifikasjon*, der lokalId er oppdragets UUID og navnerom er https://data.geonorge.no/sosi/dybdedata.