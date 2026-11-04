# EPCIS Export Checkpoints

This directory contains four cumulative checkpoints of the ingredient shipping and receiving model. Each additional ingredient contributes two EPCIS ObjectEvents: one supplier shipping event and one manufacturer receiving event.

| Folder | Event count | Ingredients represented |
| --- | ---: | --- |
| [01-two-event-export](01-two-event-export/) | 2 | Corn masa flour |
| [02-four-event-export](02-four-event-export/) | 4 | Corn masa flour, sunflower oil |
| [03-six-event-export](03-six-event-export/) | 6 | Corn masa flour, sunflower oil, sea salt |
| [04-eight-event-export](04-eight-event-export/) | 8 | Corn masa flour, sunflower oil, sea salt, lime seasoning |

## Current artifact status

All four checkpoints contain their corresponding EPCIS event data represented in JSON and XML formats. The native Event Data Generator Design save is currently present in checkpoint 04 only:

- `04-Event_Data_Generator_Design.json` — native Designer save for the eight-event checkpoint.

The JSON and XML files describe EPCIS event data in their respective formats. They are not native Designer canvas files or Input Templates. Keep these artifact types distinct.

## Checkpoint progression

The checkpoints are cumulative snapshots. Checkpoint 02 retains the two corn events and adds the two sunflower oil events. Checkpoint 03 retains those four events and adds the two sea salt events. Checkpoint 04 retains those six events and adds the two lime seasoning events.

The sequence begins at two events. There is no one-event checkpoint.
