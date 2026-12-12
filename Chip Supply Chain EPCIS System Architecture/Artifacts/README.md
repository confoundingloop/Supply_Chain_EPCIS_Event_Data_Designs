# EPCIS Export Checkpoints

This directory contains four cumulative checkpoints of the ingredient shipping and receiving model. Each additional ingredient contributes two EPCIS ObjectEvents: one supplier shipping event and one manufacturer receiving event.

| Folder | Event count | Ingredients represented |
| --- | ---: | --- |
| [01-two-event-export](01-two-event-export/) | 2 | Corn masa flour |
| [02-four-event-export](02-four-event-export/) | 4 | Corn masa flour, sunflower oil |
| [03-six-event-export](03-six-event-export/) | 6 | Corn masa flour, sunflower oil, sea salt |
| [04-eight-event-export](04-eight-event-export/) | 8 | Corn masa flour, sunflower oil, sea salt, lime seasoning |

## Current artifact status

All four checkpoints contain their corresponding EPCIS event data represented in JSON and XML formats. All four checkpoints also contain a native Event Data Generator Design save:

- `01-Event_Data_Generator_Design.json` — native Designer save for the two-event checkpoint.
- `02-Event_Data_Generator_Design.json` — native Designer save for the four-event checkpoint.
- `03-Event_Data_Generator_Design.json` — native Designer save for the six-event checkpoint.
- `04-Event_Data_Generator_Design.json` — native Designer save for the eight-event checkpoint.

The JSON and XML files describe EPCIS event data in their respective formats. They are not native Designer canvas files or Input Templates. Keep these artifact types distinct.

## Checkpoint progression

The checkpoints are cumulative snapshots. Checkpoint 02 retains the two corn events and adds the two sunflower oil events. Checkpoint 03 retains those four events and adds the two sea salt events. Checkpoint 04 retains those six events and adds the two lime seasoning events.

The sequence begins at two events. There is no one-event checkpoint.

## How an identifier connects the records

EPCIS is a shared format for recording what happened to goods, when, and where. Here, an **identifier** names an ingredient and its particular batch (or lot); an **event** records an observation about that lot.

For example, `https://id.gs1.org/01/00614141000012/10/LOT-CORN-100` identifies corn masa flour lot `LOT-CORN-100`. The value after `01` is the GTIN (Global Trade Item Number), identifying the product; the value after `10` identifies its lot. Together they identify the material being tracked. This is a lot-level identifier, not a serial number for an individual bag and not an event ID.

The event carries that identifier alongside a quantity and unit in its `quantityList`. The identifier field is named `epcClass`; `KGM` means kilograms. The quantity describes how much of the lot that observation concerns. It is not part of the identifier.

**The same identifier appears in both shipping and receiving because both events concern the same goods.** For corn, 100 kg shipped and 100 kg received describe one movement of 100 kg—not 200 kg of inventory. Shipping records departure at the supplier; receiving records arrival at the manufacturer. Both are `ObjectEvent` records with action `OBSERVE`, meaning observations of existing goods. Neither creates a new ingredient lot.

## Reading the complete eight-event checkpoint

| Ingredient lot | Quantity in each observation | Supplier shipping observation | Manufacturer receiving observation |
| --- | ---: | --- | --- |
| Corn masa flour — `LOT-CORN-100` | 100 kg | Supplier Dock 1 | Manufacturer Dock 1 |
| Sunflower oil — `LOT-OIL-001` | 30 kg | Supplier Dock 2 | Manufacturer Dock 12 |
| Sea salt — `LOT-SALT-001` | 5 kg | Supplier Dock 1 | Manufacturer Dock 13 |
| Lime seasoning — `LOT-LIME-001` | 10 kg | Supplier Dock 1 | Manufacturer Dock 14 |

**Four ingredient lots × two observations per lot = eight events.** Each checkpoint README gives the full product-and-lot identifiers and facility GLNs for its own records.

```mermaid
flowchart LR
  L["One ingredient lot identifier"] --> S["Supplier shipping event: departure"]
  L --> R["Manufacturer receiving event: arrival"]
  S -. "Same lot and quantity; destination matches receiving dock" .-> R
```

The solid arrows show that both events reference the same lot. The dotted connection explains how the two observations relate; it does not add another event or quantity.

## Understanding locations and scope

The lot identifier answers **which goods?** A GLN (Global Location Number) answers **which facility?** A dock extension identifies a place within that facility. Supplier Dock 1 and manufacturer Dock 1 are different places because they belong to different facility GLNs.

In each event, **Read Point** identifies the observation dock and **Business Location** identifies its facility. **Source** and **Destination** describe the supplier-to-manufacturer route. A shipping event observes the lot at the supplier; its destination matches the Read Point of the corresponding receiving event at the manufacturer.

These records show ingredient departure and arrival. They do not yet show ingredient consumption, finished-product manufacturing, or downstream distribution. Matching lot identifiers, quantities, and routes connect the observations in this example; a lot identifier alone is not a unique shipment reference if a lot is shipped multiple times.

Read the checkpoints as successive versions of the same model. Do not total their event counts or quantities together. Likewise, JSON and XML are two representations of the same records, not two sets of movements.
