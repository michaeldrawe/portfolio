# Delivery barcode board

**By Michael Drawe.** I designed this app from my own work as a pharmacy delivery driver and built it by directing AI coding tools. These documents were written with AI help in December 2026, after the app was built. Pharmacy, patient, address and barcode details are left out.

## Summary

New delivery employees took too long to bag their medications and too long to find the places they were delivering to. The app puts every delivery barcode on one screen with one search box. Its route planner opens the driver’s stops in Google Maps, in the order they choose. 12 delivery drivers used the app in 2026. Many used the planner until they knew where the facilities were, and few needed it after that.

| Finding one barcode | Time, my estimate |
| --- | --- |
| Before: scrolling the pharmacy’s Google Doc | About 30 seconds |
| With the app: scrolling | About 10 seconds |
| With the app: typing the facility’s code | About 2 seconds |

These are my estimates from doing the job. They weren’t timed.

| What drivers needed | Where it stands |
| --- | --- |
| See only the barcodes for the bags in front of them | Works. Passed on made-up stops, December 22, 2026 |
| Open their stops in maps, in their own order | Works. The directions link came out right. It hasn’t been opened on a phone in testing yet |
| Put a stop the pharmacy requires first | Partly. It works only if the driver taps that stop before the others |
| Tell me what isn’t working | Doesn’t work. Messages were saved to a server log and never reached me |

**What’s next:** fix the last two, then time a driver finding one facility’s barcode both ways, to check my estimates. A whole bagging run isn’t a fair test, because the amount of medication and when it arrives both vary. So I don’t claim time saved per run.

## 1. The problem

Every bag has a route code. The board shows 71 barcodes for 24 facilities, counted from the app’s code as of December 3, 2026. The app’s data holds 78 barcodes for 27 facilities, because three facilities are hidden from the board. New employees lost time in two places:

- **Bagging:** finding the right barcode to scan for each bag.
- **Finding the place:** typing in addresses, one stop at a time.

**Before the app:** the pharmacy pasted a picture of every barcode into one Google Doc. Drivers scrolled through it on a computer or printed it, then scanned the barcode they needed. They couldn’t type a facility to find it. They looked at one barcode after another, or remembered the order.

**What it cost:** the pharmacy pays employees for the time they’re clocked in, so it also paid for the searching. The app cuts that searching. The time it saves hasn’t been measured, only estimated.

**Drivers don’t all bag the same way.** I saw three ways:

- **As it comes:** bag each facility’s medications as soon as the pharmacy hands them over.
- **Most first:** start with whichever facility has the most.
- **At the end:** wait until everything has come in.

The search box works for all three, because a driver can type any facility’s code at any time, one or several at once.

**Left out on purpose:** the app doesn’t record scans or confirm deliveries, because a separate handheld scanner reads the barcodes. It doesn’t choose the order of stops, and it holds no patient information.

## 2. How a delivery run works

![A flowchart in three columns: pharmacy, driver and the app. The pharmacy hands over the medications to bag. The driver types the codes of the facilities being bagged, the app shows only those barcodes, and the driver scans them while bagging. The driver picks a route: South, Central, North or North Pole. The app lists that route’s stops, sorted how they like. The pharmacy clips the bins, red first and blue second. If there are red or blue clips, the driver taps those stops first, even if they’re far, then the others in order, nearest next. The app numbers the stops in the order tapped and opens them in that order in Google Maps. The driver drives the stops in that order.](route-app-delivery-run.png)

*One delivery run, from the pharmacy to the last stop*

The step that takes judgment is the order of stops. Closest first saves the most time. But when the pharmacy needs one facility’s medication there first, that stop goes first, even if it’s the farthest.

The pharmacy marks that order on the medication bins: a red clip goes first, a blue clip second and no clip last. The driver reads the clips and taps the stops in that order. The app doesn’t show the colors or check the order.

## 3. Requirements

These are the 10 that matter most, out of 16. The numbers come from the full list.

| No. | The app has to | Why | Priority | Works today? |
| --- | --- | --- | --- | --- |
| R1 | Show one barcode for every active stop, labeled with the code printed on the bag | The code is the only thing the driver has in hand | Must | Yes |
| R2 | Find a stop by any part of its code, in capitals or not | Typing beats scrolling | Must | Yes |
| R3 | Draw every barcode at a size a handheld scanner can read | A shrunk barcode looks fine but may not scan | Must | Yes |
| R4 | Say so plainly when nothing matches | A blank screen looks like a broken app | Must | Yes |
| R6 | Keep working without internet after the first visit | Signal drops | Must | Built, test not run yet |
| R7 | Show several facilities at once, with a space between their codes | A driver knows which facilities they’re delivering for, and needs to see only those | Should | Yes |
| R12 | Number each stop in the order the driver taps it | The driver knows the right order that day | Must | Yes |
| R13 | Open the stops in that order in Google Maps | Nobody has to type addresses | Must | Yes |
| R15 | Get drivers’ messages to me | So I can fit the app to how they work | Should | No |
| R16 | Let a required stop go first | The pharmacy’s rule | Must | Partly |

