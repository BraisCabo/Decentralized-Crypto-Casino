# MoreHuurwoningen.nl: analyse van de eigen plugins (geheugen)

Opgesteld op 2026-12-05 op basis van alleen-lezen onderzoek van de code op de site. Geen sleutels, tokens of klantgegevens in dit document.
Wat niet gelezen is, staat per onderdeel bij "Niet gelezen". "Werkt" betekent: volgens de code, niet live getest.

Site: WordPress, tabelprefix `xTx6h_`, CPT `woning`, taxonomie `plaats`, ACF PRO 6.6.2, Gravity Forms 3.2.3.1 (+ Stripe 7.0.1, User Registration 5.5.3, SMTP 2.3.6), Members, Code Snippets 4.1.1.

## 0. Samenvatting en conclusies

1. De enige plugin die als geheel op gratis feeds draait en echt werkt is **mhw-suite** (importmotor met bronnen: OGonline-JSON, Zig-portalen, Kolibri, Realworks, generieke feed, crawler). Dat is de basis om op voort te bouwen.
2. **Funda Studio** (module in mhw-superplugin) is Funda-specifiek: bronnen Apify/Piloterr/bestand zitten hard in de code, geen bronnenregister. Op 2026-12-05 faalde Apify met HTTP 403 (abonnement staat openbare actors niet toe) en Piloterr met HTTP 402 (tegoed op). Het bestand-pad werkt wel (2.853 regels: 1.433 geïmporteerd, 1.420 overgeslagen op prijsfilter max 2000).
3. Geen enkele plugin heeft een generiek register voor betaalde API's (OAuth, key in query/benoemde header, paginering, schema per bron, transformaties).
4. Dubbel werk: twee mechanismen die woningen offline halen (Funda `expire_*` en Verhuurd), twee schermen voor pakketdata (pakkettenplugin en suite), twee activatiepaden bij betaling (accountmotor en thema), twee Channable-feedbouwers (mhw-channable-feed en Funda Studio FeedWriter).
5. Tegenstrijdige pakketgegevens tussen plugins (zie sectie 6).

## 1. mhw-suite v1.9.8 (centrale beheeromgeving + woningimport)

### Architectuur
- `mhw-suite.php` laadt includes; `Plugin::boot` op `plugins_loaded` prio 40; één menu "MoreHuurwoningen" met tabs Dashboard, Klanten, Betalingen, Pakketten, Reacties, Woningen, Import, Teksten, Export, E-mail, Nieuwsbrief, Logboek, Systeem.
- `Bg` (class-bg.php): achtergrondwachtrij in optie `mhw_suite_bg_jobs`; start via niet-blokkerende POST naar admin-ajax (actie `mhws_bg`) + WP-Cron `mhw_suite_bg_cron` als vangnet; lock-transient `mhw_suite_bg_lock` (90 s), budget ±25 s per run. Prioriteit: dubbels/herstel 0, import/media 1, nofoto 2, scan/hercheck 3, rewrite 4, cleanup 5, seedscan 6. Daardoor kunnen rewrite/hercheck uitgehongerd raken zolang imports blijven lopen.
- Geen eigen databasetabellen; alles in opties en post-meta. Wel gebruikt: tabellen van mhw-email-marketing-pro.

