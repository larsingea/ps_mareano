---
title: "Dybdedata - dekning"
updated: "2026-12-18"
organization: "Kartverket"
logo: "https://register.geonorge.no/data/organizations/971040238_Kartverket_liten.png"
---

# Produktspesifikasjon: Dybdedata - dekning

*Datasettet viser en oversikt over hvilke norske sjøområder som har blitt dybdekartlagt/sjømålt. Dybdedata er samlet inn over en lang tidsperiode, av ulike aktører og med ulikt utstyr. I egenskapstabellen til datasettet finnes det opplysninger som måleårstall, kartleggingsmetode, dataeier/hvilken aktør som har samlet inn dataene, utstyr, ekkolodd-type, spesifikasjon og oppløsning. 
Innholdet i datasettet er basert på tilgjengelig data hos Kartverket.

Kvalitet på data oppgis som en egenskap i egenskapstabellen, med en kategorisering på 1-4, hvor 1 er best kvalitet og 4 er dårligst. Disse er kategorisert etter dybdesensor (i hovedsak ekkoloddtype, men andre dybdesensorer kan forekomme, eks. laser). Kategori 1 er moderne multistråle, kategori 2 er relativt gode data, men inneholder mer støy og hull enn kategori 1. Kategori 3 er eldre multistråle, vanlig før år 2000, og kategori 4 er enkeltstråledata eller andre innsamlingsmetoder med lav kvalitet. 

Datasettet har to verdier som beskriver oppløsning: resolution og target_resolution. Resolution viser hvilken oppløsning Kartverket allerede har griddet målingen til, begrenset med søkeradius-metoden. Target-resolution er et automatisk beregnet estimat som viser hvor grovt datasettet maksimalt bør griddes for at kvaliteten skal være tilfredstillende over hele måleoppdraget. Beregningen gjøres ved å analysere punkttettheten i datasettet (binning-metoden) og ta utgangspunkt i de 5 % av områdene som har lavest punkttetthet. Verdien gir dermed en konservativ og helhetlig anbefalt grid-oppløsning for hele datasettet.*

**Nøkkelord:** MAREANO, batymetri, dybdedata, DTM, Marine grunnkart, sjømåling, ekkolodd, Høyde, Norge digitalt, fellesDatakatalog, Høydedata

**Emnekategorier:** Kyst og sjø

**Geografisk område**:
Nordsjøen, Barentshavet, Havområde, Hav, Sjømåling, MAREANO, Norge, Svalbard, Dybdedata, Batymetri, Marine grunnkart

## Om spesifikasjonen
Denne produktspesifikasjonen beskriver datasettet *Dybdedata - dekning* fra Kartverket. Spesifikasjonen er utarbeidet etter ISO 19131 og SOSI-metoden.

Spesifikasjonen bygger på metadata i Geonorge (kartkatalogen) og datamodellen fra Kartverkets OGC API Features-tjeneste. I tillegg inneholder den en egendefinert UML-datamodell som er tilpasset SOSI-reglene for UML-modellering.

> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 18.12.2026<br>
> **Endret dato:** 18.12.2026<br>
> **Språk:** eng<br>
> **Kontaktinformasjon:** Kartverket kundesenter, Kartverket, [kundesenter@kartverket.no](mailto:kundesenter@kartverket.no)

## Om produktet
Datasettet viser en oversikt over hvilke norske sjøområder som har blitt dybdekartlagt/sjømålt. Hvert polygon representerer ett oppmålingsoppdrag (et tokt eller et datasett) og har en unik og vedvarende ID.

Dybdedataene er samlet inn over en lang tidsperiode, av ulike aktører og med ulikt utstyr. Egenskapene gir blant annet måleår, kartleggingsmetode, dataeier, dybdesensor/ekkolodd, spesifikasjon, oppløsning og kvalitetskategori.

Innholdet er basert på dybdedata som er tilgjengelige hos Kartverket. Mer detaljerte dybdedata enn det som er fritt tilgjengelig på Geonorge kan være gradert og må bestilles fra Kartverket.

> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/dybdedata/dybdedata_dekning_sjomaling><br>
> **Kontaktinformasjon:** Kartverket, [kundesenter@kartverket.no](mailto:kundesenter@kartverket.no)
>
> **Romlig oppløsning:**
>
> **Avstand**:
>
> - **Måleenhet**: meter
> - **Verdi**: 50
>
> **Begrensninger:**
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Creative Commons BY 4.0 (CC BY 4.0)
> - **Lisenslenke**: <https://creativecommons.org/licenses/by/4.0/>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Formålet med datasettet er å gi en oversikt over innsamlede og tilgjengelige dybdedata.

### Bruksområde

Datasettet kan benyttes til å få en oversikt over tilgjengelige dybdedata, f.eks. i forbindelse med planlagte aktiviteter i et spesifikt område. Ved hjelp av informasjon tilgjengelig i egenskapstabellen, vil man kunne få et innblikk i kvalitet og egnethet av dybdedata. Nyere data er å anse av best kvalitet, da det har hovedsakelig blitt samlet inn ved bruk av multistråle ekkolodd, mens eldre data er samlet inn med enkeltstråle ekkolodd eller annet eldre utstyr.  
Datasettet kan også benyttes til kart, presentasjoner, ulike analyser eller som beslutningsgrunnlag.

## Omfang
Spesifikasjonen dekker alle registrerte oppmålingsoppdrag (sjømålinger) i norske sjøområder, slik de er tilgjengelige hos Kartverket. Den geografiske utstrekningen er omtrent 56°–86° N og 14° V–40° Ø, og inkluderer blant annet Nordsjøen, Barentshavet og farvannene rundt Svalbard.

Spesifikasjonen har to omfang med samme innhold:

- **Hybasapi.atgcp1-prod.kartverket.cloud** – datamodellen slik den leveres fra Kartverkets OGC API Features-tjeneste (samlingen *surveys*), med tjenestens egenskapsnavn.
- **Dybdedata dekning - SOSI-modell** – en egendefinert UML-datamodell med de samme objekttypene og egenskapene, tilpasset SOSI-reglene for UML-modellering og med SOSI-standardtypen Identifikasjon.

Selve dybdedataene (rådata og terrengmodeller) inngår ikke. De forvaltes som egne datasett.
### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### Hybasapi.atgcp1-prod.kartverket.cloud

**Nivå**: dataset

**Nivåbeskrivelse**: OGC API-Features fra Kartverket

### Dybdedata dekning - SOSI-modell

**Nivå**: dataset

**Nivåbeskrivelse**: Egendefinert UML-datamodell etter SOSI-reglene, med samme objekttyper og egenskaper som OGC API-modellen og SOSI-standardtypen Identifikasjon.

## Datainnhold og struktur



### Datamodell
Datamodellen beskriver dekningsområdene for sjømåling. Hvert oppmålingsoppdrag er modellert som én objekttype, SurveyCoverage, med flategeometri og egenskaper for identifikasjon, tid, dataeier, utstyr, metode, spesifikasjon, oppløsning og kvalitet. Definisjonene er hentet fra produktarket for Dybdedata - dekning på Geonorge.

Modellen finnes i to varianter:

- **OGC API-modellen** bruker egenskapsnavnene slik de leveres fra Kartverkets OGC API Features-tjeneste (for eksempel *survey_id* og *data_quality*).
- **SOSI-modellen** følger SOSI-reglene for UML-modellering. Egenskapsnavnene er skrevet i lowerCamelCase (for eksempel *dataQuality*), og *survey_id* er erstattet av SOSI-standardtypen *Identifikasjon*, der lokalId er oppdragets UUID og navnerom er <https://data.geonorge.no/sosi/dybdedata>.








### Datamodell - Hybasapi.atgcp1-prod.kartverket.cloud



