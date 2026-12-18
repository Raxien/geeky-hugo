---
title: "Unlimited internet while travelling in Europe and around the world"
author: Paolo
slug: unlimited-internet-while-travelling
seo_title: "Internet while travelling: EU roaming, eSIMs and local SIMs"
description: "EU roaming (how much data you really get), eSIMs and local SIMs: how to stay connected while travelling in Europe and around the world, with an updated data calculator."
image: https://res.cloudinary.com/ilgattodicitturin/image/upload/f_auto,q_auto,w_800,dpr_auto/v1689177365/Articoli/Blog/internet-ovunque-illimitato_fkf4ms.png
date: 2023-12-12T00:00:00+01:00
lastmod: 2026-12-18T12:00:00+01:00
categories: ["Practical Guides"]
type: featured
draft: false
---

> **Updated December 2026**: EU roaming countries updated, data calculator fixed with the 2026-2027 rates and, outside Europe, eSIMs instead of the old operator bundles.

Is it possible to be connected to the internet anywhere in the world?
These days we're used to having easy access to the internet, and it feels even more essential when travelling: to stay in touch with friends and family, **share experiences on social media**, find information about places to visit and much more.
If you're planning **a trip abroad** and want to stay connected during your adventure, we've put together a practical guide on choosing the best way to get internet while travelling, and save money!

{{< indice >}}

## Which solution should you use?
There are several ways to get online abroad, some free and some paid.
Which one suits you depends on your destination, how long you're travelling, how much data you need and how much you want to spend. Below you'll find a list of options and solutions! Ready, connect... go!

## Short trips
Here are the solutions if you're planning a short trip, a weekend or a couple of weeks, in Europe or outside Europe.

### I want to travel in Europe
If you're planning **a short trip** to a country in the European Union or the European Economic Area and you have a monthly plan with an EU operator, you're entitled to an amount of data to use abroad ("roam like at home").
Calls and texts to and from numbers in your home country are also covered at no extra cost.

The countries where you can use your data allowance are: Austria, Belgium, Bulgaria, Croatia, Cyprus, Czech Republic, Denmark, Estonia, Finland, France (including Guadeloupe, French Guiana, Réunion, Mayotte, Martinique), Germany, Greece, Hungary, Iceland, Ireland, Italy, Latvia, Liechtenstein, Lithuania, Luxembourg, Malta, Netherlands, Norway, Poland, Portugal (including the Azores and Madeira), Romania, Slovakia, Slovenia, Spain (including the Canary Islands), Sweden. Since 1 January 2026 **Moldova and Ukraine** have also joined "roam like at home" (check with your operator).

Still excluded: **Switzerland, Monaco, the United Kingdom and Gibraltar**. Andorra, San Marino and Vatican City are outside the EU regulation: some operators include them, others don't.

To find out how much data you get, check your operator's account area or, if you have an Italian plan, work it out easily below 👇

<div style="color: #222; line-height: 32px; margin-bottom: 15px; position: relative; background-color: #f2f2f2; border-radius: 5px; padding: 30px 105px; margin: 3em 0;">
{{< citazione "Calculate your roaming data in Europe (Italian plans)">}}

Monthly fee (VAT included): <input id="tariffa" type="number" pattern="[0-9]*" inputmode="numeric" autocomplete="off" /> € = GB in roaming: <span id="result"></span> 

<p id="formula"></p>
</div>

<script>
  document.addEventListener('DOMContentLoaded', function() {
    // EU wholesale cap in €/GB (AGCOM, resolution 17/26/CONS)
    let price = 1.00;                                   // from 2027 to 30/06/2032
    const currentDate = new Date();
    if (currentDate < new Date("2027-01-01")) price = 1.10;
    if (currentDate < new Date("2026-01-01")) price = 1.30;
    if (currentDate < new Date("2025-01-01")) price = 1.55;

    document.getElementById('formula').innerText = 'Formula: 2 x monthly fee (excluding VAT) / ' + price.toFixed(2) + ' €/GB';  
    document.getElementById('result').innerText = '0';  

    const input = document.getElementById('tariffa');
    input.addEventListener('input', function() {
      // the fee is entered VAT included: we remove Italian VAT (22%) here
      const result = 2 * (this.value / 1.22) / price;
      document.getElementById('result').innerText = Math.round((result + Number.EPSILON) * 100) / 100 + ' GB';
    });
  });
</script>

{{< underline "Watch out">}}: EU roaming is designed for travelling, not for living abroad permanently. If over a 4-month period you **spend more time abroad than at home and use more data abroad**, your operator can warn you and then apply surcharges.