### ImportEngine (class-import-engine.php, 1983 regels)
- Bronsoorten: `ogonline` (JSON, alleen huur en beschikbaar), `zig` (corporatieportalen), `kolibri` (ZIP/XML SiteLink), `realworks` (token als `rwauth`), `feed` (generiek JSON/XML/CSV), `crawler` (sitemap of lijstpagina + detailpagina: JSON-LD, Open Graph, XPath, regex).
- Bronrecord in optie `mhw_suite_import_sources`: naam, type, url, groep, notitie, email, status (publish/draft), actief, offline, fotos, details, token, gebruiker, wachtwoord, headers, methode, body, url_sjabloon, pad, patroon, xpath, koppeling, per_ronde, plus intern preset, eigen, laatste, makelaar_id, zig_kamers. Geheimen staan in platte tekst.
- Fetch: `wp_safe_remote_get/post`, timeout 30 s, 3 redirects, max 25 MB, gzip; auth: token = Bearer (realworks `rwauth`), Basic, extra headers. Robots.txt gecachet 6 uur; user agent `MoreHuurwoningenBot/1.0`.
- Velddoelen (optie `mhw_suite_import_settings` → `targets`): prijs→woning_huurprijs, straat, huisnummer, postcode, plaats, slaapkamers→woning_aantal_slaapkamers, kamers→woning_aantal_kamers, badkamers, oppervlakte→woning_woonoppervlakte, type, energielabel, bouwjaar, beschikbaar, email→woning_emailadresverhuurder, beschrijving→woning_beschrijving_lang, kort→woning_beschrijving_kort, latitude, longitude, status, aangebodensinds, inhoud, regio, bouw, parkeren, ligging, isolatie, dak, schuur, huurovereenkomst. Mapping via ALIASES (hardcoded) of `koppeling` ("doelveld = pad").
- Filters: `not_rental()` (verkoop, prijs boven 25.000, prijs onder 200, niet-woonbestemming); `save()` slaat records zonder titel, prijs of plaats over.
- Dubbelcontrole: `_mhw_import_key` (`bron_id:md5(...)`), `Ontdubbelen::find_existing`/`same()` (straat, plaats, prijs ±3%, m² ±3, kamers; ander huisnummer is nooit dubbel), foto-hash `_mhw_dhash`/`_mhw_dubbel_van`, wijzigingsdetectie `_mhw_import_hash`, handmatig bewerkt = `_mhw_import_handmatig`.
- Foto's/details: `process_photos()` (sideload, max_fotos 0-30, standaard 15, eerste foto = uitgelichte afbeelding en `woning_uitgelichteafbeelding`), daarna `publish_if_photo`; geen foto = concept met `_mhw_wacht_op_foto`. `process_details()` haalt detailpagina (robots, pauze), alleen met `details` aan.
- Offline: na complete niet-crawler-ronde met `offline` aan gaan posts met `_mhw_import_seen` ouder dan run-start naar concept met `_mhw_import_offline`. Crawlers hebben dit niet; `Ontdubbelen::hercheck` (elke 2 dagen) controleert bron-URL's (404/410, "verhuurd", "onder optie", redirect naar home) → concept met `_mhw_offline_reden`, `_mhw_check_tijd`.
- Anonimiseren (instelling `anoniem`=1): titel "Type Straat, Plaats"; huisnummers, e-mail, telefoon, links en makelaarsnamen uit tekst; huisnummer alleen in `_mhw_huisnummer`; originelen in `_mhw_orig_*`. `enrich()` vult status, aangebodensinds, parkeren, ligging, isolatie, dak, schuur, bouw, huurovereenkomst aan (`_mhw_aangevuld`).
- Presets: `ImportPresets::seed()` (VERSIE 4): ±50 handmatige bronnen (32 OGonline, Kolibri/Realworks/Huurwoningen/eigen feed placeholders, 7 crawlers, 7 Zig-portalen) + tot ±879 gescande makelaarssites uit `data/makelaar-bronnen.json` (id `mk-{domein}`, standaard concept en niet actief). Op de site staan 840 bronnen (836 actief).

