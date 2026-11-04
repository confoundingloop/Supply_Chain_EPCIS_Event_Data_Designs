# Handbook

## Purpose and scope

This handbook explains a fictional, batch-level chip supply chain modeled with EPCIS 2.0. It introduces the identifiers, locations, events, and traceability relationships used in the example, then describes how to extend the model from ingredient receiving through manufacturing and distribution.

The product is generic **Restaurant Style Lime & Sea Salt chips**. The four purchased ingredients are corn masa flour, sunflower oil, sea salt, and a prepared lime seasoning blend. Internal process water may be used in manufacturing, but it is not modeled as a fifth purchased supplier lot. The design follows ingredient and finished-product lots; it does not serialize individual bags.

All organizations, identifiers, quantities, dates, and records in this example are fictional demonstration data. The example GLNs and GTINs must not be interpreted as proof of GS1 allocation or as records of real operations.

## Supply chain scope

The model follows this physical flow:

1. Ingredient suppliers prepare and ship their respective ingredient lots.
2. The manufacturer records receipt of each ingredient lot.
3. The manufacturer transforms the ingredient lots into one finished chip lot.
4. The manufacturer stores and ships the finished lot to a distribution center.
5. The distribution center receives, stores, and ships the finished lot to a retailer.
6. The retailer records receipt of the finished lot.

The current manually generated EPCIS document covers steps 1 and 2 for all four purchased ingredients. Manufacturing and downstream distribution are the next modeling stages, not completed events in the current document.

## Operational overview

The operational network represents the physical movement of ingredients and finished goods between seven modeled facilities. Each ingredient supplier ships one lot to the chip manufacturer. The manufacturer receives the four lots, transforms them into one finished-product lot, and sends that lot through the distribution center to the retailer. Only the four supplier shipments and four manufacturer receipts are present in the current eight-event document; the transformation and downstream movements remain planned stages.

### GLN network map

The diagram shows facility-level GLN relationships. Dock extensions identify sublocations within a facility GLN and are shown in the operational location table below.

```mermaid
flowchart LR
  subgraph Suppliers[Ingredient suppliers]
    CORN["Corn masa flour supplier<br/>GLN 0614141000012"]
    OIL["Sunflower oil supplier<br/>GLN 0614142000011"]
    SALT["Sea salt supplier<br/>GLN 0614143000010"]
    LIME["Lime seasoning supplier<br/>GLN 0614144000019"]
  end
  MFG["Chip manufacturer<br/>GLN 0614145000018"]
  DC["Distribution center<br/>GLN 0614146000017"]
  RET["Retailer<br/>GLN 0614147000016"]
  CORN -->|Ingredient lot| MFG
  OIL -->|Ingredient lot| MFG
  SALT -->|Ingredient lot| MFG
  LIME -->|Ingredient lot| MFG
  MFG -->|Finished product lot| DC
  DC -->|Finished product lot| RET
```

### Ingredient receiving location overview

For each ingredient, the supplier's shipping event identifies the manufacturer's receiving dock as its Destination. When the shipment arrives, the manufacturer's receiving event records that same dock as its Read Point. This creates a consistent location relationship between the supplier's shipping observation and the manufacturer's receiving observation.

| Ingredient | Supplier shipping Destination | Manufacturer receiving Read Point |
| --- | --- | --- |
| Corn masa flour | Dock 1 | Dock 1 |
| Sunflower oil | Dock 12 | Dock 12 |
| Sea salt | Dock 13 | Dock 13 |
| Lime seasoning | Dock 14 | Dock 14 |

The dock values are extensions under manufacturer GLN `0614145000018`, not separate GLNs. The corresponding location URIs are `https://id.gs1.org/414/0614145000018/254/1`, `/254/12`, `/254/13`, and `/254/14`.

> **Ongoing documentation note:** Keep this overview, network map, and location table aligned with the latest inspected EPCIS exports as manufacturing, finished-goods storage, distribution-center handling, and retailer events are modeled.
## EPCIS modeling concepts

