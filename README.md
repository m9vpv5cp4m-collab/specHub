# Vaduz Spec Hub

**Enter product specifications once, deliver them in every retailer's format.**

Spec Hub is a prototype web app by team Vaduz (TUM / UnternehmerTUM Startup Launchpad). It helps quality managers at food manufacturers who today re-type the same product data into every retailer's own specification portal or template.

![Product list](screenshots/products.png)

## What it does

- **Product master data:** store each specification once (36 fields: legal name, ingredients, allergens, nutrition, origin, shelf life, packaging, certificates, microbiology, QM contact) and see how complete it is.
- **Excel import:** upload an existing Excel specification and the fields are recognised automatically.
- **Retailer formats:** four sample formats (two web portals, one Excel template, one GDSN-style data pool) with a mapping from each retailer field to the master data.
- **Create a specification:** choose a product and a retailer; fields are filled automatically, missing values are highlighted with hints, and customer-specific values (e.g. remaining shelf life at delivery, pallet data) are saved per retailer and reused.
- **Review and approval:** nothing leaves the company without a person confirming it; the approver and the time are stored.
- **Delivery:** portal fill-in help with copy buttons, Excel/CSV download, or a data pool file (JSON).
- **Status tracking:** approved, sent, accepted or changes requested, plus a simulated retailer view.

![Creating a specification](screenshots/specification.png)

## How to run it

No installation is needed.

1. Download `index.html`.
2. Open it with a double-click in Chrome, Edge or Firefox. It also works offline.

Or open it directly via GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/root`).

The app starts with fictional sample data. All data is stored only in your browser (localStorage). Under **Händlerformate** you can download a backup, load a backup, or reset to the sample data.

## Status and limitations

- This is a prototype for a university course, not a production system.
- Retailers A–D, the company "Muster Fischfeinkost GmbH" and all product data are **fictional samples**. Real retailer formats are the next step.
- There is no connection to real retailer portals or data pools: Spec Hub creates the files and copy templates, uploading them is done by the user.
- The user interface is in German, as the first target group is German food manufacturers.

## Background

Interviews with a quality manager and a sales executive of a food manufacturer showed that every retailer uses its own specification tool, that data is entered by hand, and that the back-and-forth until both sides are satisfied takes a lot of time. In an internal test, transferring a 28-field specification with a field mapping took 57% of the time of manual re-typing, and 92% instead of 76% of the available fields were transferred correctly.

## Third-party software

Includes [SheetJS Community Edition](https://sheetjs.com) 0.18.5 (Apache License 2.0) for reading and writing Excel files.

---

**Deutsch, kurz:** Spec Hub speichert Produktspezifikationen einmal und füllt daraus automatisch die Formate verschiedener Händler (Portal, Excel, Datenpool). `index.html` herunterladen und im Browser öffnen, keine Installation nötig. Alle Daten sind fiktive Beispieldaten und bleiben im Browser.
