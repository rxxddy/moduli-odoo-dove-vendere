# Dove vendere e comprare moduli Odoo in Europa

![Dove vendere e comprare moduli Odoo](banner.png)

Un confronto tra i canali di vendita dei moduli Odoo, per chi li sviluppa e per le aziende che li comprano. Ogni dato ha la sua fonte. Le correzioni sono benvenute come pull request.

Ultimo controllo: dicembre 2026.

## Per chi vende

| | Odoo Apps | OCA | Artificers' Guild of Karakorum | Sito proprio |
|---|---|---|---|---|
| Commissione | 30% a Odoo S.A. | gratis, solo open source | 0% | solo il fornitore di pagamento |
| Regola sul prezzo | uguale o inferiore a ogni altro canale | n/d | nessuna | nessuna |
| Chi gestisce l'IVA | Odoo S.A. vende al cliente | n/d | Polar, merchant of record | tu, o un merchant of record scelto da te |
| Revisione prima della pubblicazione | controlli tecnici di Odoo | revisione tra pari su GitHub | una persona legge ogni rilascio, più scansioni automatiche | nessuna |
| Demo prima dell'acquisto | no | runboat per molti repository | demo dal vivo per alcuni moduli | quello che costruisci tu |
| Gestore e server | Odoo S.A., Belgio | OCA, su GitHub | gestito dall'Italia, server in Spagna (UE) | tuoi |

Fonti: [linee guida vendor di Odoo Apps](https://apps.odoo.com/apps/vendor-guidelines), [FAQ di Odoo Apps](https://apps.odoo.com/apps/faq), [OCA](https://odoo-community.org/), [karakorum.dev/sell](https://karakorum.dev/sell/), [commissioni Polar](https://polar.sh/docs/merchant-of-record/fees).

### La regola del prezzo, in pratica

Su Odoo Apps il prezzo deve essere uguale o inferiore a quello che chiedi altrove, sconti compresi. Non puoi mettere il modulo a 100 € sullo store e a 70 € sul tuo sito per girare al cliente il risparmio sulla commissione. Puoi stare su più marketplace, ma non vendere a meno che su Odoo Apps.

### L'IVA quando vendi a privati nell'UE

Se vendi software a consumatori di altri Paesi UE, l'IVA si applica con l'aliquota del Paese del cliente, sopra la soglia di 10.000 € annui di vendite a distanza in tutta l'UE. Ti serve il regime OSS e una dichiarazione trimestrale ([Agenzia delle Entrate, OSS](https://www.agenziaentrate.gov.it/portale/web/guest/schede/dichiarazioni/dichiarazione-iva-oss)). Con un merchant of record come Polar, il venditore legale verso il cliente è Polar, che incassa e versa l'IVA al posto tuo.

### Odoo Online non installa moduli di terzi

Chi usa Odoo Online (la versione SaaS) non può installare moduli di terzi a pagamento, tranne i moduli di soli dati ([FAQ](https://apps.odoo.com/apps/faq)). I tuoi clienti sono su Odoo.sh o on-premise. Scrivilo nella pagina del modulo: ti risparmi richieste di rimborso.

## Per chi compra

![Demo dal vivo di un modulo su karakorum.dev](demo.jpg)

- **Odoo Apps**: la scelta più ampia, qualità molto variabile. Leggi le recensioni, guarda la data dell'ultimo aggiornamento e prova su una copia del database. I rimborsi seguono la [policy di Odoo](https://apps.odoo.com/apps/refund-policy).
- **OCA**: gratuito e revisionato dalla comunità, ma serve qualcuno che lo installi e lo mantenga. Controlla che esista per la tua versione.
- **Artificers' Guild of Karakorum**: meno moduli, ogni rilascio letto da una persona, alcuni con una demo dal vivo da usare prima di pagare. L'acquisto comprende le versioni future. Pagamento con carta tramite Polar o con bonifico.
- **Direttamente da un partner**: va bene se lo conosci. Chiedi il codice sorgente, la licenza per iscritto e chi lo mantiene dopo l'avvio.

## Prima di comprare un modulo

1. Controlla che supporti la tua versione esatta (17.0, 18.0, 19.0) e l'edizione (Community o Enterprise).
2. Guarda `depends` nel manifest: ogni dipendenza è un'altra cosa da aggiornare.
3. Installalo su una copia della produzione, mai prima in produzione.
4. Chiedi cosa succede al prossimo aggiornamento di versione e chi paga il porting.

Una checklist per chi pubblica moduli è in [checklist-rilascio-modulo-odoo](https://github.com/rxxddy/checklist-rilascio-modulo-odoo). Guide pratiche in italiano su [karakorum.dev/guides](https://karakorum.dev/guides/).

## Licenza

Testo sotto CC BY 4.0. Codice sotto MIT.