### Opties en meta (selectie)
`mhw_suite_import_sources`, `mhw_suite_import_settings` (interval, max_fotos, alleen_huur, anoniem, blocked, targets), `mhw_suite_import_log` (400 regels), `mhw_suite_import_state` (crawler-wachtrij), `mhw_suite_import_seeded`, `mhw_suite_bg_jobs`, `mhw_suite_bg_log`, `mhw_suite_makelaar_scan(_aan)`, `mhw_suite_dubbel_*`, `mhw_suite_herstel_*`, `mhw_suite_veldfix_*`, `mhw_suite_rewrite_*` (+ eigen Anthropic-sleutel, alleen bestaan), `mhw_suite_nieuwsbrief_settings`, `mhw_suite_email_settings`, `mhw_suite_backup_pakketten`. Post-meta: `_mhw_import_key/_hash/_bron/_url/_seen/_handmatig/_fotos_wacht/_fotos_klaar/_detail_wacht/_offline`, `_mhw_wacht_op_foto`, `_mhw_aangevuld`, `_mhw_huisnummer`, `_mhw_orig_*`, `_mhw_dhash`, `_mhw_dubbel_van`, `_mhw_check_tijd`, `_mhw_offline_reden`, `_mhw_tekst_schoon`, `_mhw_herschrijf_wacht`, `_mhw_herschreven`, `_mhw_pdok_provincie`. Cron: `mhw_suite_import_cron`, `_import_bron`, `_import_media`, `_makelaar_scan_cron`, `_opschoon_cron`, `_rewrite_cron`, `_bg_cron`, `_dubbel_cron`, `_hercheck_cron`, `_veldfix_cron`, `_email_daily`. Eigen cron-schema's `mhw_1h/3h/6h/5min`. Externe doelen: de bronnen, robots.txt, PDOK Locatieserver, api.anthropic.com.

### Instelbaar in admin (tab Import)
Per bron alle bronvelden; globaal interval, max foto's, alleen huur, anoniem, geblokkeerde domeinen, doelvelden. Standaard geblokkeerd: funda.nl, fundainbusiness.nl, pararius, huurwoningen, kamernet, marktplaats, immoweb. Scherm "Instellingen & log" staat achter een aparte subtab.

### Bugs en beperkingen (uit de code)
1. `enrich()` zet `aangebodensinds` op de datum van vandaag vóór de hash → elk record zonder eigen datum telt dagelijks als gewijzigd; "aangeboden sinds" is onbetrouwbaar.
2. Foto's van bestaande woningen worden nooit ververst.
3. Crawlers hebben geen offline-logica (alleen hercheck).
4. `process_details` negeert token/Basic van de bron.
5. Geheimen in platte tekst; `hercheck` gebruikt `wp_remote_get` (niet "safe").
6. Geen: API-key in query/benoemde header als type, OAuth, paginering behalve `{pagina}` (max 50), schema/rate limit per bron, transformaties, doelvelden per bron.
7. `woning_regio` wordt zowel door import als door Opschonen/PDOK overschreven.
8. Menu-verwijzing naar `mhw-reacties-logbeheer` bestaat niet (plugin staat niet op de site).
9. Dode code in Kolibri-loop en `cron_media()`.

Niet gelezen: Ontdubbelen grotendeels, Opschonen deels, Rewriter, modules dashboard/klanten/betalingen/woningen/logboek.

### Overige modules (kort)
Pakketten bewerkt optie `mhp_compleet_2026_settings`; Betalingen leest Stripe-links-log en sessies van Accounts PRO; Nieuwsbrief schrijft GF-formulier 1 rechtstreeks in de tabellen van mhw-email-marketing-pro (zonder double opt-in); Reacties leest GF 8 en 9; Email stuurt activatie/verloopmails (standaard uit); Herschrijven via sjabloon of Anthropic API; geen Mollie; SiteFix zet meta description zonder SEO-plugin en gebruikt een Yoast-filter terwijl Rank Math niet actief is.

## 2. mhw-superplugin v1.5.0 (modules: Funda Studio, Verhuurd, Mailwachtrij, AI-mail)

- Modules in optie `mhwsp_modules`; Funda Studio laadt niet als de losse plugin (`MHFS_VERSION`) bestaat; Mailwachtrij draait altijd.