| Component | Role in the model |
| --- | --- |
| Product and lot identifier | Identifies the trade item and the specific batch or lot being observed |
| Connector | Associates an identifier and quantity with an event in the OpenEPCIS Designer |
| Event | Records a business-relevant observation or transformation |
| EPCIS document | Carries the generated event data for exchange or processing |
| Input Template | Stores generator inputs and identifier references; it is not necessarily a native, fully restorable canvas design |

**A lot identifier identifies a batch; a quantity and unit describe how much of that batch is involved in an event.** For example, lot `LOT-CORN-100` identifies the corn masa flour batch, while `100 KGM` states that the event concerns 100 kilograms.

### Events are observations, not an inventory ledger

A supplier shipping event records the supplier's observation of goods being shipped. A manufacturer receiving event records a separate observation that the goods arrived. The same lot identifier and quantity can therefore appear in both events. These are two records about the same goods, not two additive quantities.

Likewise, a connector quantity configures the goods associated with a generated event; it does not maintain inventory balances or calculate consumption. Inventory accounting is outside the scope of this first showcase.

### Interoperability and visibility

EPCIS provides a common structure for sharing event data. It does not automatically make every event visible to every organization in a supply chain.

Keep three concepts distinct:

- **Physical activity:** what happened to the goods.
- **Captured event data:** what an organization recorded about that activity.
- **Authorized visibility:** which event data a trading partner is permitted or expected to receive.

A supply chain diagram can show the complete physical journey even though each organization captures only its own observations and shares selected information with partners.

## Product and lot identifiers

Use a GTIN to identify the trade item and a lot value to distinguish a particular batch. In this example, the ingredient class identifiers use GS1 Digital Link WebURI form with AI 01 for GTIN and AI 10 for lot.

| Ingredient | GTIN | Lot | Class identifier |
| --- | --- | --- | --- |
| Corn masa flour | `00614141000012` | `LOT-CORN-100` | `https://id.gs1.org/01/00614141000012/10/LOT-CORN-100` |
| Sunflower oil | `00614142000011` | `LOT-OIL-001` | `https://id.gs1.org/01/00614142000011/10/LOT-OIL-001` |
| Sea salt | `00614143000010` | `LOT-SALT-001` | `https://id.gs1.org/01/00614143000010/10/LOT-SALT-001` |
| Lime seasoning | `00614144000019` | `LOT-LIME-001` | `https://id.gs1.org/01/00614144000019/10/LOT-LIME-001` |

Preserve leading zeros in GTINs. Treat the lot value as an identifier, not as a quantity. Partners should agree on how lot identifiers are displayed, transmitted, and recorded so that a receiving organization does not guess at or silently alter a supplier's lot value.

## GLNs and physical sublocations

A GLN identifies a party or location. In this example, the GLNs represent physical facilities. GS1 Digital Link AI 414 identifies the physical location. The optional AI 254 component provides a GLN extension for a sublocation within that GLN, such as a dock. An extension is not a separate GLN; it is meaningful only in combination with its associated GLN.

The example GLNs are fictional:

| Facility | Example GLN | Role |
| --- | --- | --- |
| Corn masa flour supplier | `0614141000012` | Ingredient supplier |
| Sunflower oil supplier | `0614142000011` | Ingredient supplier |
| Sea-salt supplier | `0614143000010` | Ingredient supplier |
| Lime-seasoning supplier | `0614144000019` | Ingredient supplier |
| chip manufacturer | `0614145000018` | Ingredient receiving and manufacturing facility |
| Distribution center | `0614146000017` | Finished-goods receiving, storage, and shipping facility |
| Retailer | `0614147000016` | Finished-goods receiving facility |

### Representing a dock or other sublocation

A facility-level location URI can be extended with AI 254 to identify a sublocation. For example:

- Manufacturer facility: `https://id.gs1.org/414/0614145000018`
- Manufacturer dock 12: `https://id.gs1.org/414/0614145000018/254/12`
- Manufacturer dock 14: `https://id.gs1.org/414/0614145000018/254/14`

