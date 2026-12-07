# Brand Discounts Manager

[English](#english) | [Italiano](#italiano) | [Español](#español)

## English

A WordPress and WooCommerce plugin for managing percentage discounts by product brand. From **WooCommerce → Sconti per Marchio**, an administrator can search and filter brands, apply or remove a discount, and recalculate active discounts manually or on a daily WP-Cron schedule.

### How it works

- Uses the `product_brand` taxonomy and applies discounts to published simple products and individual variations of variable products.
- Calculates each sale price from the product's regular price. The interface accepts percentages from 1 to 90.
- Applying or recalculating a discount changes the product's sale price and clears scheduled sale dates. Removing a brand discount clears the sale price; it does not restore an earlier sale.
- The administration interface includes brand search, filters, pagination, status and product counts. The daily recalculation hour is configurable and defaults to 03:00.

### Requirements and setup

- WordPress, WooCommerce and a brands implementation that supplies the `product_brand` taxonomy. The original documentation specified WordPress 5.0+ and WooCommerce 5.0+; these version ranges have not been independently tested here.
- Upload the plugin to `wp-content/plugins/brand-discounts-manager/`, activate it, and configure brands under **WooCommerce → Sconti per Marchio**.
- Test on a staging site and back up pricing data before applying discounts. WP-Cron execution depends on the site's scheduling setup.

### Considerations

- Existing sale prices and dates may be overwritten or cleared. Products belonging to multiple discounted brands may be processed more than once; no explicit stacking policy is defined.
- The admin page requires `manage_woocommerce`. AJAX handlers check a nonce but do not perform an explicit capability check in each handler; discount range validation is performed in the interface. Review authorization and server-side validation before production use.
- The plugin loads all matching published products for a brand in a single request; evaluate performance with large catalogs.

---

## Italiano

Plugin WordPress e WooCommerce per gestire sconti percentuali per marca. Da **WooCommerce → Sconti per Marchio** è possibile cercare e filtrare i marchi, applicare o rimuovere uno sconto e ricalcolare gli sconti attivi manualmente o con una pianificazione giornaliera WP-Cron.

### Come funziona

- Utilizza la tassonomia `product_brand` e applica gli sconti ai prodotti semplici pubblicati e alle singole variazioni dei prodotti variabili.
- Calcola il prezzo in offerta a partire dal prezzo di listino. L'interfaccia accetta percentuali da 1 a 90.
- L'applicazione o il ricalcolo dello sconto modifica il prezzo in offerta e rimuove le date di offerta programmate. La rimozione dello sconto cancella il prezzo in offerta senza ripristinare un'eventuale offerta precedente.
- Il pannello offre ricerca, filtri, paginazione, stato e numero di prodotti per marchio. L'ora del ricalcolo giornaliero è configurabile e predefinita alle 03:00.

### Requisiti e configurazione

- WordPress, WooCommerce e un sistema di marchi che fornisca la tassonomia `product_brand`. La documentazione precedente indicava WordPress 5.0+ e WooCommerce 5.0+; queste versioni non sono state verificate indipendentemente in questa revisione.
- Carica il plugin in `wp-content/plugins/brand-discounts-manager/`, attivalo e configura i marchi in **WooCommerce → Sconti per Marchio**.
- Prima di applicare sconti, verifica il funzionamento in staging ed esegui una copia dei dati relativi ai prezzi. L'esecuzione di WP-Cron dipende dalla configurazione del sito.

### Aspetti da valutare

- I prezzi e le date di offerte esistenti possono essere sovrascritti o cancellati. I prodotti associati a più marchi scontati possono essere elaborati più volte; non è definita una regola esplicita di cumulo.
- La pagina di amministrazione richiede `manage_woocommerce`. Le azioni AJAX controllano un nonce, ma non verificano esplicitamente le capacità in ogni handler; la validazione dell'intervallo dello sconto avviene nell'interfaccia. Verifica autorizzazioni e validazione lato server prima dell'uso in produzione.
- Il plugin carica tutti i prodotti pubblicati corrispondenti a un marchio in un'unica richiesta; valuta le prestazioni con cataloghi numerosi.

---

## Español

Plugin para gestionar descuentos porcentuales por marca en WordPress y WooCommerce desde **WooCommerce → Sconti per Marchio**. Permite buscar y filtrar marcas, aplicar o retirar descuentos y recalcularlos manualmente o mediante WP-Cron diario.

Los descuentos modifican el precio de oferta de productos simples y variaciones, y eliminan las fechas de oferta programadas. Al retirar un descuento no se recupera una oferta anterior. Antes de usarlo, comprueba los precios en un entorno de pruebas, realiza una copia de seguridad y revisa la autorización y la validación del servidor descritas en las secciones anteriores.

---

## Technical details / Dettagli tecnici

- Version in plugin header: `1.0.30`.
- WP-Cron hook: `bdm_daily_recalculate`; the schedule is registered on activation, rescheduled when the hour changes and cleared on deactivation.
- WordPress options: `bdm_cron_hour` and `bdm_discounts`. The repository does not include uninstall cleanup for these options.
- Authenticated AJAX actions: `bdm_get_brands`, `bdm_apply_discounts`, `bdm_recalculate_all`, `bdm_set_cron_hour`. The interface sends POST requests.
- Uses WooCommerce product methods and `wc_delete_product_transients()`; WP-Cron runs are logged when `WP_DEBUG` is enabled. CSS and JavaScript are embedded in the PHP file.

## Changelog

- 1.0.0 (2026-03-10): Initial version.
- 1.0.1 (2026-05-12): Minor fixes and interface improvements.
- 1.0.20 (2026-06-15): Manual recalculation and cron improvements.
- 1.0.30 (2026-07-17): Pagination improvements.

## License

The previous project documentation states GPL v2 or later.
