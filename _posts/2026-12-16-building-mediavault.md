---
layout: post
topic: "Projects"
title: "Building MediaVault to make my NAS searchable"
date: 2026-12-16
description: "A personal project to catalogue the files on my Synology NAS and explore Rust, Tauri and AI-assisted development along the way."
tags: [macos, nas, rust, tauri, sqlite, ai]
---

It all started with a rather simple problem: I have too many files on my NAS.

Over the years, I've accumulated movies, music, images, design assets, and probably a few things I've completely forgotten about. Everything is stored on my good old Synology DS214+, but finding something specific isn't always straightforward. Some folders are organised, others are not, and navigating through them can be frustrating.

So I thought: why not build something myself?

## From an everyday frustration to a side project

Initially, I was considering setting up a home media server using K3s, partly because I was curious about Kubernetes and wanted to explore its practical applications outside a professional environment.

But after thinking about it, I realised I was probably overengineering the solution. I already watch my movies on my Mac. Why introduce additional hardware and infrastructure when I could simply build an application that runs locally?

And that's how **MediaVault** came about.

The idea is to build a personal digital asset catalogue that allows me to search, sort, filter and browse everything stored on my NAS without physically reorganising or duplicating the original files.

## An excuse to explore new technologies

As someone with a frontend development background, I could have gone with a familiar JavaScript stack. Instead, I wanted to use this opportunity to explore something different.

I settled on:

- **Tauri** for the native desktop application.
- **Rust** for filesystem traversal and indexing.
- **React and TypeScript** for the user interface.
- **SQLite and FTS5** for local storage and full-text search.

Performance is particularly important to me. I want searching through thousands of files to feel instantaneous, regardless of the size of my collection.

Rather than querying the NAS every time I search for something, the application maintains a local catalogue on my Mac. The NAS remains responsible for storage, while the application handles indexing and discovery.

Simple enough, at least in theory!

## Where AI comes into the picture

What I find particularly interesting about this project is how naturally AI fits into the development process.

I started by discussing the idea with ChatGPT, exploring different architectures, questioning technology choices and gradually refining the requirements. I then used AI to bootstrap the application and Codex to help iterate on the implementation.

But generating code is only one part of the experience.

For instance, while indexing one of my mounted NAS volumes, the application encountered a folder containing accented characters and stopped the entire scanning process. This led me down a rabbit hole involving Unicode normalization, macOS filesystem behaviour, SMB and error handling in Rust.

Something I hadn't initially considered suddenly became an important architectural concern.

What happens when a directory becomes inaccessible? What if the NAS disconnects halfway through a scan? How do we distinguish a genuinely deleted file from one that is temporarily unavailable?

These are the kinds of questions that make even a small personal project interesting.

## AI as a learning companion

For me, the value of AI isn't simply that it can generate an application faster.

It's that I can explore unfamiliar technologies, challenge my assumptions, investigate problems and apply what I'm learning to something genuinely useful.

Of course, AI-generated code still needs to be reviewed, tested and understood. Performance claims need to be measured, architectural decisions need to be questioned, and the occasional unexpected behaviour is inevitable.

That's part of the learning experience.

I'm not trying to build the next revolutionary media management platform. I'm simply solving a problem I encounter in my daily life while expanding my technical knowledge along the way.

## What's next?

MediaVault is still a work in progress. I'd like to introduce more resilient indexing, performance benchmarks, movie metadata recognition, thumbnails, duplicate detection and virtual collections.

But before adding all the fancy features, I want to get the fundamentals right: speed, reliability and simplicity.

What I enjoy most about projects like this is that they don't necessarily need a business case, a roadmap designed for investors or a revolutionary idea.

Sometimes, a little curiosity, an everyday frustration and the willingness to experiment are more than enough.

And with AI as a development companion, there's never been a better time to explore those little ideas that would otherwise remain somewhere on a forgotten to-do list.

Perhaps my NAS will finally be organised. Virtually, at least. 😊
