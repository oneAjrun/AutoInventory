# Photo-Based Inventory Update for Small Vendors

A shop owner photographs the day's handwritten sales sheet and sends it on Telegram. An automation assistant reads the photo, records the sales in Google Sheets, updates the stock list and replies with a short summary.

**All data in this repository is sample data created for testing. No real business or customer data is included.**

![Telegram chat: a photo of a handwritten list is sent and the assistant adds the items](docs/images/telegram-photo-upload.png)

## The problem

Many small shops keep stock and sales in a notebook. Nothing can be searched or totalled, stock counts drift, and the owner learns an item has run out only when a customer asks for it. Billing software costs money, needs training and usually needs a computer.

The goal: a tool that needs almost no setup, works on any phone and asks the vendor to do one thing, take a photo.

## How it works

![How the vendor, chat bot, assistant and storage connect](docs/images/workflow.png)

![Daily workflow from photo to confirmed stock update](docs/images/daily-steps.png)

1. The vendor sends a photo of the sales sheet to a Telegram bot.
2. OpenClaw receives it and uses a Gemini model to read the handwriting.
3. Sales are written to a daily sales table in Google Sheets.
4. Current Stock is recalculated in place, and new items get an ID so the vendor can check them later.
5. The vendor gets a summary back in the chat.

The assistant follows a short set of standing instructions, listed in [instructions/standing-instructions.md](instructions/standing-instructions.md).

## Tools

Telegram Bot API · OpenClaw (open-source automation assistant) · Gemini 3.1 Flash Live and 2.5 Flash Lite · Google Sheets (Google Cloud connection) · gog (secure Google sign-in) · Obsidian

## Sheets

| Sheet | Columns | Purpose |
| --- | --- | --- |
| StockLog | Product, Product ID, Quantity, Price, Monthly Sale Volume, Current Stock | Master stock list. Current Stock = Quantity minus Monthly Sale Volume |
| Sales daily | Date, Product, Price, Quantity | Every sale read from the daily photo |
| CakeReport | Date, Item, Kg, Price | A year of sample cake sales for testing reports |

![Sample stock list in Google Sheets](docs/images/stock-sheet.png)

## What worked and what didn't

| Test | Result | Note |
| --- | --- | --- |
| Read a handwritten list from a phone photo | Worked | Short sample lists were read and added; quality depends on handwriting |
| Create the daily sales table | Worked | Items recorded with price and date |
| Update Current Stock from sales | Worked with limits | Shows negative stock when a sale exceeds recorded stock |
| Give new items a unique ID | Worked | New items appeared with IDs such as NEW01 |
| Change a table by a plain-language request | Worked | Columns and rows edited from a chat message |
| Write monthly and restock reports | Worked | Reports written to Obsidian from the sheet data |
| Run without interruption | Not reliable | Tool calls sometimes failed or stopped |

![Share of opening stock still available after the month's sales](docs/images/stock-left-chart.png)

The negative stock case is visible on purpose: a sample line recorded 72 headphones against a stock of 0, giving -72. The system surfaces the mismatch so the vendor can correct it instead of hiding it.

## Known limitations

- Connections between the chat bot and the assistant sometimes failed partway through a task.
- Free model usage limits interrupted longer runs.
- Temporary storage in Obsidian needs a laptop; the next version moves it to the cloud.
- Hard-to-read handwriting can produce wrong names or prices. New items get IDs so the vendor can check them against the notebook.
- Mixed units (for example "56 / 1 kg") are not yet checked automatically.

## Next step

A web portal where the vendor uploads a photo or camera image and stock updates without a barcode or QR scanner. Currently an overview only.

![Proposed roadmap: phases 2 to 4 are plans, not completed work](docs/images/roadmap.png)

## Repository contents

- `docs/` : full project report (PDF) and images
- `instructions/` : standing instructions given to the assistant
- `sample-data/` : sample stock and daily sales tables shown in the screenshots
- `setup/` : how to rebuild the prototype

## Context

Built during my Business Intelligence internship at Digiledge (May to June 2026), in the AI and Product Development team. The prototype was demoed to five small vendors who had no billing system.

## Author

Arjun Sudheer · [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · YOUR-EMAIL
