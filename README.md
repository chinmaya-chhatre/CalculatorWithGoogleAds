# AdDemoCalculator

This is a simple calculator app I built in Android Studio, extended with Google AdMob ads.  
The main goal wasn’t the calculator itself, but to show how ads can be integrated in a way that **balances monetization and user experience**.

---

## What’s inside

- **Banner ads** → always visible at the bottom of the screen. Easy to reach with a thumb when holding the phone one-handed.  
- **Interstitial ads** → gated, not after every action. For example, after a few calculations or after some time has passed, instead of every single click.  
- **Rewarded ads** → optional. The user can choose to watch one for an extra “benefit.” In this demo it’s tied to a button, but in a real game it could mean extra lives or more time.  
- **Ad Inspector** → included so it’s easy to debug/test ad delivery.  

---

## Why I built it this way

When I first published apps years ago, I learned quickly that too many ads kill retention.  
So this time I made **conscious choices**:

- Banner at the bottom → visible, but not intrusive.  
- Interstitials → only after a gap (cooldown + minimum actions).  
- Rewarded ads → only once per session, so it feels fair.  
- Ads are **pre-loaded** → so when the user clicks, the ad shows instantly. No spinner, no waiting.  

I also followed **Google Play rules**:

- Only test ads are in this repo (`ca-app-pub-3940256099942544/...`).  
- No tricks like placing ads where the user might misclick.  
- Rewards are optional, never forced.  

---

## Tech

- Kotlin  
- Android Studio (latest stable)  
- Google Mobile Ads SDK  

---

## How to run

1. Clone this repo.  
2. Open in Android Studio.  
3. Run on an emulator or device.  

You’ll see **test ads**:  

- Banner → bottom of the screen  
- Interstitial → after enough user actions  
- Rewarded → via the **“Watch Rewarded”** button  

👉 When going live, replace the test ad unit IDs with your own.

---
