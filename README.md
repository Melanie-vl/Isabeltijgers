# Productietijgers – Leveranciers & verzekeringstool (prototype)

Een klikbaar prototype van een interne tool voor Productietijgers. Hiermee kun je:

1. **Een aanvraag samenstellen als in een webshop.** Je kiest aantallen, bijvoorbeeld 100× bouwhek, 50× dixie, 1× podium 6×4 en 1× poort, en vult een budget en eventueel de datum van het evenement in.
2. **De 3 beste opties krijgen** op basis van offertes van eerdere leveranciers:
   - **Goedkoopst**: laagste totaalprijs, inclusief transportkosten per leverancier.
   - **Snelst leverbaar**: kortste levertijd. De traagste leverancier in de mix bepaalt de levertijd.
   - **Beste voorstel**: een afweging van prijs, levertijd, betrouwbaarheid, aantal leveranciers en hoe recent de prijzen zijn.
3. **Per voorstel de te verzekeren waarde zien** en er met één klik een **project** van maken, met een verzekeringsoverzicht per leverancier dat je kunt afdrukken.
4. **Offertes inlezen.** Je plakt de tekst van een offerte, controleert de herkende regels en slaat ze op. Daarmee groeit de catalogus.
5. **De catalogus bekijken en exporteren** als CSV, als basis voor de gedeelde Google Sheet.

> ⚠️ Alle leveranciers, prijzen en verzekeringswaardes zijn **verzonnen voorbeelddata**.

## Bekijken

Open `index.html` in een browser. Er is geen installatie nodig.

Online zetten via **GitHub Pages**: ga naar *Settings → Pages → Branch: main / root*. De tool staat dan op `https://<gebruikersnaam>.github.io/<repo-naam>/`.

Gegevens worden in dit prototype alleen in de eigen browser opgeslagen (localStorage). Collega's zien elkaars wijzigingen dus nog niet.

## Van prototype naar echte tool

| Onderdeel | Prototype | Echte versie (voorstel) |
|---|---|---|
| Data | Vast in de code + browseropslag | Gedeelde **Google Sheet** (tabbladen *Leveranciers*, *Artikelen*, *Aanbod*, *Projecten*) of een database die met de Sheet synchroniseert |
| Inloggen | Geen | Inloggen met Google Workspace-account van kantoor |
| Offerte inlezen | Eenvoudige tekstherkenning | **AI** leest PDF's of mails uit, bijvoorbeeld automatisch via **Zapier** zodra een offerte binnenkomt; een mens keurt goed |
| Combinaties | Eén leverancier per artikel | Ook aantallen verdelen over meerdere leveranciers, beschikbaarheid per datum, kortingen bij grote aantallen |
| Verzekering | Overzicht op scherm/print | Export naar PDF of mail naar de verzekeraar, waarschuwing bij verouderde waardes |

### Datamodel (zo kan de Google Sheet eruitzien)

- **Leveranciers**: id, naam, contact, transportkosten, betrouwbaarheid (1–5)
- **Artikelen**: id, standaardnaam, categorie, synoniemen (bijv. "Heras", "bouwhek 350 cm")
- **Aanbod**: leverancier, artikel, prijs per stuk, verzekeringswaarde per stuk, levertijd (werkdagen), max. voorraad, offertedatum, link naar offerte-PDF
- **Projecten**: naam, datum, budget, gekozen regels, totaal, verzekerde waarde

Het belangrijkste werk vooraf is een **vaste lijst met standaardartikelen**. Alleen dan kan de tool offertes van verschillende leveranciers met elkaar vergelijken.

### Hoe de "3 beste opties" worden berekend

Voor elk artikel zoekt de tool de leveranciers die genoeg voorraad hebben en op tijd kunnen leveren. Daarna rekent de tool alle combinaties door. Per combinatie telt hij de artikelprijzen op, plus één keer de transportkosten per leverancier. Uit de combinaties binnen het budget kiest hij de goedkoopste en de snelste. De "beste" krijgt een score: 40% prijs, 20% levertijd, 25% betrouwbaarheid, 15% zo min mogelijk leveranciers, met een aftrek voor prijzen die ouder zijn dan 12 maanden. Zie de functie `zoek()` in `index.html`.