### Funda Studio
- Pijplijn: bron (Apify/Piloterr/bestand) → Normalizer (ALIASES, vereist funda.nl-URL) → ListingStore (`xTx6h_mhfs_listings`; statussen pending/ready/changed/imported/skipped/error/gone; hash) → Mapper (42 Channable-velden) → WoningImporter → FeedWriter (`uploads/mhw-funda-studio/channable-funda-<feed_key>.xml`, alleen `_mh_funda_source=1`).
- Opties: `mhfs_settings` (o.a. source_default, areas, apify_actor `haketa/funda-scraper`, apify_max_items, apify_max_charge_usd, piloterr_*, min_price, max_price, schedule_*, auto_import, post_status_new, author_id 2309, image_mode, max_images, import_batch, expire_*, feed_*, ai_on_import, create_makelaars), `mhfs_job` (één job tegelijk), `mhfs_history`, lock `mhfs_tick_lock`. Tabellen `mhfs_listings`, `mhfs_logs`, `mhfs_stats`. Cron `mhfs_tick` (elke minuut), `mhfs_daily`; AJAX-ticks en WP-CLI `wp funda-studio`.
- Sleutels (`apify_token`, `piloterr_key`) leesbaar in `mhfs_settings` (alternatief constanten).
- Geen Source-interface: Runner kiest met `switch`; nieuwe bron zonder code kan alleen via bestand (JSON/NDJSON/CSV) met velden die in ALIASES passen. FileSource herkent lijstsleutels `items/results/listings/data/woningen`, anders telt een object als één woning.
- Feitelijke toestand 2026-12-05: Apify 403 plan, Piloterr 402 tegoed; bestand 2.853 regels (1.433 geïmporteerd, 1.429 online; 1.418 "boven maximumprijs" bij max 2000 met reële prijzen tot €25.000, 2 "onder minimumprijs"); drie niet-woning-JSON's (package.json, output_schema.json, een Google-client-secret-bestand) zijn geüpload en als ongeldig afgewezen en verwijderd.
- Risico's: één job tegelijk, 402 stopt de job, dubbele tickers, gedeelde meta met oude Funda Sync, hardcoded author_id.

### Verhuurd
- Regels op `woning_status` (woorden "verhuurd", "vergeven"), leeftijdsregel (`age_rule`, `max_age_days`), brondpagina-controle, minimum `min_online` (op de site 6000). Optie `mhwvo_settings`, cron `mhwvo_tick`, meta `_mhwvo_date/_reason/_keep/_checked`. Op 2026-12-05 stond `age_rule` weer op 1 (opnieuw uitgezet naar 0). Overlap met Funda `expire_*`.

### Mailwachtrij
- `pre_wp_mail` op PHP_INT_MAX; vangt alle mail af; standaard 8 mails per 5 minuten; tabel `{prefix}mhwmq`, optie `mhwmq_settings`, cron `mhwmq_tick`.

### AI-mail
- IMAP → AI-indeling → concept of auto-antwoord (Claude via WordPress AI-client of Anthropic); tabel `mhwam_log`, optie `mhwam_settings`, cron `mhwam_tick` (5 min); IMAP-wachtwoord en API-sleutel AES-256-CBC versleuteld met `wp_salt('auth')`; klantcontext naar externe AI (AVG).

Niet gelezen: ai-mail imap/mime/knowledge/admin, verhuurd beheer-klasse.

## 3. Accounts, abonnementen en betalingen

