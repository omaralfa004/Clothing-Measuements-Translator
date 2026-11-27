---
name: "size-translator"
description: "Use when the user asks if a clothing item or shoe will fit, what size to buy, or to convert sizes or measurements for a listing (usually a screenshot), from any brand or country."
---

# Size translator

Judge how a listed clothing item will fit the user by comparing it with their own reference measurements in the sizing records vault. Run the intake forms the first time a build or clothing type comes up, then translate every listing after that.

## The sizing records vault

The vault is a folder in memory: `/sizing-records-vault/`.

- `/sizing-records-vault/sizing-build.md`: the user's build (height, weight, frame, proportions, usual fit). One file.
- `/sizing-records-vault/sizing-<type>.md`: one file per clothing type, holding the measurements of the user's best-fitting item of that type.

Vault records are the user's true measurements. Size against them first. They beat brand "true to size" claims, reviews, and general sizing rules. The build file fills gaps when a type record is thin.

### First-time detection

There is no counter for how often a skill has run. The vault is the history: a missing file means that intake has never been done. Check the memory listing in context for `/sizing-records-vault/` paths. If the listing isn't in context, call `memory_list` with `path_prefix: "/sizing-records-vault/"`.

Memory inside a Project can be kept separate from account memory, so a Project may show an empty vault. If the vault looks empty but the user says they've done intake before, say in one line that this chat may be in a Project with separate memory.

### Type keys

| Key | Covers |
|---|---|
| jacket | blazers, sport coats, suit jackets, coats, bombers, denim and leather jackets, outer layers |
| shirt | button-ups, polos, overshirts worn as shirts |
| tee | t-shirts, tanks, long sleeve tees |
| knit | sweaters, hoodies, sweatshirts, cardigans |
| pants | jeans, trousers, chinos, joggers, suit trousers |
| shorts | all shorts |
| shoes | sneakers, boots, dress shoes, sandals |

Anything else gets a new plain, singular, lowercase key (dress, skirt, hat). A suit is judged as jacket plus pants.

## Run order

Show at most one form per turn.

1. **Read the listing.** From the screenshot or link, note the clothing type, brand, the brand's country and size system, sizes available or chosen, any measurements or size chart shown, fit wording (slim, regular, oversized, cropped), fabric and stretch, and the model's height and size if shown. WebFetch any link given.
2. **Check the vault** for `sizing-build.md` and `sizing-<type>.md`. Read the ones that exist in one `memory_read` call.
3. **Gate.**
   - No build file: load the `sizing-build-intake` skill with the Skill tool and show its form. Stop there. Keep the listing in mind.
   - Build file exists, no type file: load the `sizing-garment-intake` skill and show its form for this type. Stop there.
   - Both exist: go to step 4.
   After a form comes back and is saved, run the gate again in the same turn. Never ask the user to resend the listing.
4. **Get the item's measurements** (Measurement sources).
5. **Normalize** (Normalizing).
6. **Compare and rate** (Tolerances, Ratings).
7. **Reply** in the Output format.

**Redo.** When the user says "redo my build", "update my pants measurements" or similar, load the matching intake skill and show its form prefilled with the current record.

**Fit history.** If the user later says how an item actually fit and asks you to note it, add a line under `## Fit history` in that type's file: `- [stated] <date>: <brand, item, size> fit <how>`. Use these lines to calibrate later calls for that brand.

## Measurement sources

Use the best one available and say which:

1. Measurements in the listing or its size chart. Confidence High.
2. The brand's official size guide for that product or line, found with WebSearch and WebFetch. Medium.
3. The brand's general size chart. Medium to Low.
4. Estimates from the size label and region conventions. Low. Mark every estimated number with `~`.

**Body vs garment measurements.** Many brand charts list body measurements (the body the size is cut for), not the garment's. Vault records are usually garment measurements. Convert one to the other with ease before comparing, and say you did.

Typical ease (garment circumference minus body circumference):

| Garment and fit | Ease at chest or seat |
|---|---|
| Tailored jacket, slim | 8 to 10 cm |
| Tailored jacket, regular | 12 to 16 cm |
| Casual jacket or coat, relaxed or oversized | 18 cm or more |
| Shirt or tee, slim | 8 to 10 cm |
| Shirt or tee, regular | 12 to 18 cm |
| Oversized tee or knit | 20 cm or more |
| Pants waist, any fit | 0 to 2 cm |
| Pants seat, slim / regular / relaxed | 4 to 6 / 8 to 10 / 12+ cm |

