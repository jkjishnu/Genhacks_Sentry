# Sentry — Your digital watchdog

**Don't just scroll. Know what you're watching.**

Sentry is a proactive AI media awareness and digital literacy companion built for GenHacks. It helps users understand potentially AI-generated content while browsing, rather than simply presenting a binary verdict.

## Inspiration

My grandfather sometimes shares AI-generated reels without realizing they are synthetic. Sentry aims to make media literacy accessible to people of all ages during everyday browsing.

## Features

- Automatic monitoring of visible AI disclosure labels.
- Distinction between creator-level and content-level disclosures.
- Opt-in vision analysis of accessible photos and sampled video frames using Google Gemini.
- Proactive alerts and evidence-based explanations through a friendly digital watchdog.
- Interactive questions and rescanning.
- Explicit uncertainty and analysis limitations.

## Installation

1. Install a compatible userscript manager, such as Userscripts for Safari on iOS/iPadOS or Tampermonkey on a supported desktop browser.
2. Import [Sentry.user.js](./Sentry.user.js). For Userscripts on Safari, save the file in the configured scripts folder and enable the extension in Safari settings.
3. Grant website access and reload the page.
4. Open the Sentry watchdog. Disclosure monitoring does not require cloud vision.
5. Select **Enable vision AI** and review the consent prompt to enable cloud analysis on the current page.

[Open raw userscript](https://raw.githubusercontent.com/jkjishnu/Genhacks_Sentry/main/Sentry.user.js)

## How it works

Browser page → disclosure detection and accessible media sampling → optional Supabase Edge Function → Google Gemini vision analysis → evidence, alerts and interactive explanations.

## Tools used

JavaScript, HTML, CSS, DOM inspection, Canvas API, Shadow DOM, Supabase Edge Functions and Google Gemini.

## What makes Sentry different

Sentry is designed as a browsing companion rather than just a detection tool. It combines proactive monitoring, a friendly watchdog interface, contextual evidence and interactive explanations to help users develop digital literacy.

## Privacy and limitations

Cloud vision is opt-in. When enabled, visible photos, sampled video frames, questions and contextual information may be sent to Supabase and Google Gemini. Avoid sensitive content. Free-tier Google services may use submitted data to improve services.

Browser restrictions, cross-origin media, network failures and cloud quotas can limit analysis. Sentry is not a forensic authenticity verifier; false positives and false negatives are possible.

This repository contains the browser userscript. The deployed cloud endpoint is referenced by the client; backend source and deployment instructions are not included yet. Cloud availability depends on that service. The client uses a Supabase anonymous public key, not a private Gemini API key.

## Version

Sentry MK I — Vision Companion, v1.5.5.