### morehuur-accounts-abonnementen-pro v4.5.2
- Engine `HVV_Account_Activatie_Superdeluxe` (±4800 regels, uit een snippet overgenomen), klantportaal `MHW_WordPress_Portal_20261112`, Stripe-betaallinks (webhook `POST /wp-json/mhw-accounts/v1/stripe-webhook`, HMAC, alleen eenmalige betalingen).
- GF-formulier 3 = registratie+betaling, 4 = verlenging; veld 2 e-mail, 5 pakket, 9 gebruikers-ID. Hooks o.a. `gform_post_payment_completed`, `gform_ideal_fulfillment` (legacy), `gform_user_registered`, `gform_activate_user`, `wp_login`.
- User meta: `gebruiker_registratiedatum`, `gebruiker_verloopdatum` (Ymd), `abonnement_status`, `abonnement_pakket`, `abonnement_verloopdatum`, `abon_actief` e.a. Tabel `{prefix}hvv_account_logs`; opties `hvv_acc_superdeluxe_*`, `mhw_accounts_pro_stripe_sessions`, `mhw_accounts_pro_stripe_links_log`, `mhw_accounts_pro_stripe_whsec` (alleen bestaan), `mhw_ap4_email_templates`.
- Duur volgens engine: Basic 1 mnd, Silver 3, Gold 4, Premium 1, Exclusive 7 dagen (28 bij oude entries).
- Geen Members-koppeling; Pronamic/Mollie alleen via legacy hook (uitfaseren).

### morehuurwoningen-pakketten v4.0.0
- Optie `mhp_compleet_2026_settings`; shortcodes `[mh_pakketten]`, `[mh_pakketten_compleet]`; routeert naar `/registreren/?pakket=<code>` of Stripe-betaallink (`stripe_ready()`). Prijzen: Basic 29,95 (actie 24,95), Zilver 79,95 (59,95), Gold 119,95 (99,95), Premium 299,95 (229,95); actieperiode 2026-11-01 t/m 2026-12-31.

### mhv-central-pages v3.1.0
- Shortcodes `[mhv_betaalfoutpagina]`, `[mhv_account_geannuleerd]`, `[mhv_account_bericht]`; geen betaallogica; ACF-locatieregel mogelijk ongeldig.

### mhw-premium-ai v1.0.0
- AI-woningzoeker (Premium): tabel `{prefix}mhw_pai_matches`, optie `mhw_pai_settings` (testmodus standaard aan, 3 maanden), REST `mhw-pai/v1`, cron `mhw_pai_daily`, Anthropic API, matchgarantie 5 matches in 14 dagen (geen automatische terugbetaling), `grant()` niet idempotent, AVG-risico.

### Afwijkingen die jij moet beslissen
- Premium-duur: 1 maand (engine, pakkettenplugin, thema) vs 3 maanden (Stripe-links, AI-plugin) vs 7 dagen (oude docs).
- Gold-prijs: 89,85/89,95 (engine/docs) vs 119,95 met actie 99,95 (pakkettenplugin). Stripe-link-fallback mist 9995 en 22995.
- Tweede activatiepad in het thema (`mhv_stripe_apply_paid_entitlement`, `update_abonnement`) naast de engine (verlengt niet vanaf bestaande einddatum).
- Premium-knop kan naar `/woningbemiddeling-aanvragen/` wijzen i.p.v. registratie.

## 4. E-mailmarketing, logs, herstel en video

- **mhw-email-marketing-pro 2.2.0**: contacten/lijsten/campagnes/templates; tabellen `mhw_email_subscribers/_lists/_subscriber_lists/_campaigns/_events`; opties `mhw_email_pro_settings_v2` e.a. Instellingen (from, reply-to, batch_size, consent, GF-mapping) worden opgeslagen maar niet gebruikt bij verzenden; open-tracking niet ondertekend; herhaalde aanmelding zet actieve abonnee op pending; mailwachtrij beperkt tot 8 per 5 min (1000 mensen ≈ 10 uur).
- **mhw-adminlogs-backups 2.2.0**: logtabel `reacties_admin_log` + snapshots (`mhw_admin_log_snapshots`, `_rows`); `verify_tables()` op elke admin-request; "Importeer oude logs" niet idempotent; geen echte site-back-up.
- **mhw-herstelcentrum 1.0.0** (inactief): read-only diagnose; veilig te verwijderen na onderzoek.
- **mhw-video-creator 3.0.0**: browser-videostudio, CPT `mhvc_project`, REST `mhvc/v1`, geen externe betaalde diensten; `/img`-proxy voor `edit_posts`; auteursrecht op foto's; gebruik onbekend.