<a href="hybasapi-atgcp1-prod-kartverket-cloud/hybasapi-atgcp1-prod-kartverket-cloud_feature_catalogue.png" title="Klikk for stor visning"><img src="hybasapi-atgcp1-prod-kartverket-cloud/hybasapi-atgcp1-prod-kartverket-cloud_feature_catalogue.png" alt="Datamodell Hybasapi.atgcp1-prod.kartverket.cloud" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Hybasapi.atgcp1-prod.kartverket.cloud" (diagram per pakke og objektkatalog)](hybasapi-atgcp1-prod-kartverket-cloud/objektkatalog.html)

### Datamodell - Dybdedata dekning - SOSI-modell



<a href="dybdedata-dekning-sosi-modell/dybdedata-dekning-sosi-modell_feature_catalogue.png" title="Klikk for stor visning"><img src="dybdedata-dekning-sosi-modell/dybdedata-dekning-sosi-modell_feature_catalogue.png" alt="Datamodell Dybdedata dekning - SOSI-modell" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Dybdedata dekning - SOSI-modell" (diagram per pakke og objektkatalog)](dybdedata-dekning-sosi-modell/objektkatalog.html)

## Datakvalitet
Kvaliteten på dybdedataene varierer med innsamlingstidspunkt, aktør og utstyr. Nyere data regnes generelt for å ha høyere kvalitet.

**Kvalitetskategori (data_quality)**

Hvert oppmålingsoppdrag har en kvalitetskategori fra 1 til 4, basert på dybdesensoren:

- 1 er høyeste kvalitet (moderne multistråleekkolodd).
- 4 er laveste kvalitet (enkeltstråleekkolodd eller andre metoder med lav kvalitet).

**Oppløsning**

- *resolution* er gridoppløsningen som allerede er benyttet for oppmålingen.
- *target_resolution* er et automatisk estimat av den grovest mulige gridoppløsningen som fortsatt gir tilstrekkelig kvalitet over hele oppmålingen. Estimatet bygger på punkttettheten i de 5 % minst tette områdene.
**Nivå**: dataset

**Kvalitetsmål**: Prosentvis dekning i forhold til datasettets utstrekning

- **Målebeskrivelse**: Datasettets faktiske kartlagte areal i forhold til datasettets spesifiserte utstrekning
- **Resultat**: 45

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 77

## Datafangst og produksjon

Datasettet tar utgangspunkt i Kartverkets oversikt over dekning sjømålte områder. Datasettet er delt inn i polygoner, hvor hvert polygon representerer et måleoppdrag (et oppdrag, tokt eller datasett med dybdedata) og viser utstrekningen av sjømålt område. Måleoppdragene er identifisert med en unik og persistent ID, som benyttes som identifikator for det bestemte måleoppdraget/toktet.

## Vedlikehold
Datasettet oppdateres kontinuerlig. Nye oppmålingsoppdrag legges til etter hvert som nye sjømålinger blir tilgjengelige hos Kartverket, og hvert polygon beholder sin unike og vedvarende ID.
**Vedlikeholdsfrekvens**: Kontinuerlig

**Status**: Kontinuerlig oppdatert

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| OGC API-Features | [Lenke](https://hybasapi.atgcp1-prod.kartverket.cloud/) | OGC:API-Features | GeoJSON | landsfiler |
| WMS-tjeneste | [Lenke](https://survey.kartverket.no/?service=WMS&request=GetCapabilities) | OGC:WMS | WMS, [{}] | landsfiler |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 02.07.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Kartverket
- **Kontaktperson**: Matilde Skjæveland Skår
- **Logo**: <https://register.geonorge.no/data/organizations/971040238_Kartverket_liten.png>
- **Epost**: kundesenter@kartverket.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 7fd4a1f7-be17-4dcb-8a16-df891dd0be9c
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/7fd4a1f7-be17-4dcb-8a16-df891dd0be9c>

## Tilleggsinformasjon



- **Produktark:** [https://register.geonorge.no/produktark/dybdedata-dekning](https://register.geonorge.no/produktark/dybdedata-dekning)
- **Produktside:** [https://hybasapi.atgcp1-prod.kartverket.cloud/](https://hybasapi.atgcp1-prod.kartverket.cloud/)
