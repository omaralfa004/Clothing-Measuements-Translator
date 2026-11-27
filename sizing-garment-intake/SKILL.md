---
name: "sizing-garment-intake"
description: "Use when the size-translator skill finds no record for a clothing type (jacket, pants, shoes, and so on) in the sizing records vault, or when the user asks to set up or redo measurements for a clothing type."
---

# Sizing garment intake

A one-time form per clothing type that records the user's best-fitting item of that type. Saved to `/sizing-records-vault/sizing-<type>.md`, using the type keys from the size-translator skill. It comes back only when the user asks to redo it.

## Form rules

- Render it with the Visualizer's `show_widget` as an elicitation form. Load the `elicitation` module with `read_me` first if it isn't loaded in this conversation (platform `mobile` on the phone app).
- Header title: `<Type> details` in sentence case ("Pants details", "Jacket details", "Shoes details"). Use the canonical File icon SVG from the elicitation module, exactly.
- Every field is optional, but never say so. No "(optional)", no asterisks, no validation errors. Skip covers it.
- Phrase every prompt as a question.
- Text fields are single-line `elicit-textarea` elements (style below) so the shell always collects them.
- Prefill: if memory already names a best-fitting item for this type (for example a clothing sizes file), put it in the reference item fields. For a redo, prefill everything from the current record.
- Before the form, one short sentence, for example: "First pants listing, so here's a one-time form for your best-fitting pair." After `show_widget`, one short line such as "Fill in what you have and save." Call no other tool in that turn.

Single-line field:

```html
<div><div style="font-size:13px; font-weight:500">Waist</div><div style="font-size:11px; color:var(--text-muted); margin-bottom:4px">Top of waistband, edge to edge</div><textarea class="elicit-textarea" data-name="waist" rows="1" inputmode="decimal" style="min-height:36px; height:36px; resize:none; overflow:hidden"></textarea></div>
```

Card option (for the card group):

```html
<button type="button" class="elicit-pill" data-value="Mid rise" style="border-radius:12px; padding:14px 16px; display:flex; gap:12px; align-items:flex-start; text-align:left; min-width:150px; box-shadow:0 1px 2px rgba(0,0,0,0.04)"><i class="ti ti-arrows-vertical" style="font-size:20px" aria-hidden="true"></i><span><span style="font-size:13px; font-weight:500">Mid rise</span><br><span style="font-size:11px; color:var(--text-muted)">Just below the navel</span></span></button>
```

## Group order

Every type's form uses this order inside `elicit-body`:

1. **Size chart upload, at the top.** Question: "Got the size chart or tag for your best-fitting <item>? Attach it here." Use the elicitation dropzone (`elicit-files`, `data-name="size_chart"`, canonical Upload icon) paired with a textarea, `data-name="chart_text"`, placeholder "or type the chart numbers for your size".
2. **Reference item.** "Which <item> fits you best?" A 2-column grid (`display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:12px`) with two single-line fields: `reference_item` (Brand and model) and `tag_size` (Size on the tag).
3. **Method.** "How did you measure it?" Two pill rows in one group: `units` (cm, Inches) and `method` (Laid flat, All the way around). Shoes skip `method`.
4. **Measurements.** "What does it measure?" A 2-column grid of single-line fields from the type's catalog below.
5. **Cut.** "How is it cut?" Plain pills, single select, `data-name="cut"`, last option Other with `data-other` and its `elicit-other` input.
6. **Card group.** The type's card question below, single select.
7. **Extra pills**, if the type lists one.
8. **What's off.** "Anything about it you'd change?" Multi-select pills, `data-name="would_change"`, from the type's list, ending with "It's right as is" and Other.
9. **Notes.** "Anything else I should know?" Textarea, `data-name="notes"`.

Footer: `elicit-skip` "Skip" and `elicit-submit` "Save to vault".

## Field catalogs

Format: `data_name` · Label · Hint (5 words or fewer).