Extension values are local to their associated GLN. Extension `1` at one facility does not identify the same physical dock as extension `1` at another facility. Do not count a facility and its dock as separate GLNs.

Use the location fields according to their EPCIS meanings:

- **Read Point** identifies the location where the event was observed or read.
- **Business Location** identifies the broader business location associated with the event.
- **Source** identifies the origin of the goods in the context of the event.
- **Destination** identifies the intended destination of the goods in the context of the event.

Read Point and Destination are distinct concepts. They may refer to the same physical sublocation when the observation occurs at the destination dock, as in a receiving event. They should not be made identical by default; select each value according to the physical circumstances represented by the event.

For example, the lime seasoning receiving observation takes place at manufacturer dock 14, and the goods are being received at that same dock. Its Read Point and Destination therefore both use:

`https://id.gs1.org/414/0614145000018/254/14`

The sea-salt receiving event uses manufacturer dock extension 13 for both Read Point and Destination in the latest supplied export. This reflects the intended consistent receiving location.

See the [GS1 GLN glossary](https://ref.gs1.org/glossary/gln) and [GS1 Digital Link URI syntax](https://ref.gs1.org/standards/digital-link/uri-syntax/1.7.0/).

## Current EPCIS event document: ingredient shipping and receiving

The current manually generated EPCIS JSON contains **eight ObjectEvents**: one supplier shipping event and one manufacturer receiving event for each of the four purchased ingredient lots. It uses five unique GLNs: the four supplier facilities and the manufacturer. The distribution center and retailer are not represented in this document. The latest supplied export records sea-salt receiving at manufacturer dock 13 for both Read Point and Destination.

All eight events use ObjectEvent with action OBSERVE. Shipping events use business step `shipping` and disposition `in_transit`; receiving events use business step `receiving` and disposition `active`.

| Ingredient | Event | Event time as exported | Lot | Quantity |
| --- | --- | --- | --- | ---: |
| Corn masa flour | Supplier shipping | `2026-10-19T07:00:00-06:00` | `LOT-CORN-100` | 100 KGM |
| Corn masa flour | Manufacturer receiving | `2026-10-20T08:00:00-06:00` | `LOT-CORN-100` | 100 KGM |
| Sunflower oil | Supplier shipping | `2026-10-19T08:00:00-06:00` | `LOT-OIL-001` | 30 KGM |
| Sunflower oil | Manufacturer receiving | `2026-10-20T08:30:00-06:00` | `LOT-OIL-001` | 30 KGM |
| Sea salt | Supplier shipping | `2026-10-21T05:00:00-06:00` | `LOT-SALT-001` | 5 KGM |
| Sea salt | Manufacturer receiving | `2026-10-22T08:00:00-06:00` | `LOT-SALT-001` | 5 KGM |
| Lime seasoning | Supplier shipping | `2026-10-19T10:00:00-06:00` | `LOT-LIME-001` | 10 KGM |
| Lime seasoning | Manufacturer receiving | `2026-10-20T09:30:00-06:00` | `LOT-LIME-001` | 10 KGM |

The shipping and receiving observations for each ingredient refer to the same lot and quantity. The quantities are repeated because each event records a separate observation of the same material.

### Location assignments in the current events

| Ingredient | Supplier Read Point and Source | Manufacturer Destination | Manufacturer receiving Read Point and Destination |
| --- | --- | --- | --- |
| Corn masa flour | Supplier dock 1: `https://id.gs1.org/414/0614141000012/254/1` | Manufacturer dock 1: `https://id.gs1.org/414/0614145000018/254/1` | Manufacturer dock 1: `https://id.gs1.org/414/0614145000018/254/1` |
| Sunflower oil | Supplier dock 2: `https://id.gs1.org/414/0614142000011/254/2` | Manufacturer dock 12: `https://id.gs1.org/414/0614145000018/254/12` | Manufacturer dock 12: `https://id.gs1.org/414/0614145000018/254/12` |
| Sea salt | Supplier dock 1: `https://id.gs1.org/414/0614143000010/254/1` | Manufacturer dock 13: `https://id.gs1.org/414/0614145000018/254/13` | Read Point and Destination dock 13: `https://id.gs1.org/414/0614145000018/254/13` |
| Lime seasoning | Supplier dock 1: `https://id.gs1.org/414/0614144000019/254/1` | Manufacturer dock 14: `https://id.gs1.org/414/0614145000018/254/14` | Read Point and Destination dock 14: `https://id.gs1.org/414/0614145000018/254/14` |

The Business Location for each supplier shipping event is the supplier facility GLN. The Business Location for each manufacturer receiving event is the manufacturer facility GLN. The source and destination fields retain the supplier-to-manufacturer location relationship in both observations.

### Cumulative Designer export checkpoints

The repository preserves the ingredient shipping and receiving work as four cumulative checkpoints. Each newly added ingredient contributes two ObjectEvents: one supplier shipping observation and one manufacturer receiving observation.

| Checkpoint | Ingredients included | Event count | Available exports |
| --- | --- | ---: | --- |
| `01-two-event-export` | Corn masa flour | 2 | EPCIS JSON and XML |
| `02-four-event-export` | Corn masa flour, sunflower oil | 4 | EPCIS JSON and XML |
| `03-six-event-export` | Corn masa flour, sunflower oil, sea salt | 6 | EPCIS JSON and XML |
| `04-eight-event-export` | Corn masa flour, sunflower oil, sea salt, lime seasoning | 8 | EPCIS JSON, XML, and native Event Data Generator Design save |

The exports are cumulative snapshots, not four separate supply chains. Checkpoint 04 is the current eight-event ingredient model. Its native Designer save is `04-Event_Data_Generator_Design.json`. The earlier checkpoints currently preserve their generated EPCIS JSON and XML exports; native Designer saves are not present in those folders.

For each checkpoint, the JSON and XML contain the same event progression. The shipping destination for each ingredient is aligned with the receiving event's Read Point at the manufacturer's assigned dock: corn Dock 1, oil Dock 12, sea salt Dock 13, and lime seasoning Dock 14. These exported files are the evidence for the checkpoint state; the native Designer save is a separate artifact and is currently available only for checkpoint 04.

### Interpreting event timestamps

EPCIS event data includes `eventTime` and `eventTimeZoneOffset`. Inspect both fields in generated output, especially when creating events for dates different from the computer's current date.

In the current export, the `eventTime` values embed `-06:00`, while `eventTimeZoneOffset` is `-05:00`. The event dates are in October, when Central Time observes daylight time. This mismatch means the two fields do not express a consistent local-time offset. Do not assume the displayed clock time is the intended local event time without checking the offset pair and the Designer's behavior.

When generating events, verify the exported timestamp pair against the intended local date, clock time, and applicable time-zone offset. Preserve the actual exported values when documenting a specific file; correct the Designer input or export before using inconsistent timestamps as reliable event evidence. A document's `creationDate` is separate from an event's `eventTime`.

## Configuring an ObjectEvent in OpenEPCIS Designer

The following procedure describes the core pattern used to create a supplier shipping or manufacturer receiving observation. Field values must be selected to match the event being modeled.

1. Add an ObjectEvent and set its event count. Select the intended event time and time-zone offset, action, business step, and disposition.
2. Add an identifier node. For this example, use WebURI syntax, class type C, and LGTIN. Enter the ingredient GTIN and lot value.
3. Configure the quantity and unit. For example, corn masa flour lot `LOT-CORN-100` is represented as `100 KGM`.
4. Connect the identifier to the event. Open the connector settings and verify the EPC count, class count, and quantity. Drawing a connector alone may not configure the quantity association.
5. Configure Read Point, Business Location, Source, and Destination according to the physical observation. Use facility GLNs for Business Location and dock-specific GLN extensions where the event requires a sublocation.
6. Generate the document and inspect the event list. Confirm the event type, action, business step, disposition, identifier, quantity, unit, timestamps, and location fields.
7. Export the generated data and inspect the JSON or XML. Do not assume that a successful generation screen proves that every intended field was serialized correctly.

For the corn supplier shipping example, the class identifier is:

`https://id.gs1.org/01/00614141000012/10/LOT-CORN-100`

The quantity entry is:

```json
{
  "epcClass": "https://id.gs1.org/01/00614141000012/10/LOT-CORN-100",
  "quantity": 100,
  "uom": "KGM"
}
```

A connector configured with EPC count 0, class count 1, and quantity 100 associates one class identifier and the stated quantity with the event. Confirm the generated `quantityList` rather than relying only on the connector settings.

## Understanding the generated files

The EPCIS event data is described in JSON format in the JSON export and in XML format in the XML export. An OpenEPCIS Input Template contains generator inputs and references between events and identifiers. These are different artifacts and should not be treated as interchangeable.

The Designer may provide separate functions for importing existing EPCIS event data and uploading a design test-data template. An EPCIS event representation is not automatically a restorable canvas design. Confirm the expected input structure and inspect restored settings before relying on an import or template upload.

When preserving example artifacts, retain their original filenames and keep separate exports rather than overwriting an earlier file. The JSON and XML representations of EPCIS event data, a Designer save, and an Input Template each provide different evidence about the model.

## Extending the model: manufacturing and distribution

The next stage extends the four ingredient lots into one finished chip lot, then follows that finished lot through storage and distribution. The target is a compact 15-event ecosystem view.

### Target event set

| Stage | Event | Count |
| --- | --- | ---: |
| Suppliers | One shipping ObjectEvent for each purchased ingredient lot | 4 |
| Manufacturer | One receiving ObjectEvent for each ingredient lot | 4 |
| Manufacturer | One TransformationEvent linking the four ingredient lots to one finished chip lot | 1 |
| Manufacturer | Finished-lot storage ObjectEvent | 1 |
| Manufacturer | Finished-lot shipping ObjectEvent to the distribution center | 1 |
| Distribution center | Finished-lot receiving ObjectEvent | 1 |
| Distribution center | Finished-lot storage ObjectEvent | 1 |
| Distribution center | Finished-lot shipping ObjectEvent to the retailer | 1 |
| Retailer | Finished-lot receiving ObjectEvent | 1 |
| **Total** |  | **15** |

Use ObjectEvents to record observations of lots at shipping, receiving, and storage. Use a TransformationEvent to link the ingredient lots consumed in production to the resulting finished-product lot. Before creating the TransformationEvent, define the finished-product GTIN and lot, output quantity and unit, input quantities, and whether internal process water is represented. If water is included, define its internal identifier and quantity explicitly; it does not create another purchased supplier shipping/receiving pair.

Keep identifiers, quantities, units, locations, business steps, and timestamps consistent across events describing the same goods. For the initial showcase, do not add individual bag serialization, separate quality or equipment events, detailed production steps, pallet handling, or inventory accounting.


### Two views of the same event set

The complete ecosystem model and an organization's visibility view answer different questions:

1. **Ecosystem view — 15 events:** represents the complete simulated path and identifies which organization captured each event.
2. **Manufacturer visibility view — 11 events:** includes the four supplier shipping events explicitly shared with the manufacturer, the manufacturer's four receiving events, the transformation, finished-goods storage, and finished-goods shipping. It excludes distribution-center and retailer events unless the scenario explicitly states that those partners shared them with the manufacturer.

These are two views or documents derived from one event set, not separate supply chains. The manufacturer view represents an assumed information-sharing arrangement; it is not an access-control feature of the Designer. Make the sharing assumptions explicit when presenting the view.

## References

- [GS1 GLN glossary](https://ref.gs1.org/glossary/gln)
- [GS1 Digital Link URI syntax](https://ref.gs1.org/standards/digital-link/uri-syntax/1.7.0/)
- [OpenEPCIS Event Data Designer](https://tools.openepcis.io/ui/)
- [Pain Points and Insights](Pain%20Points%20and%20Insights.md) contains additional implementation observations that may be useful when troubleshooting the Designer.