### I want to go outside Europe!
Operators sell bundles for non-EU countries, but they usually cost much more than an eSIM or a local SIM.

Outside Europe the most convenient solution today is an **eSIM**: you install it on your phone before leaving, without swapping SIMs, and when you arrive you activate data for the country you're in. We use **{{< extLink "Saily" "aff:saily" >}}**, which has single-country, regional and global plans. The code **vandipetyblog** gives you **15% off** your first purchase.

We explain how it works in our [article about Saily](https://vandipety.it/blog/esim-per-viaggiare-saily/) (in Italian).

{{< image src="https://res.cloudinary.com/ilgattodicitturin/image/upload/f_auto,q_auto,w_800,dpr_auto/v1684677033/DSC02744_wp34o6.jpg" title="Even here, [in the middle of nowhere in Morocco](/blog/morocco-campervan-5-dream-spots/), we managed to get a signal!" >}}

## Long trips
Here are the solutions if you're planning a long trip around the world!

### The legendary local SIMs

Local SIMs are the cheapest and easiest solution around the world.
We've used them in several European countries (France, Spain and Portugal, since we stayed in these countries for a long time and switched off the bundles from our Italian operators, which gave us less data) and outside Europe (Morocco, Senegal and Montenegro).
For example, in Portugal we found prepaid SIMs with plenty of data at a reasonable price, while in France we used {{<extLink "Reglo Mobile" "https://www.reglomobile.fr/">}}, the cheapest option, which you can buy in any E.Leclerc supermarket. If we'd had to rely only on the data from our Italian operators, we wouldn't have been able to work.

For the SIMs we used in Africa, you'll find everything in the dedicated articles:
  - [Morocco](/blog/morocco-internet-sim-guide/)
  - [Senegal](/blog/senegal-travel-guide-itineraries/#internet)

Their limit? You have to buy one every time you enter a new country, with the risk of not always finding the best option, and you may not be able to use up the whole bundle you paid for if you're visiting several countries in a row.

## eSIMs: one app for many countries

So is it possible to stay connected everywhere without hunting for a SIM at every border? **Yes, it is**, with an eSIM.

How does it work? You install the eSIM once and then add data for the country or region you're in. With **{{< extLink "Saily" "aff:saily" >}}** you can choose a regional plan if you're staying in the same area (Asia, Africa, Latin America, North America...), or the global plan if your trip covers several continents. Before buying, check in the app that all the countries on your itinerary are included: some, such as Russia, aren't covered (you'll find the alternatives in our [guide to travelling in Russia](/blog/travel-russia-complete-guide/#6-internet-gps-and-vpn), in Italian).

### Why it makes life on the road easier
**Living as full-time van lifers**, we're constantly crossing borders, in Europe and beyond. If in every country we'd had to research the offers, work out where to buy a SIM once past customs and calculate days and data, we'd have lost a huge amount of time. With an eSIM we activate data from our phone as soon as we arrive, and in Europe our operator's roaming is enough.

Use the code **vandipetyblog** to get **15% off** your first purchase.

And if you work from your campervan far from towns, where even the mobile network doesn't reach, have a look at our experience with [Starlink in North America](https://vandipety.it/blog/info-utili-viaggiare-in-nord-america/#starlink-la-svolta) (in Italian).

## So what should you choose?
The answer is: **it depends!**

### Where am I going?
The first thing to work out is where you want to go: in Europe or outside Europe? And above all: will I stay in one specific country or cross several borders?

### How long is my trip?
The second thing to work out is how long the trip will last: 1 week, or at least a month or more?

### How much "internet" do I need?
Everyone should ask themselves this, learning what their real data usage is without letting their phone or laptop screen suck them into a whirlpool of videos and images.
If you're planning a holiday but absolutely don't want to be cut off from social life, and want to post every detail of your fabulous day in real time, then you'll need quite a lot of data, and unless you spend all day glued to the hotel lobby Wi-Fi, you'll need a plan that doesn't give up on you on the first evening.

If you're a digital nomad or a full-time van lifer, try to work out your download and upload needs, and remember that café or co-working Wi-Fi isn't always 100% reliable.

{{< image src="https://res.cloudinary.com/ilgattodicitturin/image/upload/f_auto,q_auto,w_800,dpr_auto/v1702369025/Articoli/Blog/smartworking-in-van_xctosr.jpg">}}

## In short

<div class="table">
  <table style="white-space: nowrap;">
    <thead>
      <tr>
        <th></th>
        <th>Europe</th>
        <th>Outside Europe</th>
        <th>Several countries</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Short trip</td>
        <td>Roaming</td>
        <td>eSIM or local SIM</td>
        <td>eSIM</td>
      </tr>
      <tr>
        <td>Long trip</td>
        <td>Local SIM</td>
        <td>Local SIM or eSIM</td>
        <td>eSIM</td>
      </tr>
    </tbody>
  </table>
</div>

# 5 tricks to save data
Now for the tricks we use on the road to save data and always have useful information at hand.

## 1. WhatsApp broadcast lists
This is a really easy WhatsApp tool that lets you send the same message to several contacts at once, without creating a group where participants can see other contacts, and without having to write the message over and over in each chat or keep forwarding the same photo.
We use it to keep all the family updated and save megabytes that turn into gigabytes in the blink of an eye: you send a file once and WhatsApp delivers it, without it weighing on your data usage.

{{< image src="https://res.cloudinary.com/ilgattodicitturin/image/upload/f_auto,q_auto,w_800,dpr_auto/v1702369025/Articoli/Blog/whatsapp-liste-broadcast_zzny3z.jpg" title="One message to reach everyone!" >}}

### How to create and use a broadcast list
Creating a broadcast list **is really easy**, but it depends on the operating system you use.

If you use **Android**:
1. Tap "More options" &nbsp; <svg xmlns="http://www.w3.org/2000/svg" height="1em" viewBox="0 0 128 512"><!--! Font Awesome Free 6.4.2 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license (Commercial License) Copyright 2023 Fonticons, Inc. --><path d="M64 360a56 56 0 1 0 0 112 56 56 0 1 0 0-112zm0-160a56 56 0 1 0 0 112 56 56 0 1 0 0-112zM120 96A56 56 0 1 0 8 96a56 56 0 1 0 112 0z"/></svg> > **New broadcast**.
1. Search for or select the contacts you want to add.
1. Tap <i class="fas fa-check"></i>.

If you use **iOS**:
1. Tap **Chats** > **Broadcast lists** > **New list**.
2. Search for or select the contacts you want to add.
3. Tap **Create**.

The list is created automatically, only you can see the participants, whom you can add or remove at any time, and replies reach you as individual chats.

## 2. Limit data usage
Setting a data limit helps stop some apps from downloading data in the background as they please, at your expense, making you use more data than expected. How?
- {{<extLink "on iOS" "https://support.apple.com/en-us/102433">}}
- {{<extLink "on Android" "https://support.google.com/android/answer/7664692?hl=en">}}

## 3. Wi-Fi Map
Wi-Fi Map is a very easy-to-use app that lets you **find all the Wi-Fi networks available in the area you're in.**

### How does it work?
The Wi-Fi networks are added by other users (and you can add one yourself if you find it), who say whether they're open or need a password, and if so what the password is.

{{< image src="https://res.cloudinary.com/ilgattodicitturin/image/upload/f_auto,q_auto,w_800,dpr_auto/v1702369025/Articoli/Blog/wifi-map-applicazione_yekf6y.jpg" >}}

### Does it always work?
The limit of this app is that Wi-Fi passwords can change over time without anyone updating them, or the bar or restaurant Wi-Fi may no longer be available (e.g. the place has closed).

## 4. Offline maps
There are many ways to download offline maps to your phone.
We mainly use:

- maps.me, which lets you download maps of entire countries, although it sometimes decides to venture onto rough roads (always check the route, perhaps excluding dirt tracks so you don't get a puncture straight away, unless you have a 4x4)
- Organic Maps, the free alternative to maps.me, with offline maps of entire countries
- Google Maps, which only lets you download small areas but gives you access to information such as supermarkets, petrol stations, hospitals etc. in the area

## 5. Offline films, books and music
Before leaving we always download films, books or music playlists we know we'll enjoy having during downtime or while driving.
Would you rather listen only to local-language radio? Admittedly, it's great language practice!

{{< image src="https://res.cloudinary.com/ilgattodicitturin/image/upload/f_auto,q_auto,w_800,dpr_auto/v1702369025/Articoli/Blog/leggere-ovunque-senza-problemi_lkk6t4.jpg">}}

All that's left is to set off, remembering to connect with the place you're about to visit too: with the locals, the flavours and all the wonderful things you can bring home as cultural baggage!
We hope this has been useful; see you in the comments if you have any questions or curiosities.

{{< youtube2 hMheQoKeFVY>}}