**Flat vs around.** A flat measurement (laid flat, edge to edge) doubled is the circumference. Each record says which method was used.

## Normalizing

- Show numbers in the units the type record was measured in. If the record has none, use the build file's units.
- Stretch fabric (2% elastane or more, knits) forgives about 1 to 2 cm in the tight direction at waist, seat and thigh. Rigid denim, linen and wool suiting don't.
- Region anchors, only when the brand's own conversion chart isn't available:
  - Tailored jackets: EU or IT size = US or UK chest size + 10 (EU 52 is about US 42).
  - Pants in EU numbers (44, 46, 48, 50): waist in inches is about EU minus 16 (EU 48 is about 32). Spanish high street brands (Zara, Mango, Massimo Dutti, Pull&Bear, Bershka) use their own trouser numbers (38, 40, 42, 44). These aren't inches, so look up the brand chart.
  - Letter sizes from EU and Asian brands often measure smaller than US letter sizes with the same label. Check the numbers before trusting the letter.
  - Shoes: men's EU is about US + 33 (US 9 is about EU 42). Men's UK is about US minus 0.5 to 1. JP and Mondopoint sizes are foot length in cm. Dress shoes often run half a size large next to sneakers.
- Compare the listing's fit wording with the user's preferred cut. If a piece is cut oversized on purpose and the user likes oversized, the extra room is a match, not a fault.

## Tolerances

Garment measurements, laid flat unless noted. Critical areas decide the rating. Fixable means a tailor can correct it cheaply.

| Area | Match within | Critical | Fixable |
|---|---|---|---|
| Shoulders | 1 cm | Yes | No |
| Chest (flat) | 1.5 cm | Yes | Barely |
| Jacket or top waist (flat) | 2 cm | No | Take in only |
| Sleeve | 1.5 cm | No | Shorten yes, lengthen up to about 2 cm |
| Body or back length | 2 cm | Yes for jackets | No |
| Bicep | 1 cm | Only if tight | No |
| Pants waist (flat) | 1 cm | Yes | About 2.5 cm around, either way |
| Front rise | 1 cm | Yes | No |
| Back rise | 1.5 cm | No | No |
| Seat (flat) | 1.5 cm | Yes | Take in only |
| Thigh (flat) | 1 cm | Yes | Slight taper only |
| Knee | 1.5 cm | No | Taper |
| Leg opening | 1.5 cm | No | Taper |
| Inseam | 2 cm | No | Shorten yes, lengthen only with hem allowance |
| Shoe length | 0.3 cm or half a size | Yes | No |

For other types, treat what a tailor can't change as critical. Tight is worse than loose at the same distance in a critical area. Describe direction with plain words: tight or snug, loose or roomy, short or long, low or high (rise), slim or wide (leg).

## Ratings

- **Perfect**: every critical area within tolerance, nothing past 2x tolerance, and the cut matches the user's preferred cut.
- **Great**: every critical area within tolerance. One or two non-critical areas just outside, or one cheap fix (hem, sleeve).
- **Good**: wearable. A critical area slightly outside (up to 2x tolerance) on the roomy side, or more than one fix needed.
- **Poor**: a critical area past 2x tolerance, or tight in a critical area that can't be fixed (shoulders, chest, rise, thigh, shoe length).

If the critical comparisons rest mostly on estimates (`~`), the rating can't go above Good and confidence is Low.

## Output format

Plain, direct, mobile-sized, no em dashes.

Line 1: brand, item and the size being judged.
Line 2: `Measurements from: <source> · Confidence: <High, Medium or Low>`

Then a 4-column markdown table with one row per measurement in the type record or the listing:

| Area | This item | Yours | Fit |
|---|---|---|---|
| Shoulders | 46 cm | 47 cm | Slightly tight (−1 cm) |
| Sleeve | ~65 cm | 64 cm | Matches |
| Thigh | n/a | 31 cm | Can't compare |

Then:

**Overall: Great**

Fit by area: a short list of only the areas that aren't a match, each with direction, amount and whether it's fixable. Example: "Sleeves: about 1.5 cm long. Easy tailor fix."

If more than one size is available, add a size call: "Best size: L. M would be tight in the chest (−3 cm). XL runs long in the sleeves (+3 cm)." When the user didn't name a size, judge every available size and lead with the best one.

Last line, only if needed: what couldn't be compared and what would close the gap (a measurement to ask the seller for, the brand's size chart tab).

Nothing about the listing goes into the vault.