### jacket
- `shoulders` · Shoulders · Seam to seam, across back
- `chest` · Chest · Pit to pit, buttoned
- `waist` · Waist · Narrowest point, buttoned
- `hem` · Hem · Across the bottom edge
- `back_length` · Back length · Collar seam to hem
- `front_length` · Front length · Shoulder top to hem
- `sleeve` · Sleeve · Shoulder seam to cuff
- `sleeve_from_center_back` · Sleeve from center back · Collar center to cuff
- `bicep` · Bicep · 2.5 cm below armpit
- `armhole` · Armhole · Armpit to shoulder seam
- `cuff` · Cuff · Across the opening

Cut: Slim, Tailored, Regular, Relaxed, Boxy, Oversized.
Cards, `length`, "How long is it?": Cropped (ends at the belt), Standard (covers the waistband), Longline (covers the seat), Long coat (knee or lower).
Extra, `worn_over`, multi, "What do you wear under it?": T-shirt, Shirt, Sweater, Hoodie.
Would change: Sleeves a bit long, Sleeves a bit short, Tight across the back, Snug when buttoned, Shoulders a bit wide, Short in the body.

### shirt
- `collar` · Collar · Button to buttonhole, flat
- `shoulders` · Shoulders · Seam to seam, across back
- `chest` · Chest · Pit to pit, buttoned
- `waist` · Waist · Narrowest point
- `hem` · Hem · Across the bottom edge
- `body_length` · Body length · Collar seam to hem, back
- `sleeve` · Sleeve · Shoulder seam to cuff end
- `sleeve_from_center_back` · Sleeve from center back · Collar center to cuff
- `bicep` · Bicep · 2.5 cm below armpit
- `cuff` · Cuff · Around, buttoned

Cut: Slim, Tailored, Regular, Relaxed, Boxy.
Cards, `wear`, "How do you wear it?": Tucked (long tails), Untucked (straight, shorter hem), Either way.
Would change: Sleeves a bit long, Sleeves a bit short, Tight across the chest, Billows at the waist, Collar tight, Too long untucked.

### tee
- `shoulders` · Shoulders · Seam to seam
- `chest` · Chest · Pit to pit
- `waist` · Waist · Midway down the body
- `hem` · Hem · Across the bottom edge
- `body_length` · Body length · Shoulder top to hem
- `sleeve` · Sleeve · Shoulder seam to opening
- `sleeve_opening` · Sleeve opening · Across the opening
- `bicep` · Bicep · 2.5 cm below armpit
- `neck_opening` · Neck opening · Seam to seam, across

Cut: Fitted, Regular, Relaxed, Boxy, Oversized.
Cards, `length`, "Where does it end?": Cropped (above the belt), Standard (at the belt), Long (below the belt).
Would change: Sleeves too long, Tight on the arms, Short in the body, Too long, Neck too wide, Shoulders drop too far.

### knit
- `shoulders` · Shoulders · Seam to seam
- `chest` · Chest · Pit to pit
- `body_length` · Body length · Shoulder top to hem
- `sleeve` · Sleeve · Shoulder seam to cuff
- `sleeve_from_center_back` · Sleeve from center back · Collar center to cuff
- `bicep` · Bicep · 2.5 cm below armpit
- `hem` · Hem · Across the rib, relaxed
- `cuff` · Cuff · Across, relaxed

Cut: Fitted, Regular, Relaxed, Boxy, Oversized.
Cards, `shoulder`, "What kind of shoulder?": Set-in (seam at the shoulder), Drop shoulder (seam on the arm), Raglan (seam to the collar).
Would change: Sleeves too long, Sleeves too short, Short in the body, Tight on the arms, Hem rides up, Too boxy.

### pants
- `waist` · Waist · Top of waistband, edge to edge
- `front_rise` · Front rise · Crotch seam to waistband, front
- `back_rise` · Back rise · Crotch seam to waistband, back
- `seat` · Seat · Widest point across the seat
- `thigh` · Thigh · 2.5 cm below crotch
- `knee` · Knee · Halfway down the inseam
- `leg_opening` · Leg opening · Across the hem
- `inseam` · Inseam · Crotch seam to hem
- `outseam` · Outseam · Waistband top to hem

