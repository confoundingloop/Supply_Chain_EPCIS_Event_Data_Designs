# 01-two-event-export

**Checkpoint:** 2 EPCIS events  
**Ingredients:** Corn masa flour

## Artifacts

- `01-two-event-export.json` — EPCIS JSON export
- `01-two-event-export.xml` — EPCIS XML export
- `01-Event_Data_Generator_Design.json` — native Event Data Generator Design save

This is the first cumulative checkpoint and contains the corn masa flour supplier shipping event and manufacturer receiving event. The native Designer save preserves the editable design structure and is separate from the generated EPCIS JSON and XML.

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

```mermaid
flowchart LR
  L0["Corn masa flour: LOT-CORN-100"] --> S0["Event 1: supplier ships 100 kg"]
  L0 --> R0["Event 2: manufacturer receives 100 kg"]
```

The arrows show which lot each event references; they do not represent additional goods. Full identifiers, exactly as recorded:

- **Corn masa flour:** `https://id.gs1.org/01/00614141000012/10/LOT-CORN-100`

## Where the observations happen

A GLN (Global Location Number) identifies a facility. In these location identifiers, `/414/` introduces the facility GLN and `/254/` introduces a dock within that facility. A dock number is meaningful only with its facility GLN.

| Ingredient | Supplier facility GLN / shipping dock | Manufacturer facility GLN / receiving dock |
| --- | --- | --- |
| Corn masa flour | `0614141000012` / Dock 1 | `0614145000018` / Dock 1 |

For example, `https://id.gs1.org/414/0614145000018/254/1` means manufacturer facility `0614145000018`, Dock 1.

The **Read Point** is the dock where the observation occurs; **Business Location** is its facility. **Source** and **Destination** describe the supplier-to-manufacturer route. In each pair, the shipping destination matches the receiving Read Point. The lot identifier stays the same while the observation location and business step change. Shipping records use status `in_transit`; receiving records use `active`.

## What this checkpoint demonstrates

**1 ingredient lot × 2 observations = 2 events.** These records let a reader follow each listed lot from supplier departure to manufacturer arrival. Matching lot identifiers, quantities, and routes support that association in this example; a lot identifier alone is not a unique shipment reference when a lot moves more than once.

This is a cumulative snapshot, not an additional shipment to add to the other checkpoints. JSON and XML express the same observations in two formats; they do not double the event count. Manufacturing, finished chips, distribution-center handling, and retailer receipt are not represented here.

<img width="774" height="509" alt="image" src="https://github.com/user-attachments/assets/39dc5ee8-8b2d-4a80-92de-35b51bfb9e89" />

