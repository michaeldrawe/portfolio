# Pharmacy Delivery Barcode Board and Route Planner

**For:** a regional pharmacy delivering to assisted living facilities, skilled nursing facilities and group homes across northern Utah, from Logan to Santaquin and from Grantsville to Heber City
**Role:** Designer and builder (built with Claude); I also ran the routes it supports
**Status:** Used by 12 delivery drivers in 2026

## The problem

I saw it from the driver's seat. Every barcode was a picture in one long Google Doc. Drivers scrolled through it on a computer or printed it out, and they couldn't search it by facility. New drivers were slow to bag their medications and slow to find the places they delivered to.

## What I built

- **A barcode board with one search box.** It shows the barcodes grouped by facility. A driver types the short codes of the facilities they're bagging for, and only those barcodes show. The driver then scans them with a separate handheld scanner. The board itself doesn't record scans.
- **A route planner** that numbers stops in the order the driver taps them, then opens them in Google Maps in that order. New drivers used it to learn where the facilities were. Once they knew, few needed it, so I took it off the menu on September 1.
- **Fixes after launch:** barcodes that were squeezed until the edges a scanner reads blurred; a search that found nothing when a driver typed two facilities; and an offline copy that opened blank.

## Results

- 12 delivery drivers used it in 2026.
- By my own estimate, finding one barcode took about 30 seconds in the old Google Doc. On the board it took about 10 seconds by scrolling, and about 2 seconds once a driver typed the facility's code.

## The analysis behind it

[Read the short write-up](route-app-writeup.md): the problem, requirements, user stories, tests and who did what.

## Privacy

This app supports prescription deliveries, so nothing here shows patient names, addresses, medications or any other health information. The screenshots use made-up facilities, fake barcodes and the addresses of public buildings.

## Screenshots

**The barcode board: every stop's barcode, grouped by facility**

![The barcode board: every stop's barcode, grouped by facility](screenshots/01-scan.png)

**The route planner: stops by zone, north to south, with three picked and numbered**

![The route planner: stops by zone, north to south, with three picked and numbered](screenshots/02-route.png)

**Searching the board by facility code, here for two facilities**

![Searching the board by facility code, here for two facilities](screenshots/03-done.png)
