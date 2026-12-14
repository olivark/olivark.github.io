---
layout: post
topic: "Projects"
title: "I built AudioCapture to record and split audio on my Mac"
date: 2026-12-14
description: "A small macOS app that records audio from apps, helps trim repeated endings, and splits continuous playback into separate MP3s."
tags: [macos, audio, swift, swiftui]
---

I use Suno to make music. When a change to its download policy limited what I could download, I started thinking about what I wanted from a local recording tool. I wanted to capture audio as it played, trim it if I needed to, and save it as an MP3.

So I built **AudioCapture**, a small macOS app that records audio from selected apps or from the whole system. I can start recording while the audio plays, then stop and choose where to save the MP3. The app captures audio directly from macOS without using the microphone.

## The edit I kept doing by hand

One of my recordings ran long enough to catch the start of the song again. I could hear where I wanted it to end, but getting the cut right meant opening the file in another app. AudioCapture now looks for a repeated section near the end and suggests where to cut. I can listen to the proposed ending and move the cut before saving.

I ran into a similar problem when several tracks played back to back. I'd end up with one long recording and have to find each track boundary by hand. With **Split at quiet gaps** enabled, AudioCapture adjusts to the level of the incoming audio and listens for pauses. When it detects one, it can save the preceding segment as a numbered MP3 while recording continues.

The split works best when there's a clear pause between tracks. Crossfaded songs can end up in the same file, and a long quiet passage can trigger a split in the middle of a song. AudioCapture keeps the original recording so I can go back and adjust the cuts.

## How it works

I built the app in Swift with a SwiftUI interface and used Core Audio process taps to capture the sound. AudioCapture writes a lossless intermediate recording and uses FFmpeg to export MP3s locally.

To check that splitting worked during capture, I recorded two tones with a quiet gap between them. The first MP3 was already on disk while AudioCapture was still recording.

The next time a recording runs a little long, I can trim it right where I recorded it. If I'm capturing several tracks with pauses between them, I can let them play and come back to separate files.
