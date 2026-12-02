# Productietijgers – Leveranciersbank (prototype v2)

Een interne webshop voor evenementmateriaal. Hier staan alle leveranciers, hun prijzen en verzekeringswaardes bij elkaar, en vanuit de tool vraag je ook offertes aan.

## Wat het doet

- **Catalogus als webshop:** grote categorietegels (bouwhekken, dixies, podia, …). Per categorie zie je de productkaarten, eerst van **leveranciers waarmee we eerder werkten** en daarna van **nieuwe leveranciers**. Rechtsboven kun je sorteren op prijs, levertijd, ervaring, verzekeringswaarde of offertedatum.
- **Productpagina:** afmetingen, levering of zelf ophalen, transportkosten, opbouw, levertijd, voorraad, verzekeringswaarde, *wat vonden wij ervan* (bewerkbaar), een vergelijking met andere leveranciers en een knop **In winkelmandje**. Je kunt ook een echte productfoto uploaden.
- **Nieuwe aanvraag:** het winkelmandje komt hier binnen. De tool rekent alle combinaties door en geeft drie voorstellen: **goedkoopst**, **snelst leverbaar** en **beste voorstel**. Het beste voorstel blijft zo veel mogelijk bij de leveranciers die je zelf koos.
- **Projecten:** een verzekeringsoverzicht per leverancier, plus **offerteaanvraag-mails** die al zijn opgesteld. Een medewerker controleert elke mail, vinkt dat aan en keurt hem goed. Daarna kan de mail verstuurd worden.
- **Offerte inlezen:** je uploadt een PDF of foto, of plakt de tekst. Claude haalt de leverancier, regels, prijzen en verzekeringswaardes eruit. Jij controleert alles, waarna het in de catalogus komt.

## Gedeeld werken

In Claude gebruikt de pagina een gedeelde database. Iedereen met wie het artifact gedeeld is (rol *Contributor* of hoger) ziet dezelfde catalogus en projecten. Het winkelmandje is per persoon.

Buiten Claude, bijvoorbeeld via GitHub Pages, draait de pagina in **demo-modus** met voorbeelddata. Wijzigingen worden daar niet bewaard.

## Nog niet automatisch

- **Mails versturen:** dit gebeurt nu via *Open in mailprogramma* of *Kopieer tekst*, daarna markeer je de mail als verstuurd. Automatisch versturen na goedkeuring vraagt een gekoppelde Gmail- of Outlook-koppeling, of een eigen backend.

Alle leveranciers en prijzen zijn **verzonnen voorbeelddata**.
