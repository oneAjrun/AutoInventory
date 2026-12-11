# Photo-Based Inventory Update for Small Vendors

A shop owner photographs the day's handwritten sales sheet and sends it on Telegram. An automation assistant reads the photo, records the sales in Google Sheets, updates the stock list and replies with a short summary.


All data in this repository is sample data created for testing. No real business or customer data is included.

## The problem
Many small shops keep stock and sales in a notebook. Nothing can be searched or totalled, stock counts drift, and the owner learns an item has run out only when a customer asks for it. Billing software costs money, needs training and usually needs a computer.

## How it works

1. The vendor sends a photo of the sales sheet to a Telegram bot.
2. OpenClaw receives it and uses a Gemini model to read the handwriting.
3. Sales are written to a daily sales table in Google Sheets.
4. Current Stock is recalculated and new items get a dated ID for later checking.
5. The vendor gets a summary back in the chat.

## Tools
Telegram Bot API, OpenClaw, Gemini 3.1 Flash Live and 2.5 Flash Lite, Google Sheets, Obsidian, Power BI.

## What worked and what didn't


## Known limitations
- Tool connections sometimes failed partway through a task.
- Free model usage limits interrupted longer runs.
- Local storage currently needs a laptop.
- Hard-to-read handwriting can produce wrong names or prices; new items get IDs so the vendor can check them.


## Repository contents
- docs/ : full project report (PDF) and images
- instructions/ : standing instructions given to the assistant
- sample-data/ : sample stock, sales and cake sales data
- setup/ : how to rebuild the prototype

## Context
Built during my Business Intelligence internship at Digiledge (May to June 2026), in the AI and Product Development team. Demoed to five small vendors with no billing system.

## Author
Arjun Sudheer · [https://www.linkedin.com/in/arjun-sudheer/] 
