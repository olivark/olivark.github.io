---
layout: post
topic: "Projects"
title: "MycoMension: I tried to measure a mushroom with LiDAR"
date: 2026-12-01
description: "I wanted to track the growth of a lion's mane mushroom. A Pixel, an iPad Pro and a few AI coding agents later, I was back to asking how long it takes to use a ruler."
tags: [mushrooms, lidar, photogrammetry, mobile-development, ai]
---

I grow lion's mane mushrooms as a hobby, and I wanted to know how much one had grown since the last time I looked.

A ruler works, although holding one up to a shaggy mushroom while it's still attached to its growing block is a little awkward. I wanted to record its width, height and depth, then look back at those measurements as it grew and keep a record of what I harvested.

So I had what seemed like a reasonable idea. Could I walk around the mushroom with my phone, take a few photos and get the measurements automatically? If I could reconstruct it in 3D, maybe I could estimate its volume too. I wanted to do all of that on the device, with the hardware I already owned and without paying for a service.

One of my initial ideas was to run an AI model locally. But before going down that route, I wanted to see what I could achieve with the sensors and native frameworks already available on my devices. There was no reason to introduce more complexity if I didn't need it.

I called the project **MycoMension**. At that point, I thought the hard part would be the mushroom.

## First, I had to scan a mug

I started with my Pixel 7 Pro and Google's ARCore Raw Depth sample. Within a few iterations, I could see the space around me as a cloud of coloured dots. It was a surprisingly satisfying thing to get working on a phone.

[Google's Raw Depth guide](https://developers.google.com/ar/develop/java/depth/raw-depth)

Then I tried a mug. The points were sparse, and after several attempts I still had trouble getting a consistent shape. A mug seemed like a generous test subject compared with a lion's mane. It was already asking more of my implementation than I had expected.

I had an M1 iPad Pro with a LiDAR scanner and had seen demos of people scanning entire rooms with one. Surely a mushroom was a smaller ask.

## What the iPad could see

On the iPad I tried three things. Scene Depth gave me a live view of how far away surfaces were. Scene Reconstruction joined parts of the scene into a mesh. Object Capture was closer to my original idea of building a 3D model from overlapping photos taken at different angles.

[Apple's Scene Depth sample](https://developer.apple.com/documentation/ARKit/displaying-a-point-cloud-using-scene-depth), [Scene Reconstruction sample](https://developer.apple.com/documentation/arkit/visualizing-and-interacting-with-a-reconstructed-scene) and [Object Capture overview](https://developer.apple.com/videos/play/wwdc2023/10191/).

I also wanted to experiment with two different ways of capturing an object: moving the device around it, or keeping the device stationary and rotating the object itself. The latter seemed particularly convenient with an iPad, which isn't exactly the most comfortable device to carry around a small mushroom.

After a few rounds of changing my code, I had trouble telling whether I was running into the limits of the hardware or the limits of what I had written. So I backed up MycoMension and tried again with Apple's sample code as the starting point.

Scene Depth worked noticeably better than it had in my app, and Scene Reconstruction produced meshes quickly. Object Capture still took longer, and some reconstructions failed.

I finally had a baseline I could compare against. I wish I'd given myself one a few iterations earlier.

But even with these improvements, I was still nowhere near the capture experience I had originally envisioned.

## Looking at what already existed

After spending quite some time trying to implement my own solution, I started looking at what was already available. I wanted to know whether someone had already achieved what I was trying to build and, more importantly, whether my expectations were realistic.

That's when I came across KÄÄPÄ Biotech, a mushroom extract supplier I was already familiar with, using a 3D scanning application to track their chaga mushrooms.

I initially thought it was an application they had developed themselves. It turned out to be RealityScan Mobile, developed by Epic Games.

Seeing it used for mushrooms made me particularly curious, so I decided to try it myself.

The results depended on the quality of the photos and the capabilities of my device. Nevertheless, RealityScan did a considerably better job than my own experiments, both in terms of reconstruction quality and user experience.

I could move around an object, automatically capture photos and see where I needed another angle. The whole capture process felt fast, smooth and intuitive. It was pretty much what I had envisioned for MycoMension.

[Epic's RealityScan guide](https://dev.epicgames.com/documentation/en-us/realityscan-mobile/RealityScan-Step-by-Step-Guide)

I now had something concrete to work towards. I tried to reproduce that experience using the native frameworks available on my devices, but I couldn't achieve the same combination of speed, simplicity and reconstruction quality.

What kept me from simply using RealityScan was its reliance on cloud processing. I had to upload my photographs to its servers and wait for the reconstructed model to become available.

Beyond privacy and data ownership, there was a practical consideration: I wanted the entire process to be local and fast.

## Photos or sensors? Why not both?

Looking at RealityScan also made me rethink the time I'd spent switching between different technologies.

I had been experimenting with LiDAR, depth maps, scene reconstruction and photogrammetry, almost as if I had to choose one over the others.

But high-resolution photos could give me the surface detail I wanted. Depth readings could help establish physical scale. Spatial tracking could help guide me towards an angle I'd missed, and native mesh reconstruction could potentially provide useful geometry before a detailed model was even available.

Apple's Object Capture API also supports additional information alongside photographs, including depth maps, gravity information and object masks.

[Apple's PhotogrammetrySample API](https://developer.apple.com/documentation/realitykit/photogrammetrysample)

Rather than relying entirely on LiDAR or discarding it in favour of photographs, I could investigate which combination actually improved the result.

The challenge was making these technologies work together without adding unnecessary complexity or slowing down the whole process.

## AI made it easier to try things

Most of my experience is in web development. With AI coding agents, I could get native Android and iPad apps running on real devices, work through unfamiliar APIs and write tests much sooner than I would have on my own.

I could explore different approaches, change implementations, troubleshoot deployment issues and experiment with technologies I had never worked with before.

It was also easy to mistake a successful build for progress on the measurement. A camera preview told me the camera worked. Even if I could recognise the mug in a 3D model, I'd still need to put a ruler against it to find out whether the dimensions were any good.

There were stretches where I could get through several implementations quickly and still be unsure which one was worth keeping.

The agents helped me write each version. I had to decide what the next version would actually prove.

Writing code faster was useful, but it didn't necessarily mean I was getting closer to a solution faster. Understanding the limitations of the hardware, challenging my assumptions and validating the results still took time.

## How long does it take to use a ruler?

Eventually I thought about what I'd do if I just wanted to check on the mushroom before getting on with my day.

I'd hold up a ruler, write down a few numbers and move on.

Even with RealityScan's relatively smooth capture experience, I still had to wait for the photographs to be uploaded and processed. By the time I received my 3D model, I could probably have measured several mushrooms manually.

If MycoMension needed several minutes of walking around taking photos and waiting for a model, I'd probably reach for the ruler again.

I'd started out wanting to keep track of a mushroom. Somewhere along the way, I'd made a good-looking 3D model the thing I was trying to finish.

MycoMension is still an experiment. I want to see whether I can get repeatable measurements quickly, with less handling, and save them as I go.

A detailed model might be worth making when I want to estimate volume. But if the sensors can already provide sufficiently accurate dimensions, perhaps I don't need to reconstruct a complete 3D model every time.

For a quick check on how much the mushroom has grown, I'd be happy with three numbers and a date.

For now, the ruler is still the quickest thing I own for the job. It has also turned out to be the most useful piece of test equipment on the project.
