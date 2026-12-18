### Datamodell

**Kilde:** [JSON Schema](inputs/dybdedata-dekning/dybdedata-dekning-sosi-modell.feature_types.json)





<a href="dybdedata-dekning-sosi-modell_feature_catalogue.png" title="Klikk for stor visning"><img src="dybdedata-dekning-sosi-modell_feature_catalogue.png" alt="Datamodell Dybdedata dekning - SOSI-modell" style="max-width: 100%; height: auto;" /></a>

#### Dekningsoversikt

Område som er dybdekartlagt/sjømålt i ett oppmålingsoppdrag (tokt eller datasett), med vedvarende ID.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>area</td>
      <td>Avgrensning av området oppmålingsoppdraget dekket.</td>
      <td>GM_<wbr />Surface</td>
      <td>1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik og vedvarende identifikasjon av oppmålingsoppdraget. lokalId er oppdragets UUID (survey_id i OGC API-tjenesten), navnerom er <a href="https://data.geonorge.no/sosi/dybdedata">https://data.geonorge.no/sosi/dybdedata</a>.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>eier</td>
      <td>Dataeier, dvs. aktøren som har samlet inn dataene.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>year</td>
      <td>Måleår for oppmålingen.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>date<wbr />Start</td>
      <td>Startdato for oppmålingen.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>date<wbr />End</td>
      <td>Sluttdato for oppmålingen.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>depth<wbr />Sensor</td>
      <td>Dybdesensor/ekkolodd-type brukt (f.eks. EM 2040, EA 600).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logged<wbr />Backscatter</td>
      <td>Angir om backscatter ble logget under oppmålingen.</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logged<wbr />Water<wbr />Column</td>
      <td>Angir om vannsøyledata ble logget under oppmålingen.</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>survey<wbr />Method</td>
      <td>Kartleggingsmetode for oppmålingen.</td>
      <td><a href="#kodeliste-surveymethod">Survey<wbr />Method</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>total<wbr />Area</td>
      <td>Totalt areal for oppmålingen.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>normalised<wbr />Area</td>
      <td>Normalisert areal for oppmålingen.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>quality<wbr />Specification</td>
      <td>Spesifikasjon oppmålingen er utført etter (f.eks. S-44 5E 1b, NHS general).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>resolution</td>
      <td>Gridoppløsning som allerede er benyttet.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>modeled</td>
      <td>Angir om dataene er modellert (til terrengmodell).</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>financier</td>
      <td>Finansiør av oppmålingen.</td>
      <td><a href="#kodeliste-financierer">Financierer</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>data<wbr />Quality</td>
      <td>Kvalitetskategori 1–4, der 1 er best (moderne multistråle) og 4 lavest (enkeltstråle/lavkvalitetsmetoder); basert på dybdesensor.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>target<wbr />Resolution</td>
      <td>Automatisk estimat av grovest gridoppløsning som gir tilstrekkelig kvalitet over hele oppmålingen, basert på punkttetthet i de 5 % minst tette områdene.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-surveymethod"></a>«CodeList» SurveyMethod

**Definisjon:** Kartleggingsmetoder for sjømåling.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>multibeam</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>singlebeam</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-financierer"></a>«CodeList» Financierer

**Definisjon:** Den som har finansiert oppmålingen.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Mareano</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>annet</td>
      <td>Andre</td>
      <td></td>
    </tr>
  </tbody>
</table>