**Decisions along the way**

| When | Decision | Why | What it cost |
| --- | --- | --- | --- |
| Sep 1, 2026 | Open straight on the barcodes and take the route planner off the menu | Drivers used the planner to learn where the facilities were. Once they knew, few still needed it, and its menu stood in front of the barcodes | The planner opens only at its own address, so a new driver has to be told where it is |
| Sep 17, 2026 | Keep a copy on each device | The board has to work without a signal | Stop details sit on every device that opens it |
| Nov 6, 2026 | Remove the filters, sorting and settings, and keep one search box | No device can get stuck on a view someone else set | People who liked a saved view lost it |

## 4. User stories

**Find a barcode by its code (R1, R2, R4)**

As a driver holding a bag, I want to type its code, so that I can scan the right barcode without scrolling.

- Given the board is open, when I type part of a code, then only the stops with that text show.
- Given I type in capitals or small letters, then the results are the same.
- Given nothing matches, then the screen says so and repeats what I typed.

**See only the facilities I’m bagging (R7)**

As a driver bagging for several facilities, I want to type all their codes at once, so that the rest stay out of my way.

- Given I type two codes with a space between them, then the stops for both show.
- Given one code matches nothing, then the stops for the other still show.

**Work without a signal (R6)**

As a driver with no signal, I want the board to open anyway, so that I can keep working.

- Given this device has opened the board before, when it has no internet, then every stop shows with an “offline copy” label.
- Given it has never opened the board, then a message says to connect once, with a button to try again.

**Set my own order (R12, R16)**

As a driver, I want to tap stops in the order I’ll visit them, so that a stop the pharmacy requires can go first.

- Given I tap three stops, then they’re numbered 1, 2 and 3 in the order I tapped.
- Given I tap a numbered stop again, then it comes off and the rest renumber.
- Given I’ve already numbered some stops, when the pharmacy requires another one first, then I can move it to number 1. **Not possible today.**

**Open my stops in maps (R13)**

As a driver, I want directions through my stops in my order, so that I can start driving without typing addresses.

- Given I’ve numbered 10 stops or fewer, when I press Maps, then Google Maps gets them in my order.
- Given I’ve numbered more than 10, then the app splits them into trips, and each trip starts where the last one ended.

## 5. Test plan and results

These ran on December 22, 2026, with made-up stops only. An AI tool ran the app’s own code.

**Ready to release when:** every “must” test passes on one phone and one computer, and the scanner reads every barcode it’s tried on.

| No. | Checks | What was done | What should happen | Result |
| --- | --- | --- | --- | --- |
| T1 | R2 | Searched “pine” | The 3 PINE stops show | Pass |
| T2 | R2 | Searched “PINE”, then “PiNe-b” | 3 stops, then only PINE-B | Pass |
| T4 | R7 | Searched “lake pine” | The LAKE and PINE stops show | Pass |
| T5 | R4, R7 | Searched “pine zzz”, then “zzz” | 3 stops, then none | Pass |
| T6 | R3 | Worked out the card at 13 barcode sizes | The barcode and its blank margins always fit | Pass. No scanner used |
| T16 | R12 | Tapped three stops from three routes | They’re numbered 1, 2, 3 | Pass |
| T17 | R12 | Tapped number 2 again | It comes off, and number 3 becomes 2 | Pass |
| T18 | R16 | Numbered two stops, then added a required one | It can become number 1 | **Not met.** It becomes 3 |
| T19 | R13 | Tapped three stops, then pressed Maps | One link, in the order tapped | Pass for the link. Not opened on a phone |
| T20 | R13 | Picked 12 stops, then pressed Maps | Two trips, joined end to end | Pass: 10 stops, then 2 |
| T22 | R15 | Read the code behind the suggestion box | A suggestion reaches me | **Not met.** It goes only to a server log |

Nine tests from the full plan need a screen, a phone and a handheld scanner, and haven’t been run. The two that matter most are scanning 10 barcodes off the board (R3) and opening it with no internet (R6).

**Three real defects, already fixed**

| What went wrong | Why | Fixed | How it’s guarded now |
| --- | --- | --- | --- |
| Barcodes were shrunk to fit their cards, which can blur the lines a scanner reads | The barcode was wider than the space it had | Aug 6, 2026 | The card is built around the barcode. T6 checks the fit |
| Searching for two facilities found nothing | The app looked for both codes as one piece of text | Sep 10, 2026 | A space now separates two searches. T4 and T5 check it |
| The offline copy opened blank | The files weren’t saved and read back correctly. The first check missed it because the page was still in memory | Sep 17, 2026 | The check now closes the app and reopens it later |

**Where that leaves it:** not ready to sign off. The search and the route order work. The required stop, the messages and the nine tests are still open.

## 6. Who did what

- **My part:** I saw the problem from the driver’s seat, decided what the app had to do, and kept changing it as drivers used it. I worked out what drivers were having trouble with, and took out the parts they didn’t need.
- **AI tools:** wrote the code, ran the tests above and helped write these documents from the code, its change history and my account of how drivers used it.
