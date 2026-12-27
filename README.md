# bohmern.no

En enkel nettside for det private domenet til familien Bøhm. Domenet brukes hovedsakelig til e-post, og siden finnes for at adressen skal ha et ekte innhold.

Siden ligger på <https://bohmern.no>.

## Innhold

| Fil | Beskrivelse |
|---|---|
| `index.html` | Hele nettsiden, med tekst, utseende og ikon i én fil |
| `CNAME` | Knytter siden til `bohmern.no`. Lages av GitHub når domenet legges inn, og må ikke slettes |

Siden har ingen avhengigheter, byggesteg, sporing eller informasjonskapsler.

## Endre siden

1. Rediger `index.html`.
2. Åpne filen i nettleseren og sjekk at den ser riktig ut, også på mobil og i mørk visning.
3. Commit til `main`. GitHub Pages publiserer endringen automatisk, vanligvis i løpet av noen minutter.

Repoet er offentlig. Ikke legg inn e-postadresser, bostedsadresse, passord eller andre private opplysninger. Husk at gamle versjoner også er synlige i historikken.

## Publisering

- **Hosting:** GitHub Pages, fra `main` og `/ (root)`
- **Eget domene:** `bohmern.no`, med «Enforce HTTPS» slått på
- **DNS:** Domeneshop

DNS-poster for nettsiden:

| Type | Navn | Verdi |
|---|---|---|
| A | `bohmern.no` | `185.199.108.153` |
| A | `bohmern.no` | `185.199.109.153` |
| A | `bohmern.no` | `185.199.110.153` |
| A | `bohmern.no` | `185.199.111.153` |
| AAAA | `bohmern.no` | `2606:50c0:8000::153` |
| AAAA | `bohmern.no` | `2606:50c0:8001::153` |
| AAAA | `bohmern.no` | `2606:50c0:8002::153` |
| AAAA | `bohmern.no` | `2606:50c0:8003::153` |
| CNAME | `www` | `anbohm.github.io` |

> **Viktig:** E-posten bruker samme domene. Ikke endre MX- eller TXT-postene, eller poster for DKIM og DMARC, når du jobber med nettsiden.

## Feilsøking

- **Siden vises ikke:** Sjekk A-postene, og at `bohmern.no` står under **Settings → Pages → Custom domain**.
- **Nettleseren varsler om usikker side:** Sertifikatet er kanskje ikke klart ennå. Det kan ta opptil et døgn etter en DNS-endring.
- **Endringer vises ikke:** Se under **Actions** om publiseringen er ferdig, og last siden på nytt uten mellomlager.

## Eier

André J. Bøhm
