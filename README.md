# Qwikta Sign: releases

Hier staan de installatiepakketten van **Qwikta Sign**, een eenvoudige tool om PDF's digitaal te ondertekenen. Betaal voor wat je tekent, niet voor wie er tekent.

Qwikta Sign draait volledig in **uw eigen Azure-abonnement en uw eigen Microsoft 365-tenant**. Uw documenten verlaten uw omgeving niet.

*English: see [below](#english).*

## Wat kan het

- **Zelf tekenen:** een PDF uploaden, het handtekeningvak plaatsen en de ondertekende PDF downloaden. Met uw naam (eenvoudige elektronische handtekening, SES) of met de Belgische eID-kaart en een kaartlezer (gekwalificeerde handtekening, QES).
- **Iemand laten tekenen:** een PDF naar een klant of collega sturen. Die tekent in de browser, zonder account, na een eenmalige code per e-mail. Dit is een eenvoudige handtekening (SES) met een auditrapport: het toont dat de ontvanger toegang had tot het e-mailadres, niet wie die persoon is.
- **Auditspoor en auditrapport** per document, met een tijdstempel.
- **Archief** per gebruiker en een **controlepagina** voor collega's.
- Optioneel: de knop *Ondertekenen met Qwikta* in SharePoint.

Een elektronische handtekening kan, net als een handgeschreven handtekening, betwist worden. Het auditrapport is bewijsmateriaal, geen garantie.

## Installeren

1. Open [**Releases**](../../releases/latest) en download het bestand `qwikta-sign-installer-<versie>.zip` van de nieuwste release.
2. Pak de zip volledig uit op een Windows-pc, bijvoorbeeld op het bureaublad.
3. Open in Verkenner de uitgepakte map, typ `powershell` in de adresbalk en druk op Enter.
4. Plak deze regel in het venster dat opent en druk op Enter:

   ```powershell
   Get-Content -Raw -Encoding UTF8 .\Install-QwiktaSign.ps1 | Invoke-Expression
   ```

5. Beantwoord de vragen. Bij elke vraag staat het voorstel tussen `[ ]`: druk op Enter om het te nemen.
6. Op het einde staan het adres van de site en de twee groepen. Voeg in Entra ID mensen toe aan die groepen; daarna kunnen ze tekenen.

De installer bewaart geen state: u kunt hem opnieuw uitvoeren om te updaten of te herstellen.

## Wat u vooraf nodig hebt

De volledige lijst staat in de zip, in `docs\CHECKLIST.md`. In het kort:

- een **Azure-abonnement** en een account met de rol *Owner* daarop, plus de Entra-rollen *Application Administrator* en *Groups Administrator* (tijdelijk);
- een **Microsoft 365-tenant** waarvan de gebruikers Qwikta Sign gebruiken;
- voor *Iemand laten tekenen*: een **gedeeld postvak** voor de code en de ondertekende PDF, en een postvak per gebruiker die uitnodigt (Exchange Online). Zie `docs\Mail.md` in de zip;
- een Windows-pc om de installer op uit te voeren.

De uitrol duurt ongeveer 2 uur als dit klaarstaat.

## Wat zit er in de zip

| Onderdeel | Inhoud |
|---|---|
| `Install-QwiktaSign.ps1` | het installatieprogramma |
| `payload\` | de toepassing |
| `installer\` | de Azure-sjablonen en het databaseschema |
| `docs\CHECKLIST.md` | wat u vooraf nodig hebt en wat de uitrol doet |
| `docs\Mail.md` | mail instellen voor *Iemand laten tekenen* |
| `docs\SharePoint.md` | de optionele SharePoint-knop |

## Versies

Een versie heeft de vorm `MAJOR.MINOR.PATCH`, bijvoorbeeld `1.0.0`. We bewaren de nieuwste release van de drie hoogste hoofdversies.

---

## English

Installers for **Qwikta Sign**, a simple tool for signing PDFs digitally. It runs entirely in **your own Azure subscription and your own Microsoft 365 tenant**; your documents never leave your environment.

**Features:** sign a PDF yourself (simple signature with your name, or a qualified signature with a Belgian eID card and a card reader); let someone else sign through a personal link and a one-time e-mail code (simple signature with an audit report: it shows access to the e-mail address was checked, not the person's identity); audit trail and report with a timestamp; archive; a check page; optional SharePoint button. An electronic signature can be disputed, like a handwritten one: the audit report is evidence, not a guarantee.

**Install:**

1. Download `qwikta-sign-installer-<version>.zip` from the [latest release](../../releases/latest) and unpack it completely on a Windows PC.
2. In File Explorer open the unpacked folder, type `powershell` in the address bar and press Enter.
3. Paste this line and press Enter, then answer the questions (press Enter to accept the proposal):

   ```powershell
   Get-Content -Raw -Encoding UTF8 .\Install-QwiktaSign.ps1 | Invoke-Expression
   ```

What you need beforehand is in `docs\CHECKLIST.md` inside the zip (documents are in Dutch). The installer keeps no state: run it again to update or repair.
