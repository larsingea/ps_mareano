### Datamodell

**Kilde:** [JSON Schema](inputs/dybdedata-dekning/hybasapi-atgcp1-prod-kartverket-cloud.feature_types.json)





<a href="hybasapi-atgcp1-prod-kartverket-cloud_feature_catalogue.png" title="Klikk for stor visning"><img src="hybasapi-atgcp1-prod-kartverket-cloud_feature_catalogue.png" alt="Datamodell Hybasapi.atgcp1-prod.kartverket.cloud" style="max-width: 100%; height: auto;" /></a>

#### SurveyCoverage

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
      <td>survey_<wbr />id</td>
      <td>Unik og vedvarende identifikator (UUID) for oppmålingsoppdraget.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>data_<wbr />owner</td>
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
      <td>date_<wbr />start</td>
      <td>Startdato for oppmålingen.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>date_<wbr />end</td>
      <td>Sluttdato for oppmålingen.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>depth_<wbr />sensor</td>
      <td>Dybdesensor/ekkolodd-type brukt (f.eks. EM 2040, EA 600).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logged_<wbr />backscatter</td>
      <td>Angir om backscatter ble logget under oppmålingen.</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>logged_<wbr />water_<wbr />column</td>
      <td>Angir om vannsøyledata ble logget under oppmålingen.</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>survey_<wbr />method</td>
      <td>Kartleggingsmetode for oppmålingen.</td>
      <td><a href="#kodeliste-surveymethod">Survey<wbr />Method</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>total_<wbr />area</td>
      <td>Totalt areal for oppmålingen.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>normalised_<wbr />area</td>
      <td>Normalisert areal for oppmålingen.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>quality_<wbr />specification</td>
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
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>data_<wbr />quality</td>
      <td>Kvalitetskategori 1–4, der 1 er best (moderne multistråle) og 4 lavest (enkeltstråle/lavkvalitetsmetoder); basert på dybdesensor.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>target_<wbr />resolution</td>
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
