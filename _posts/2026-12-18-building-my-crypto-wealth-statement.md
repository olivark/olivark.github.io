---
layout: post
topic: "Projects"
title: "I built a Mac app to prepare my crypto holdings for my tax declaration"
date: 2026-12-18
description: "How a small personal tax reporting project helped me learn about blockchain balances, market prices and building software with AI."
tags: [crypto, switzerland, python, macos, ai]
---

I used to have cryptocurrencies in quite a few places. Coinbase, Binance, Nexo, BlockFi... Every year, when it was time to prepare my tax declaration in Switzerland, I had to gather data from each platform and consolidate everything into a single document. It was always a bit of a pain.

Then came my unfortunate experience with BlockFi and the collapse of FTX. I lost all the cryptocurrencies I had on BlockFi, which has since shut down and gone through bankruptcy proceedings.

That experience made me reconsider how I was storing my cryptocurrencies. On those custodial platforms, the companies controlled the private keys. I wanted full control over my private keys, and that's what led me to Tangem, a self-custodial hardware wallet.

I can now open Tangem and see how much I hold and roughly what it's worth in Swiss francs. It's convenient for checking my portfolio, but the app has limited reporting features for what I need to give my accountant.

What I really wanted was a document with my name, a date, the quantity of each cryptocurrency I owned, its value in CHF and a total.

I could have compiled all of that manually, but I wanted to be able to do it again whenever I needed to. And with the end of the year approaching, it seemed like a good opportunity to build a little tool with the help of AI.

## What did I actually need?

I wanted the statement to support the different cryptocurrencies and blockchain networks I use.

My requirements were fairly simple.

- Retrieve my holdings using my public wallet addresses.
- Get prices in Swiss francs and calculate the value of each position.
- Generate a PDF that my accountant could easily read.
- Save the data behind the PDF so I could reproduce it later.
- Run locally, without subscriptions, API keys or a connection to my wallet.

I also wanted to be able to generate a statement at any time. For my annual declaration, I'd need to capture my year-end holdings and use the relevant tax-year valuations. Having a record of the original quantities and rates would allow me to generate the document again later.

[Swiss Federal Tax Administration exchange rate lists](https://www.estv.admin.ch/de/kurslisten-ictax)

That was pretty much the entire scope. I already had an app for managing my cryptocurrencies. All I wanted was a way to turn those holdings into a document.

## A wallet address turned out to be more interesting than I expected

I used Codex to explore how I could retrieve the balances directly from the different blockchains. I also wanted to find public data providers I could use without having to register for yet another service.

Some of the providers I initially looked at offered free access but still required API credentials. After testing alternatives, I ended up using CoinPaprika for prices alongside several public blockchain APIs.

I thought retrieving a balance would be the easy part. Surely I could just provide an address for each cryptocurrency and ask how much was there?

Well, it depends on the cryptocurrency.

Some blockchains use several receiving and change addresses for a single wallet. Looking up just the address displayed in Tangem could give me an incomplete picture of my holdings. On other networks, one address can hold several different assets.

I also learned that some networks associate several payment addresses with a single account. That meant I needed to pay attention to how addresses were interpreted and avoid counting the same account twice.

Another interesting discovery was that some networks require part of an account's balance to be held in reserve. That can explain a discrepancy between the full balance recorded on the blockchain and the amount available to spend.

These were all things I hadn't considered when I first described the project to Codex. I was learning about how my own wallet worked while building something to retrieve data from it.

## How much is it worth?

Once I was happy with the quantities, I noticed that the CHF values still differed slightly from those in Tangem.

Tangem uses CoinGecko for market prices, while my app uses CoinPaprika. Depending on which exchanges they source their prices from, how they calculate them and when they last updated, I'd naturally get slightly different results.

So I made the price source and the reporting dates part of the PDF and stored the underlying quotes alongside it. I also made sure the app would stop if a price was missing or too old.

I was going to give this document to my accountant, so I wanted to be able to explain where the numbers came from. Saving the data also means I can generate the statement again without fetching new prices.

## From a Python script to a Mac app

Coming from a frontend development background, JavaScript would have been a familiar choice. I went with Python because the project was primarily about retrieving data, performing precise monetary calculations and generating PDFs. Python has a mature ecosystem for all three, and it gave me another opportunity to explore a language outside my usual stack.

I started with a small Python command-line tool. It retrieves the balances, fetches prices in CHF and uses ReportLab to generate a PDF. I used Python's `Decimal` for the calculations, which is particularly handy when dealing with cryptocurrencies whose unit price is a tiny fraction of a franc.

Once that worked, I thought it would be nice to have something I could simply open on my Mac.

I added a SwiftUI interface around the existing Python engine. I can now manage my local settings, retrieve the quantities, compare them with Tangem and generate the statement in a few clicks. The app even opens the PDF for me when it's ready.

I spent some time making the document fit nicely on a single page. The more detailed data stays in accompanying JSON files, and my accountant gets all the positions, their CHF values and the total in a format that's easy to read.

## Why I enjoy building these things with AI

For this project, I used Codex to work through the requirements and implement them incrementally. We started by testing PDF generation with made-up holdings, then tried the public APIs, implemented the balance retrieval and added the pricing. I kept verifying the results as the project progressed.

By the time I had the Mac app working, there were 42 automated tests covering everything from address validation and price calculations to report generation.

What I particularly enjoyed was being able to investigate each unexpected result as it came up. When a balance differed, I could explore how the network handled reserves. When an address failed validation, I could learn how that network represented accounts and adjust the implementation accordingly.

There was an immediate reason for me to care about these details. They affected the accuracy of a document I was actually going to use.

A few years ago, I probably would have just put the numbers into a spreadsheet and called it a day. This time, I got curious about where those numbers came from and what it would take to retrieve them myself.

I now have a small Mac app that's tailored to my own needs. At the end of the year, I can capture my holdings, save the data and prepare the statement with the appropriate rates for my accountant.

I still have staking to figure out, particularly how to document the rewards for my tax declaration. I'll leave that for another project, or perhaps a future iteration of this one.

And I know a little more about the cryptocurrencies I've been holding all this time.
