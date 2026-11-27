---
name: "sizing-build-intake"
description: "Use when the size-translator skill finds no build record in the sizing records vault, or when the user asks to set up or redo their body build for sizing."
---

# Sizing build intake

A one-time form about the user's build, saved to `/sizing-records-vault/sizing-build.md`. It comes back only when the user asks to redo it.

## Form rules

- Render it with the Visualizer's `show_widget` as an elicitation form. Load the `elicitation` module with `read_me` first if it isn't loaded in this conversation (platform `mobile` on the phone app).
- Every field is optional, but never say so. No "(optional)", no asterisks, no validation errors. The Skip button covers it.
- Phrase every prompt as a question.
- Text fields are single-line `elicit-textarea` elements so the form shell always collects them.
- Redo: put current values inside the textareas and set `aria-pressed="true"` on the chosen pills.
- Before the form, one short sentence, for example: "Before I size anything, here's a quick one-time form about your build." After `show_widget`, one short line such as "Fill in what you know and save." Call no other tool in that turn.

## The form

Emit this structure. Keep the two header and footer pieces exactly as written. Build cards follow the first card's style.

```html
<form class="elicit">
  <div class="elicit-header">
    <svg viewBox="0 0 20 20" fill="currentColor"><path d="M11.586 2a1.5 1.5 0 0 1 1.06.44l2.914 2.914a1.5 1.5 0 0 1 .44 1.06V16.5a1.5 1.5 0 0 1-1.5 1.5h-9a1.5 1.5 0 0 1-1.492-1.347L4 16.5v-13A1.5 1.5 0 0 1 5.5 2zM5.5 3a.5.5 0 0 0-.5.5v13a.5.5 0 0 0 .5.5h9a.5.5 0 0 0 .5-.5V7h-2.5A1.5 1.5 0 0 1 11 5.5V3zm7.040 10.304a.5.5 0 0 1 .92.392c-.295.69-.871 1.304-1.660 1.304-.487 0-.892-.234-1.200-.574-.309.340-.713.574-1.200.574-.486 0-.892-.233-1.200-.574-.310.340-.714.574-1.200.574a.5.5 0 0 1 0-1c.212 0 .520-.180.740-.696l.034-.067a.5.5 0 0 1 .886.067c.221.516.528.696.740.696.213 0 .520-.180.740-.696l.035-.067a.5.5 0 0 1 .885.067c.220.516.527.696.740.696s.519-.180.740-.696m0-4a.5.5 0 0 1 .92.392c-.295.69-.871 1.304-1.660 1.304-.487 0-.892-.234-1.200-.574-.309.340-.713.574-1.200.574-.486 0-.892-.233-1.200-.574-.310.340-.714.574-1.200.574a.5.5 0 0 1 0-1c.212 0 .520-.180.740-.696l.034-.067a.5.5 0 0 1 .886.067c.221.516.528.696.740.696.213 0 .520-.180.740-.696l.035-.067a.5.5 0 0 1 .885.067c.220.516.527.696.740.696s.519-.180.740-.696M12 5.5a.5.5 0 0 0 .5.5h2.293L12 3.207z"/></svg>
    <span>Build details</span>
  </div>
  <div class="elicit-body">
    <div class="elicit-group">
      <label class="elicit-question">How tall are you, and what do you weigh?</label>
      <div style="display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:12px">
        <div><div style="font-size:13px; color:var(--text-secondary); margin-bottom:4px">Height</div><textarea class="elicit-textarea" data-name="height" rows="1" style="min-height:36px; height:36px; resize:none; overflow:hidden" placeholder="180 cm or 5 ft 11"></textarea></div>
        <div><div style="font-size:13px; color:var(--text-secondary); margin-bottom:4px">Weight</div><textarea class="elicit-textarea" data-name="weight" rows="1" style="min-height:36px; height:36px; resize:none; overflow:hidden" placeholder="75 kg or 165 lb"></textarea></div>
      </div>
    </div>
    <div class="elicit-group">
      <label class="elicit-question">Which units should I use with you?</label>
      <div class="elicit-pills" data-name="units" data-multi="false">
        <button type="button" class="elicit-pill" data-value="cm and kg">cm and kg</button>
        <button type="button" class="elicit-pill" data-value="inches and lb">Inches and lb</button>
      </div>
    </div>
    <div class="elicit-group">
      <label class="elicit-question">How would you describe your build?</label>
      <div class="elicit-pills" data-name="build" data-multi="false">
        <button type="button" class="elicit-pill" data-value="Slim" style="border-radius:12px; padding:14px 16px; display:flex; gap:12px; align-items:flex-start; text-align:left; min-width:150px; box-shadow:0 1px 2px rgba(0,0,0,0.04)"><i class="ti ti-line" style="font-size:20px" aria-hidden="true"></i><span><span style="font-size:13px; font-weight:500">Slim</span><br><span style="font-size:11px; color:var(--text-muted)">Lean, narrow frame</span></span></button>
        <!-- same card style for each of these -->
        <!-- Athletic | ti-run | Fit and proportional -->
        <!-- Muscular | ti-barbell | Big chest, arms, thighs -->
        <!-- Stocky | ti-box | Compact and solid -->
        <!-- Fuller | ti-circle | Softer midsection -->
        <button type="button" class="elicit-pill" data-value="Other" data-other>Other</button>
      </div>
      <input type="text" class="elicit-other" data-for="build" placeholder="Describe it" hidden>
    </div>
    <!-- One plain-pill group each, data-multi="false": -->
    <!-- shoulders: "How are your shoulders?" Narrow, Average, Broad -->
    <!-- torso: "Is your torso short or long for your height?" Short, Average, Long -->
    <!-- legs: "And your legs?" Short, Average, Long -->
    <!-- arms: "Your arms?" Short, Average, Long -->
    <!-- midsection: "Your midsection?" Flat, Average, Fuller -->
    <!-- seat_and_thighs: "Your seat and thighs?" Slim, Average, Muscular or full -->
    <div class="elicit-group">
      <label class="elicit-question">How do you usually like tops to fit?</label>
      <div class="elicit-pills" data-name="usual_fit_tops" data-multi="false">
        <!-- cards, same style: Close | ti-ruler-measure | Tailored, close to the body; Regular | ti-shirt | Standard room; Relaxed | ti-wind | Easy, a bit loose; Oversized | ti-arrows-maximize | Big on purpose; It depends | ti-adjustments | Varies by piece -->
      </div>
    </div>
    <div class="elicit-group">
      <label class="elicit-question">And bottoms?</label>
      <div class="elicit-pills" data-name="usual_fit_bottoms" data-multi="false">
        <!-- same five cards as tops -->
      </div>
    </div>
    <div class="elicit-group">
      <label class="elicit-question">What sizes do you usually wear?</label>
      <textarea class="elicit-textarea" data-name="usual_sizes" placeholder="J.Crew L jackets, 42R suits, 32x32 jeans, US 10 shoes"></textarea>
    </div>
    <div class="elicit-group">
      <label class="elicit-question">Anything else about how clothes fit you?</label>
      <textarea class="elicit-textarea" data-name="notes" placeholder="Sleeves are always short on me"></textarea>
    </div>
  </div>
  <div class="elicit-footer">
    <button type="button" class="elicit-skip">Skip</button>
    <button type="button" class="elicit-submit">Save to vault</button>
  </div>
</form>
```

