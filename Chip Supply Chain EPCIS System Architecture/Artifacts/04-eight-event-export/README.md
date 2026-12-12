# 04-eight-event-export

**Checkpoint:** 8 EPCIS events  
**Ingredients:** Corn masa flour, sunflower oil, sea salt, and lime seasoning

## Artifacts

- `04-eight-event-export.json` — EPCIS JSON export
- `04-eight-event-export.xml` — EPCIS XML export
- `04-Event_Data_Generator_Design.json` — native Event Data Generator Design save

This is the current cumulative ingredient checkpoint. It retains the six events from checkpoint 03 and adds the lime seasoning supplier shipping and manufacturer receiving events.

The EPCIS JSON and XML are generated event documents. The native Designer save preserves the editable design structure and is a separate artifact type.

## How an identifier connects the records

EPCIS is a shared format for recording what happened to goods, when, and where. Here, an **identifier** names an ingredient and its particular batch (or lot); an **event** records an observation about that lot.

For example, `https://id.gs1.org/01/00614141000012/10/LOT-CORN-100` identifies corn masa flour lot `LOT-CORN-100`. The value after `01` is the GTIN (Global Trade Item Number), identifying the product; the value after `10` identifies its lot. Together they identify the material being tracked. This is a lot-level identifier, not a serial number for an individual bag and not an event ID.

The event carries that identifier alongside a quantity and unit in its `quantityList`. The identifier field is named `epcClass`; `KGM` means kilograms. The quantity describes how much of the lot that observation concerns. It is not part of the identifier.

**The same identifier appears in both shipping and receiving because both events concern the same goods.** For corn, 100 kg shipped and 100 kg received describe one movement of 100 kg—not 200 kg of inventory. Shipping records departure at the supplier; receiving records arrival at the manufacturer. Both are `ObjectEvent` records with action `OBSERVE`, meaning observations of existing goods. Neither creates a new ingredient lot.

## Lots and their associated events

The event numbers below are reading aids for the order in the export, not stored event IDs. Each row links one lot to its shipping and receiving observations.

| Ingredient | Product GTIN | Lot | Quantity in each event | Shipping event | Receiving event |
| --- | --- | --- | ---: | --- | --- |
| Corn masa flour | `00614141000012` | `LOT-CORN-100` | 100 kg | 1: supplier departure | 2: manufacturer arrival |
| Sunflower oil | `00614142000011` | `LOT-OIL-001` | 30 kg | 3: supplier departure | 4: manufacturer arrival |
| Sea salt | `00614143000010` | `LOT-SALT-001` | 5 kg | 5: supplier departure | 6: manufacturer arrival |
| Lime seasoning | `00614144000019` | `LOT-LIME-001` | 10 kg | 7: supplier departure | 8: manufacturer arrival |

```mermaid
flowchart LR
  L0["Corn masa flour: LOT-CORN-100"] --> S0["Event 1: supplier ships 100 kg"]
  L0 --> R0["Event 2: manufacturer receives 100 kg"]
  L1["Sunflower oil: LOT-OIL-001"] --> S1["Event 3: supplier ships 30 kg"]
  L1 --> R1["Event 4: manufacturer receives 30 kg"]
  L2["Sea salt: LOT-SALT-001"] --> S2["Event 5: supplier ships 5 kg"]
  L2 --> R2["Event 6: manufacturer receives 5 kg"]
  L3["Lime seasoning: LOT-LIME-001"] --> S3["Event 7: supplier ships 10 kg"]
  L3 --> R3["Event 8: manufacturer receives 10 kg"]
```

The arrows show which lot each event references; they do not represent additional goods. Full identifiers, exactly as recorded:

- **Corn masa flour:** `https://id.gs1.org/01/00614141000012/10/LOT-CORN-100`
- **Sunflower oil:** `https://id.gs1.org/01/00614142000011/10/LOT-OIL-001`
- **Sea salt:** `https://id.gs1.org/01/00614143000010/10/LOT-SALT-001`
- **Lime seasoning:** `https://id.gs1.org/01/00614144000019/10/LOT-LIME-001`

## Where the observations happen

A GLN (Global Location Number) identifies a facility. In these location identifiers, `/414/` introduces the facility GLN and `/254/` introduces a dock within that facility. A dock number is meaningful only with its facility GLN.

| Ingredient | Supplier facility GLN / shipping dock | Manufacturer facility GLN / receiving dock |
| --- | --- | --- |
| Corn masa flour | `0614141000012` / Dock 1 | `0614145000018` / Dock 1 |
| Sunflower oil | `0614142000011` / Dock 2 | `0614145000018` / Dock 12 |
| Sea salt | `0614143000010` / Dock 1 | `0614145000018` / Dock 13 |
| Lime seasoning | `0614144000019` / Dock 1 | `0614145000018` / Dock 14 |

For example, `https://id.gs1.org/414/0614145000018/254/1` means manufacturer facility `0614145000018`, Dock 1.

The **Read Point** is the dock where the observation occurs; **Business Location** is its facility. **Source** and **Destination** describe the supplier-to-manufacturer route. In each pair, the shipping destination matches the receiving Read Point. The lot identifier stays the same while the observation location and business step change. Shipping records use status `in_transit`; receiving records use `active`.

## What this checkpoint demonstrates

**4 ingredient lots × 2 observations = 8 events.** These records let a reader follow each listed lot from supplier departure to manufacturer arrival. Matching lot identifiers, quantities, and routes support that association in this example; a lot identifier alone is not a unique shipment reference when a lot moves more than once.

This is a cumulative snapshot, not an additional shipment to add to the other checkpoints. JSON and XML express the same observations in two formats; they do not double the event count. Manufacturing, finished chips, distribution-center handling, and retailer receipt are not represented here.

<img width="417" height="859" alt="image" src="https://github.com/user-attachments/assets/18f3b608-ae00-4087-93ec-68e97dfb2dc6" />

