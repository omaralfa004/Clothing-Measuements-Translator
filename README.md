# Sizing skills for Claude

Three Claude skills that tell you how a piece of clothing will fit before you buy it. You save your own measurements once. After that, you send a screenshot of a listing or size chart and get a table comparing the item to you, plus a fit rating.

The comparison is only as good as the measurements behind it. A listing with real garment measurements gives a confident answer. A listing with just "M" gives an estimate, and the result says so.

## How it works

The first time you ask about clothing, Claude shows a short form about your build: height, weight, frame, and how you like things to fit.

The first time you ask about a new type of clothing, such as jackets, pants or shoes, Claude shows a second form for the best-fitting piece you own of that type. You can attach its size chart or type in measurements. Every field is optional.

Both forms are saved to a folder in Claude's memory called `sizing-records-vault`. These records are what every later listing gets measured against.

From then on, each listing goes straight to a result:

- a table of each measurement, the item's number next to yours, and how it compares
- an overall rating: Perfect, Great, Good or Poor
- the specific problem areas, like "sleeves about 1 in long, easy tailor fix"
- which size to get, when the listing offers more than one

If you later tell Claude how something actually fit, it can note that and use it for the same brand next time.

## What's in the folder

| Skill | Job |
|---|---|
| `size-translator` | Reads the listing, checks your records, runs the forms when needed, and rates the fit |
| `sizing-build-intake` | The one-time build form |
| `sizing-garment-intake` | The one-time form for each clothing type |

## Setup

1. Download this folder.
2. In the Claude desktop app, open a chat and use "Add folder" from the + menu to add it.
3. Ask Claude: "Look through this folder and set up the sizing skills for me."
4. Save all three skills when the cards appear. `size-translator` hands off to the other two, so it needs them.

Then send a screenshot of any clothing listing to start.

## Limits

- The ratings come from measurements and set tolerances. They don't account for fabric drape or how the cut looks on you.
- Brand size charts sometimes list body measurements instead of garment measurements. Claude converts between them with standard ease allowances, which is an approximation.
- In a Claude Project with separate memory, your records won't carry over from outside the Project.
