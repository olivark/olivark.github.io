---
layout: post
topic: "Projects"
title: "MycoTracker: I built a family tree for my lion's mane"
date: 2026-11-14
description: "I started MycoTracker on November 14, 2026, to log my lion's mane experiments, track harvests and trace each generation of mycelium back to its source."
tags: [mushrooms, side-projects, web-development, record-keeping]
---

When I started growing lion's mane, I had a few things I wanted to find out. How long did each growth cycle take? How much could I harvest from one block? Could I clone a mushroom from one of my harvests and eventually grow a new fruiting block from it?

I wanted to write down what I tried so I could compare one attempt with the next. Once I started working with agar plates, I also had to remember where each one came from. Several might trace back to the same harvest, and others started with a transfer from another plate. The further I got from the original harvest, the more I was asking of a small sticker and my memory.

So I built **MycoTracker**.

A fruiting block can give me several harvests, called flushes. I log the date and weight of each flush under its block. A plate can trace back to a flush or to another plate. Once I drew those connections, I had a family tree. That became the main screen of the app.

## Keep the labels short

My first idea was to put the block number at the beginning of every plate ID. It was handy for seeing where a plate's history started. I'd still have to look up which flush or plate it came from directly.

Now blocks, flushes and plates each get their own short IDs. Plates also belong to named batches, and each batch starts at `A001`. If I have two plates marked `A001`, the batch tells me which one I'm looking at. I can find `November order · A001` on the map and click it to see its source. That's about as much as I want to fit on a label.

## Finding my way around the tree

I can drag cards around to keep related records together. The lines follow the cards, and selecting one highlights its immediate connections. When branches cross, I can follow the one I'm interested in without trying to trace a line through half the screen. I can also see which blocks and plates I've marked as contaminated or spent without opening each one.

Once the tree gets too big for the screen, **Fit all** brings it back into view. Zoom far enough out and the cards become coloured blocks with the lines still visible. I can see where a branch starts, then zoom in around the cursor when I need to read the labels.

The connections matter when I delete something, too. Deleting a block removes the records below it, from its flushes down to any plates that trace back to them. The confirmation tells me how many records I'm about to delete, which can be quite a few for a button I clicked on one card.

## Photos belong with the record

A health label tells me what I wrote down. A photo helps me remember what I was looking at. I can attach several photos to a record and look through them alongside its date and source. The browser makes smaller JPEG copies for the app and leaves the originals on my device.

That made storage a decision I had to pay attention to. MycoTracker saves to IndexedDB and can bring across records from the earlier version that used localStorage. The records live in the browser I used to enter them. To make a backup or move them to another device, I export a JSON file with the photo copies included. If a save fails, the app prompts me to export while the records are still open.

## What I can do with the export

I wanted the export to be useful outside MycoTracker too. Here's a shortened example with made-up records and simplified IDs.

```json
{
  "nodes": [
    {
      "id": "block-1",
      "kind": "block",
      "parentId": null
    },
    {
      "id": "flush-1",
      "kind": "flush",
      "parentId": "block-1",
      "weight": "180 g"
    },
    {
      "id": "plate-1",
      "kind": "agar",
      "parentId": "flush-1",
      "batch": "November order",
      "number": 1
    }
  ]
}
```

Each `parentId` points to the record it came from. I can move the cards around all I like and another app can still follow that plate back to the flush and the block. If I wanted to chart how much each block yielded, the relationships are already there. I'd have to convert entries like `180 g` to a common unit first.

## Keeping track of suppliers and supplies

I also wanted to remember where I bought a block or how much a box of plates had cost. Inventory gives supplier contacts and supplies their own lists, and I can link a seller from a block or plate. When I open the map, I can get straight to the branch I was looking for.

The test for me is what happens a few weeks later. I pick up a plate, find its card and follow the line back to the harvest. If I want to know what it looked like the last time I checked, the photos are there too.

I want to look back after a few harvests and see what worked and what I'd change. I'm still working out what it takes to get the same result twice.
