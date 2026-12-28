# Qwikta Sign: installatiepakketten

*English: see [below](#english).*

**PDF's veilig ondertekenen, in uw eigen Azure-tenant.**

Qwikta Sign is een bewust eenvoudige tool om PDF's te ondertekenen, voor bedrijven die een paar belangrijke documenten per jaar tekenen en geen licentie willen kopen voor elke manager die dat doet. De tool draait **in uw eigen Azure-abonnement en uw eigen Microsoft 365-tenant**. Uw documenten verlaten uw omgeving niet.

Deze pagina bevat de installatiepakketten. Qwikta Sign is opensource; de broncode en de documentatie staan in de [hoofdrepo](https://github.com/Quinten-Vercauteren/qwikta-app) (de plaats kan nog veranderen bij publicatie).

> De nieuwste versie staat onder [Releases](../../releases).

## Wat u krijgt

- **Zelf tekenen:** PDF uploaden, handtekeningvak plaatsen, ondertekende PDF downloaden. Met uw naam (eenvoudige elektronische handtekening, SES) of met de Belgische eID en een kaartlezer (gekwalificeerde handtekening, QES, optioneel). Elke handtekening is een echte PAdES-handtekening met tijdstempel, die Adobe Reader kan valideren.
- **Laten tekenen:** een externe krijgt een persoonlijke link per e-mail en tekent in de browser, zonder account, na een eenmalige e-mailcode. Dit is een eenvoudige handtekening (SES) met een auditrapport: het toont dat de ontvanger toegang had tot het e-mailadres, niet wie die persoon is.
- **Auditrapport** per document, met een audittrail die in een Azure SQL-ledger staat: knoeien valt op, ook door een beheerder.
- **Archief:** elke medewerker ziet de eigen ondertekende documenten.
- **Optioneel:** de knop *Ondertekenen met Qwikta* in SharePoint.
- **Geen wachtwoorden of client secrets.** De app meldt zich overal aan met een managed identity. De handtekeningsleutel staat in Azure Key Vault en is niet te exporteren.

Een elektronische handtekening kan, net als een handgeschreven handtekening, betwist worden. Het auditrapport is bewijsmateriaal, geen garantie.

Enkel leden van twee groepen in uw eigen Entra ID (gebruikers en beheerders) kunnen de toepassing openen. Uw eigen Conditional Access-beleid bepaalt de toegang.

## Wat er in uw abonnement komt

Een App Service (Linux), een Azure SQL-database, een storage-account, een Key Vault, twee managed identities, een app-registratie in Entra ID en twee beveiligingsgroepen. In België blijft alles in Belgium Central (Brussel) als u dat kiest. De kost is ruw ± €20 per maand voor de kleine opstelling.

## Wat u vooraf nodig hebt

- Een Azure-abonnement, en een account voor wie de installatie uitvoert met de rol *Owner* op dat abonnement, en de Entra-rollen *Application Administrator* en *Groups Administrator*. Die laatste twee mag u achteraf weer intrekken.
- Een Entra-beveiligingsgroep voor de databasebeheerders.
- Een Windows-pc met PowerShell. De installer toont zelf hoe u de Azure CLI installeert.
- Voor *Laten tekenen*: een gedeeld postvak voor de code en de ondertekende PDF, en een postvak per gebruiker die uitnodigt (Exchange Online). Zie `docs\Mail.md` in de zip.
- Voor sommige opties (SharePoint-knop, uitnodigingen per e-mail) is toestemming van een beheerder voor Graph-permissies nodig. De installer probeert die te geven en zegt het als een beheerder ze achteraf moet geven.

De volledige checklist voor uw IT-beheerder zit in het pakket (`docs\CHECKLIST.md`).

### Wat zit er in de zip

| Onderdeel | Inhoud |
|---|---|
| `Install-QwiktaSign.ps1` | het installatieprogramma |
| `payload\` | de toepassing |
| `installer\` | de Azure-sjablonen en het databaseschema |
| `docs\CHECKLIST.md` | wat u vooraf nodig hebt en wat de uitrol doet |
| `docs\Mail.md` | mail instellen voor *Laten tekenen* |
| `docs\SharePoint.md` | de optionele SharePoint-knop |

## Installeren

1. Download de zip van de nieuwste release hieronder en pak hem volledig uit op een Windows-pc.
2. Typ `powershell` in de adresbalk van de uitgepakte map en druk op Enter.
3. Plak deze regel en druk op Enter:

   ```powershell
   Get-Content -Raw -Encoding UTF8 .\Install-QwiktaSign.ps1 | Invoke-Expression
   ```

4. Beantwoord de vragen. Bij elke vraag staat het voorstel tussen `[ ]`: Enter neemt het.
5. Voeg op het einde mensen toe aan de twee groepen in Entra ID. Daarna kunnen ze tekenen.

Rekent u op ongeveer 2 uur samen met uw IT-beheerder, vooral wachten op Azure.

## Bijwerken

De installer bewaart geen state. Download de nieuwste zip en voer hem opnieuw uit: wat er al staat blijft behouden, en de code en de database worden bijgewerkt. Lees de releasenotities van de versie eerst, vooral als die nieuwe rechten vraagt.

## Veiligheid

De installer draait met uw eigen rechten, in uw eigen abonnement. Niemand van buitenaf kan code in uw tenant zetten. U kunt alles in de zip vooraf nalezen.

## Licentie

De pakketten bevatten de broncode van Qwikta Sign onder de [Apache-licentie 2.0](https://www.apache.org/licenses/LICENSE-2.0): gebruik, pas aan en host het zelf. Geen garantie.

---

## English

Installers for **Qwikta Sign**, a simple tool for signing PDFs digitally. It runs entirely in **your own Azure subscription and your own Microsoft 365 tenant**; your documents never leave your environment. The latest version is under [Releases](../../releases).

**Features:** sign a PDF yourself (simple signature with your name, or optionally a qualified signature with a Belgian eID card and a card reader); let someone else sign through a personal link and a one-time e-mail code (simple signature with an audit report: it shows access to the e-mail address was checked, not the person's identity); audit trail and report; archive; optional SharePoint button. An electronic signature can be disputed, like a handwritten one: the audit report is evidence, not a guarantee.

**Install:** download the zip from a release, unpack it completely on a Windows PC, open PowerShell in that folder and run `Get-Content -Raw -Encoding UTF8 .\Install-QwiktaSign.ps1 | Invoke-Expression`. Answer the questions (Enter accepts the proposal). What you need beforehand is in `docs\CHECKLIST.md` inside the zip (documents are in Dutch). The installer keeps no state: run it again to update.

The packages contain the Qwikta Sign source under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0): use it, change it and host it yourself. No warranty.