## 5. Open vragen
- Welke plugins schrijven nog naar `woning` naast de suite (WPIE/WP All Import, dutch-housing-scraper, Funda Studio)? Zie sectie 7.
- Welke betaalde API's moeten ondersteund worden, met welk authenticatietype?
- Mogen klantgegevens naar externe AI (AVG, verwerkersovereenkomst)?

## 6. Ontwerp: één instelbaar bronnenregister (bouwen op mhw-suite)
1. Reparaties eerst: hash-bug `aangebodensinds`, `process_details` met auth, offline-logica voor crawlers.
2. Per bron: authenticatieblok (geen, bearer, basic, key in header met vrije naam, key in query met vrije naam, rwauth, OAuth2 client-credentials); geheimen buiten platte optie (constante of versleuteld).
3. Verzoekblok: methode, body, headers, paginering (`{pagina}`, offset+limit, cursor, volgende-link), pauze, rate limit.
4. Responsblok: formaat (JSON/XML/CSV/ZIP), lijstpad, id-pad, test-met-1-record.
5. Mappingblok met transformaties en standaardwaarden per veld.
6. Beleidsblok: huur/koop, prijsdrempels, status, foto-strategie, offline-strategie, anoniem.
7. Planning per bron; logging per bron en per record.
8. Leverancierssjablonen (Apify, Piloterr, enz.) als kloonbare presets. Funda wordt een voorinstelling, niet de kern (`_mhw_source`/`_mhw_source_id` i.p.v. `_mh_funda_*`).
9. Bulkbewerken van woningen met regels ("als X dan Y") met voorbeeld en back-up.

## 7. Woningdata-plugins

Niet gelezen: render-code en admin-HTML van enkele plugins (zie per plugin), runtime-staat en welke plugins actief zijn.

### mhw-channable-feed v1.3.0
- Bouwt elk uur in stappen van 250 woningen `uploads/ChannableXML5.xml` (`<wpiedata><item>`, 27 vaste velden `META_FIELDS`) en `facebook-catalogus.xml` (Meta-RSS). Bestand wordt pas vervangen als XML geldig is, er woningen in zitten en de veiligheidsrem (minder dan 50% van vorige keer bij meer dan 200) niet afgaat. MH-ID's blijven stabiel (`_mhw_cf_id`, versie `_mhw_cf_versie`; ID `MH-` + 5 hex uit `md5('mhw-cf-'.id)`; eerste keer worden ID's uit de oude feed overgenomen).
- Optie `mhw_cf_settings` (alles in admin): bestand, max_fotos 12, min_eigen 3, opvullen, logo_url, extra_velden, overslaan_zonder_foto/prijs, veiligheid, site_opschonen, fb_aan, fb_max 50, fb_bestand, stadfilter (per stad max en prijsrange), ander_max/min/max_prijs, volgorde. Overig: `mhw_cf_state`, `mhw_cf_report`, `mhw_cf_lock`. Cron `mhw_cf_start` (uurlijks), `mhw_cf_batch`.
- Hardcoded: veldenlijst, batch 250, makelaar-regexen, foto-filterregex, minimale afmeting 300x200, verhouding 0,4-2,2, Facebook-merkwaarden.
- Risico's: publiek XML bevat `imagespath` met absolute serverpaden; `site_opschonen` (standaard aan) wijzigt de publieke site (the_content, titels, SEO-beschrijving, galerijen); foto-regex breed; zin-gooi-filter bij "contact"/NVM.
- Overlap: vier feedbouwers (deze, `MHW_WPIE_Feed`, Funda Studio FeedWriter, dhs-feed) met verschillende ID-schema's.