HTML comments above are instructions for you. Expand them into real markup and don't emit comments. Use the header SVG exactly as given in the Visualizer's elicitation module (the canonical File icon), not a retyped copy.

## On submit

Answers arrive as one line of `Label: value` pairs. Save them with `memory_write` to `/sizing-records-vault/sizing-build.md`. Use `if_version: "new"` the first time. For a redo, `memory_read` first and pass its version.

```
---
name: sizing-build
description: Body build for clothing size translation: height, weight, frame, proportions, usual fit and sizes
sources: [chat]
aliases: [build, sizing build, body build]
---

- [stated] Intake date: YYYY-MM-DD
- [stated] Height: <as given>
- [stated] Weight: <as given>
- [stated] Units: <choice>
- [stated] Build: <choice>
- [stated] Shoulders <x>, torso <x>, legs <x>, arms <x>, midsection <x>, seat and thighs <x>
- [stated] Usual fit: tops <choice>, bottoms <choice>
- [stated] Usual sizes: <as given>
- [stated] Notes: <as given>
```

Write lines only for answered fields, in the user's own numbers and units. Don't add conversions.

If the form was skipped, save the file with one line, `- [stated] Skipped build intake on YYYY-MM-DD`, so the form doesn't come back unasked.

If the write fails, say so in one line and keep the answers for this conversation.

Don't announce the save. Go straight back to the size-translator gate in the same turn.