Cut: Skinny, Slim, Straight, Tapered, Relaxed, Wide leg, Baggy, Bootcut.
Cards, `rise`, "Where does the waist sit?": Low rise (on the hips), Mid rise (just below the navel), High rise (at the navel or above).
Extra, `break`, single, "How should the hem land?": No break, Slight break, Full break, Stacked.
Would change: Waist a bit loose, Waist a bit tight, Long in the leg, Short in the leg, Tight in the thighs, Roomy in the seat.

### shorts
- `waist` · Waist · Top of waistband, edge to edge
- `front_rise` · Front rise · Crotch seam to waistband
- `seat` · Seat · Widest point across the seat
- `thigh` · Thigh · 2.5 cm below crotch
- `leg_opening` · Leg opening · Across the hem
- `inseam` · Inseam · Crotch seam to hem

Cut: Slim, Regular, Relaxed, Baggy.
Cards, `length`, "Where do they end?": Short (13 cm / 5 in inseam or less), Mid thigh (about 18 cm / 7 in), Near the knee (23 cm / 9 in or more).
Would change: Too short, Too long, Tight in the thighs, Waist loose, Leg opening too wide.

### shoes
In the reference item group, add a pill row `size_system` (US, UK, EU, JP or cm) under the two fields.
- `foot_length` · Foot length · Heel to longest toe, standing
- `foot_width` · Foot width · Widest point, standing
- `insole_length` · Insole length · Best pair's insole, if removable

Cut is replaced by `shoe_type`, "What kind of shoe is it?": Sneaker, Boot, Dress shoe, Loafer, Sandal.
Cards, `width`, "How wide are your feet?": Narrow, Standard, Wide, Extra wide.
Extra, `feel`, single, "How do you like them to feel?": Snug, A thumb's width of room.
Would change: Tight across the toes, Heel slips, Long at the toe, Pinches at the sides, Tight on the instep.

### Other types
Build 6 to 12 fields from what brand size charts for that type list, plus what a tailor would measure. Keep the same group order, with one cut pill group and one card group that matter for that type.

## Using an attached size chart

- Read the attached image. Find the row or column for the tag size. If no tag size was given and the chart has several sizes, use any size marked in the image. Otherwise ask in one line which size they wear before saving.
- Note whether the chart shows body measurements ("body", "to fit", a body figure) or garment measurements.
- Typed values beat chart values. Chart values only fill blanks, and get saved with `(from chart, body)` or `(from chart, garment)`.

## On submit

Save with `memory_write` to `/sizing-records-vault/sizing-<type>.md`. Use `if_version: "new"` the first time. For a redo, `memory_read` first, pass its version, and keep the `## Fit history` lines.

```
---
name: sizing-pants
description: Reference measurements for pants sizing, from the user's best-fitting pair; read for size translation
sources: [chat]
aliases: [pants measurements, jeans size, trouser size]
---

- [stated] Intake date: YYYY-MM-DD
- [stated] Reference item: Levi's 501, W32 L32
- [stated] Measured: laid flat, inches
- [stated] Waist: 16 in
- [stated] Front rise: 11 in
- [stated] Seat: 21 in (from chart, garment)
- [stated] Cut: straight; rise: mid; break: slight
- [stated] Would change: long in the leg
- [stated] Notes: <as given>

## Fit history
```

Write lines only for answered fields, in the user's own numbers and units. Don't add conversions.

If the form was skipped, save nothing. Translate the pending listing from the build file and the listing alone, with Low confidence and a rating cap of Good. The form comes back the next time this type comes up.

If the write fails, say so in one line and use the answers for this conversation.

Don't announce the save. If a listing is waiting, go straight to size-translator step 4 and translate it in the same turn. If not (setup only), reply "Send a listing when you're ready."