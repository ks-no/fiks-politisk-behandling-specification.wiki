# Meldingstyper

Protokollen har flere meldingstyper, noen med tilhørende skjema som følger med i denne protokollen og andre uten skjema da de ikke har payload.

Meldingstypene i protokollen og hvordan de henger sammen er definert i json-filen [meldingstyper.json](https://github.com/ks-no/fiks-politisk-behandling-specification/blob/main/Schema/V1/meldingstyper/meldingstyper.json)

_Denne dokumentasjonen er under arbeid. Kart over meldingstypene oppdateres med endringer i protokollen og denne dokumentasjonen blir utvidet når protokollen "stabiliserer" seg._


## Kart over meldingstypene

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-politisk-behandling-specification/main/Schema/V1/meldingstyper/meldingstyper.svg)


## Skjema og meldingstyper

### Felles skjema
Disse skjemaene inneholder felles datatyper brukt i flere skjema for meldingstyper. 
De er da refert til i skjema. 

_Denne dokumentasjonen kommer snart_

### eInnsyn

| Meldingsnavn                                                         | Skjema                                                                                                                                                      |
|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|

_Denne dokumentasjonen kommer snart_


### Meldinger

| Meldingsnavn                                                                     | Skjema                                                                                                                                                       |
|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|

_Denne dokumentasjonen kommer snart_


### Feilmeldinger

| Meldingsnavn                                                        | Skjema                                                                                                                                                                    |
|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `no.ks.fiks.politisk.behandling.v1.feilmelding.ugyldigforespoersel` | [json](https://github.com/ks-no/fiks-politisk-behandling-specification/blob/main/Schema/V1/no.ks.fiks.politisk.behandling.v1.feilmelding.ugyldigforespoersel.schema.json) |
| `no.ks.fiks.politisk.behandling.v1.feilmelding.serverfeil`          | [json](https://github.com/ks-no/fiks-politisk-behandling-specification/blob/main/Schema/V1/no.ks.fiks.politisk.behandling.v1.feilmelding.serverfeil.schema.json)          |
| `no.ks.fiks.politisk.behandling.v1.feilmelding.ugyldigforespoersel` | [json](https://github.com/ks-no/fiks-politisk-behandling-specification/blob/main/Schema/V1/no.ks.fiks.politisk.behandling.v1.feilmelding.ugyldigforespoersel.schema.json) |