### dutch-housing-scraper v1.1.0
- Bronnenbeheer (28 profielen) en import naar een eigen CPT `dhs_listing` (concept), niet naar `woning` en niet in de ACF-velden; eigen feed `?dhs_feed=1&key=...`. Invoer: JSON/XML-feed-URL, max 10 detail-URL's, Octoparse-CSV/JSON/XML-upload (5 MB, 500 rijen). Geen cron, geen auth-headers, geen paginering, redirects uit (`redirection=0` → HTTP 301-fouten), limiet 2 MB. Herimport zet bestaande items terug op draft. Hardcoded auteur 2309.
- Conclusie: dubbel met mhw-suite ImportEngine en schrijft nooit naar de woningen die de site toont. Alleen nuttig voor Octoparse-CSV-upload.

### mhw-wpie-exportbeheer v3.2.0
- Haakt op WP Import Export Lite (filters `wpie_export_*`): fotobeheer (opvulfoto's), titel (max 60) en beschrijving genereren, lege ACF-velden herstellen uit tekst, eigen feedbouwer `MHW_WPIE_Feed` (XML/CSV, `/?mhw_feed=<sleutel>`, 27 kolommen instelbaar, ID = post-ID met voorvoegsel). Opties `mhw_wpie_export_*`, `mhw_wpie_feed_settings`, `mhw_wpie_missing_fields_repair_version/_offset`. Back-up `_mhw_wpie_original_field_values` wordt ook door mhw-suite Tekstfilter gebruikt. PDOK Locatieserver voor postcode (gratis).
- Risico's: `get_post_metadata`-filter (11 sleutels) doet eigen SQL per aanroep, ook op de publieke site (N+1); reparatiebatch loopt opnieuw bij elke versiebump en schrijft echte meta; feedbouw schrijft terug naar woningmeta; mhw-suite roept `MHW_WPIE_Exportbeheer::page()` aan, dus niet verwijderen zonder suite aan te passen.

### mhw-regio-provincie
- Berekent `woning_provincie` en `woning_regio` uit postcode+plaats bij opslaan (`save_post_woning` prio 25) en in batches (250); taxonomieën `provincie`, `regio`, `plaats`. Geen opties; 12 provincies en postcodetabel hardcoded. Schrijft letterlijk "Onbekend" zonder bruikbare postcode (komt zo in de feeds). mhw-suite gebruikt `hvv_rp_*` functies.

### mhw-woningenbeheer
- Adminpagina "Huurprijzen & locaties": filters, rijbewerking, bulk provincie/regio (AJAX 100), bulk huurprijsverhoging (vast of percentage, niet-idempotent), plaatsregels (`mhv_wb_city_rules_v1`, 21 defaults), instellingen `mhv_wb_settings_v1` (`default_region` wordt niet gebruikt), log `mhv_wb_logs_v1`. Werkt alleen de ACF-meta bij, niet de taxonomieën.

### Gedeelde velden en botsingen
- `woning_huurprijs` (+ aliassen `huurprijs`, `price`, `rental_price`), `woning_plaats/_postcode/_straat`, `woning_provincie/_regio` (drie schrijvers: regio-provincie, woningenbeheer, wpie-exportbeheer; laatste wint), kamers/m²/type/energielabel/bouwjaar/beschikbaar/aangebodensinds, beschrijving kort/lang, `woning_status`, `woning_uitgelichteafbeelding`. Gedeelde interne meta: `_mhw_wpie_original_field_values`, `_mhw_huisnummer`, `_mhw_import_*`, `_mhw_cf_id` vs `_mhw_export_id_versie`.

### Conclusies
- Eén feedbouwer per kanaal (Marktplaats/Channable: mhw-channable-feed vanwege MH-ID-continuïteit).
- dutch-housing-scraper uitzetten of alleen voor Octoparse-upload.
- Aanbevolen reparaties: `imagespath` uit publiek XML, `site_opschonen` uit of instelbaar, "Onbekend" niet schrijven, woningenbeheer ook taxonomieën, `get_post_metadata`-filter beperken tot admin/export.
