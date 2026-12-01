---
layout: post
topic: "Projects"
title: "MycoTracker: I built a family tree for my lion's mane"
date: 2026-11-14
description: "I started MycoTracker on November 14, 2026, to log my lion's mane experiments, track harvests and trace each generation of mycelium back to its source."
tags: [mushrooms, side-projects, web-development, record-keeping]
---

I started growing lion's mane because I wanted to see what I could learn from one fruiting block. How long would it take to get the first harvest? What would the block yield over several harvests? Could I eventually grow a new block from a mushroom I'd harvested myself?

I started recording dates and weights so I could compare one attempt with the next. Agar plates gave me something else to keep track of. Several plates could come from the same harvest, and a later plate could come from a transfer between plates. Looking at a sticker on a plate a few weeks later, I wanted to be able to retrace those steps.

That's what I built **MycoTracker** for. A fruiting block can give me several harvests, called flushes. Each flush has a date and weight, and each plate can point to the flush or plate it came from. Once I drew those connections, I had a family tree. I made it the main screen so I could see how the records fit together as soon as I opened the app.

In the example below, block `B001` has two flushes. Selecting `November order · A001` highlights its link to the first harvest and the links to the two transfers that came from that plate. The app header reads **myco lineage** in these screenshots. Select any screenshot to open it at full size.

[![Lineage map showing a lion’s mane block, its two flushes and the connections to the selected agar plate.]({{ '/assets/images/01-lineage-canvas.png' | relative_url }}){: .post-summary-image width="2880" height="2332" loading="lazy"}]({{ '/assets/images/01-lineage-canvas.png' | relative_url }})

## What fits on a plate label {#keep-the-labels-short}

My first idea was to put the block number at the beginning of every plate ID. That told me where the lineage began. When I wanted to know which harvest or transfer a plate came from directly, I still had to look it up.

That taught me that the label only had to tell me which plate I was holding. Blocks, flushes and plates now each get short IDs. Plates also belong to named batches, each starting at `A001`. I can label a plate `November order · A001`, find it on the map and let the app show me its source. MycoTracker saves that link with the record, so I can trace the lineage across batches.

## Finding my way around the tree

I wanted to arrange the tree in a way that made sense to me as the experiment grew. I can drag related cards together, and the lines follow them. When branches cross, clicking a card highlights the connections that go straight to and from it. Health labels on the cards let me spot plates or blocks I've marked as contaminated or spent as I scan the tree.

As the tree grows, I want to be able to step back, find a branch and get close enough to read a label again. **Fit all** brings the whole tree into view. Up close, the app draws SVG lines between interactive cards. Zoom out far enough and it draws the tree on an HTML canvas, with coloured blocks in place of the cards. Both views use the same paths for the lines, so I can keep my bearings as I zoom in around the cursor.

The same links tell the app which records belong to a branch. Deleting a block also removes the flushes and plates that trace back to it. Since I might have clicked a single card, I made the confirmation show how many records the deletion would remove.

## Photos belong with the record

A health label tells me what I wrote down. A photo helps me remember what I was looking at. I can attach several photos when I edit a record and look through them alongside its date and source. The browser makes smaller JPEG copies for the app and leaves the originals on my device.

[![Agar plate editor showing the first harvest as the source, the November order batch, and fields for photos and notes.]({{ '/assets/images/02-agar-plate-editor.png' | relative_url }}){: .post-summary-image width="2880" height="2332" loading="lazy"}]({{ '/assets/images/02-agar-plate-editor.png' | relative_url }})

I started with `localStorage` because it was a simple way to save dates, weights and notes in the browser. Once I started attaching photos, even the smaller JPEGs added up quickly. I switched to IndexedDB for the extra space and kept the app local to the browser. On the first run after the change, MycoTracker can pick up existing records from `localStorage` and save them to IndexedDB.

## Backing up my records and using them elsewhere {#what-i-can-do-with-the-export}

When I want a backup outside the browser, I export a JSON file that includes the records and the smaller copies of my photos. I can import the file into MycoTracker to restore my records or move them to another browser. If a local save fails, the app prompts me to export while the records are still open.

I also wanted the export to help me answer the questions I started with. The JSON includes dates and weights, along with the links between records. Another app could use those links to calculate the time between the recorded block date and its first flush, or add up the harvest weights for that block. Here's a shortened example using the block, first harvest and selected plate from the map above. I've simplified the IDs.

```json
{
  "nodes": [
    {
      "id": "block-1",
      "kind": "block",
      "parentId": null,
      "date": "2026-11-14"
    },
    {
      "id": "flush-1",
      "kind": "flush",
      "parentId": "block-1",
      "date": "2026-11-19",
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

The `parentId` field lets another app follow a plate back to its flush and block even after I've rearranged the cards. To add up harvest weights, I'd first convert entries like `180 g` to a common unit. I might build those charts into MycoTracker once I have a better sense of which comparisons I keep going back to.

## Keeping track of suppliers and supplies

I gave supplier contacts and supply costs their own screen so the map could stay focused on lineage. A block or plate can link to a seller from the **Contacts** tab, so I can look up where I bought it straight from its card.

[![Inventory Contacts tab showing example suppliers and the number of records linked to each.]({{ '/assets/images/03-inventory-contacts.png' | relative_url }}){: .post-summary-image width="2880" height="1610" loading="lazy"}]({{ '/assets/images/03-inventory-contacts.png' | relative_url }})

In **General supplies**, I can look up how many plates I ordered, what they cost and who sold them to me.

[![Inventory General supplies tab showing quantities, costs and sellers for plates, scalpels and gloves.]({{ '/assets/images/04-inventory-supplies.png' | relative_url }}){: .post-summary-image width="2880" height="1930" loading="lazy"}]({{ '/assets/images/04-inventory-supplies.png' | relative_url }})

The test for me comes a few weeks later. I pick up a plate, find its card and see if I can retrace what I did. I'm still learning what it takes to get the same result twice. Having the dates, photos and lineage together gives me something to look back on when I'm deciding what to try next.
