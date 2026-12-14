# Amazon listing upload: preflight before publishing

This worksheet is for operators preparing new Amazon listings or attaching an offer to an existing ASIN. It is not a promise of listing acceptance. Start with one authorized seller account, one marketplace and one SKU. No live product data is needed to rehearse the process.

## Demonstration dataset (fictional)

| SKU | Catalog evidence | Product data | Proposed decision |
| --- | --- | --- | --- |
| DEMO-EXISTING | A matching ASIN is expected but must be verified | condition, quantity, price | Verify the exact catalog match and eligibility; consider offer-only |
| DEMO-NEW | No verified match yet | title and brand present; dimensions unknown | Retrieve product type requirements; do not invent dimensions |
| DEMO-HOLD | Identifier conflicts with supplier description | incomplete evidence | Hold; resolve identity before submitting |

These SKU labels are examples, not real Amazon identifiers. Supply actual authorized data only inside your own connection.

## Read-only preparation

1. Select the seller account and marketplace with `list_clients`. Check the SKU against `get_listing` so you do not accidentally replace an existing listing.
2. Use `search_catalog` with verified identifiers or search terms; distinguish exact matches from candidates. Check eligibility where supported and in Seller Central if needed. No match is not proof that a new ASIN is allowed.
3. For a new product, use `get_product_types` with the applicable type and locale to obtain required attributes and allowed enum values. Mark missing supplier facts as missing.
4. Return a per-SKU preflight table: catalog match, offer-only/new/hold decision, required fields, present fields, missing evidence, restriction status and proposed next step.

## Optional Amazon validation, not publication

Where the connected tool exposes it, `create_listing` accepts `product_data.validate_only: true` for Amazon's validation preview. Confirm that this flag is present before calling; stop if validation is unavailable or the host requests authorization for an actual write. Do not retry with the flag removed. For an offer-only listing, the documented `requirements: "LISTING_OFFER_ONLY"` requires the verified existing ASIN. A successful validation does not guarantee acceptance after submission.

`create_listing` is a PUT and can replace listing data. Never use it to overwrite an existing SKU just to test. No production write or bulk feed should follow a preflight automatically. If separately requested and supported, review the exact before/after, identifiers, price, quantity, required fields and scope; approve only the intended action. If a feed is returned, `check_feed_status` can help inspect processing; verify the final listing and issues after processing.

## Copy a prompt

**EN:** For my selected seller account and marketplace, preflight the supplied SKUs. Verify existing listings and catalog identity, retrieve product-type requirements and list missing or unsupported attributes. Classify each SKU as existing-ASIN offer, new-listing candidate or hold. Do not submit, replace or update any listing or feed; do not invent product facts. Return an evidence table and the next validation step.

**IT:** Per il seller e il marketplace selezionati, controlla gli SKU prima del caricamento. Verifica listing esistenti, identità di catalogo e requisiti del tipo prodotto. Distingui offerta su ASIN esistente, candidato a nuova scheda e da bloccare. Non inviare, sostituire o aggiornare listing o feed; non inventare dati prodotto. Restituisci evidenze, attributi mancanti e prossima verifica.

**DE:** Prüfe die angegebenen SKUs vor dem Upload für das gewählte Verkäuferkonto und den Marktplatz. Verifiziere vorhandene Listings, Katalogidentität und Pflichtattribute. Trenne Angebote zu bestehenden ASINs, mögliche neue Listings und Fälle zur Klärung. Nichts senden, ersetzen oder ändern; keine Produktdaten erfinden. Liefere Belege, fehlende Angaben und den nächsten Prüfschritt.

**FR:** Vérifie les SKU avant leur mise en ligne pour le compte vendeur et la marketplace sélectionnés. Contrôle les fiches existantes, l'identité catalogue et les attributs obligatoires. Distingue offre sur ASIN existant, nouvelle fiche possible et cas à bloquer. Ne soumets, ne remplace et ne modifie rien ; n'invente aucune donnée produit. Rends les preuves, les données manquantes et l'étape suivante.

**ES:** Revisa los SKU antes de publicarlos para la cuenta de vendedor y el marketplace seleccionados. Comprueba los listings existentes, la identidad de catálogo y los atributos obligatorios. Distingue oferta sobre ASIN existente, posible listing nuevo y caso pendiente. No envíes, reemplaces ni modifiques listings o feeds; no inventes datos del producto. Devuelve evidencias, campos pendientes y el siguiente paso de validación.

## Measure the first session

Record the number of SKUs classified with evidence, missing fields correctly identified and time spent versus the manual process. Do not report revenue or time savings until measured. If a listing already has issues, use the [listing recovery worksheet](listing-recovery.md).

[Start an evaluation](https://vendooly.com/signup.html?lang=en&utm_source=github&utm_medium=docs&utm_campaign=activation&utm_content=listing-upload-preflight-20261214) · [Current pricing](https://vendooly.com/pricing.html)
