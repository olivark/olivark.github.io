---
layout: post
topic: "Technology & AI"
title: "Digitising my old travel journals with AI"
date: 2026-12-22
description: "How I used 164 photos and AI to digitise two old travel journals and build a small app to browse them."
tags: [ai, side-project, travel, memories, digitalisation]
---

I have two handwritten travel notebooks that have been sitting on my shelf for years. One documents a 99-day trip through Australia and Asia in 2014, and the other a three-week road trip across Canada in 2017.

I'd always wanted to digitise them, but the thought of scanning every single page wasn't particularly appealing. And even if I did scan them all, what was I going to do with hundreds of images? Read through every scan and manually type everything into a text file?

So, naturally, I procrastinated. For years.

Until tonight.

I wondered whether ChatGPT could read our handwriting. Surely it could transcribe a couple of travel notebooks?

It also occurred to me that I didn't even need a scanner. I could simply take pictures with my phone. The quality was more than good enough for AI to read the handwriting.

Sometimes, I really do overcomplicate things before even getting started. :)

## From paper to Markdown

I photographed every page, one by one, keeping them in chronological order.

That gave me 164 images across both notebooks and roughly 500 MB of data.

I uploaded the two ZIP archives to ChatGPT and asked it to transcribe the handwritten entries into Markdown files, using the timestamps of the photographs to determine the order of the pages.

It wasn't perfect. Handwriting can be ambiguous, especially when you're scribbling away in a tent after a long day of hiking. A few words were difficult to decipher, but the results were surprisingly good.

I could finally search through both notebooks.

## From Markdown files to Fieldnotes

I was happy to have the Markdown files, but I also wanted to be able to refer back to the handwritten pages. What if I wanted to check a transcription or simply see what we'd actually written at the time?

So I used AI to build a small application called **Fieldnotes**.

The idea was simple:

- Browse both travel notebooks.
- Read the digital transcription alongside the original handwritten page.
- Search through all the entries.
- See which pages still have possible transcription errors.
- Edit the transcription directly when I spot a mistake.
- Enlarge and inspect the original photographs.
- Run everything locally, without a server or an internet connection.

Each transcribed page is linked to its corresponding photograph, so I can easily switch between reading the text and looking at the original handwriting. A visual indicator lets me see which pages still contain words that may have been misread. If I come across a word ChatGPT misread, I can correct it inline without having to open the Markdown file separately.

I also asked AI to polish both journals into more fluid travel narratives, while keeping the original transcriptions intact.

[![Fieldnotes showing the transcribed travel journal alongside the original handwritten page, with uncertain entries highlighted in the sidebar.]({{ '/assets/images/fieldnotes.png' | relative_url }}){: .post-summary-image width="3456" height="1848" loading="lazy"}]({{ '/assets/images/fieldnotes.png' | relative_url }})

## Things I'd forgotten

What I particularly enjoyed about this little project was rediscovering moments I'd completely forgotten about.

The people we met, the ridiculous conversations, the disappointing meals, the unexpected adventures and all those seemingly insignificant details that photographs don't necessarily capture.

Photos remind me of the places we visited, but the notebooks remind me of what it was actually like to be there. What made us laugh, what frustrated us, and what we were thinking at the time.

I'm glad we took the time to write it all down.

I'd spent years thinking that digitising these notebooks would be a tedious job. With a phone, ChatGPT and a bit of help building an app, I finally got around to doing it in a single evening.

Now I wonder what else is lying around on my shelves... :)
