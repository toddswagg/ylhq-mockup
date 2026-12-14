# Yellow Letter HQ – Design it with AI – All Products

Each section below is one prompt. Copy one section into Grok, ChatGPT, Claude or any AI design tool.

# Letter with #10 Envelope – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** 8.5 in wide x 11 in high (letter); envelope 9.5 in wide x 4.125 in high
- **Bleed:** None on the letter. Export at exactly 8.5 x 11 in.
- **Safe margin:** 1 in on the letter (single-sided)
- **Cut and folds:** Cut line is the trim size. The letter is folded in thirds to fit the #10 envelope: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- **Printed sides:** 1

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | envelope | page 1 | x 3.03–9.00 in, y 1.66–3.25 in |
| USPS barcode (IMb) | envelope | page 1 | x 3.11–9.00 in, y 2.65–3.64 in |
| Return address | envelope | page 1 | x 0.25–7.73 in, y 0.21–1.26 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| Fold lines | letter | page 1 | keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds) |
| YLHQ production marks | letter | page 1 | x 0.25–1.75 in, y 10.25–10.75 in |
| YLHQ production marks | letter | page 1 | x 0.25–2.08 in, y 9.95–10.75 in |
| YLHQ production marks | envelope | page 1 | x 1.02–6.05 in, y 0.87–3.55 in |
| Top of letter | letter | page 1 | keep the top 2.0 in of the letter free of key content |

## Where these numbers come from
- Trim: YLHQ print template. Bleed none and safe margin 1 in: YLHQ single-sided letter files (double-sided versions use 0.16 in bleed and 0.25 in; prepress confirms). Folds: letter thirds (11 in / 3). Envelope zones: YLHQ print template. Postage keep-clear: conservative, upper right per USPS.

## Fonts
- Printed text: Arial, Calibri, ctorres, Lato, PremiumUltra16, PremiumUltra26

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Letter with #10 Envelope. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- envelope, page 1: Delivery address – x 3.03–9.00 in, y 1.66–3.25 in
- envelope, page 1: USPS barcode (IMb) – x 3.11–9.00 in, y 2.65–3.64 in
- envelope, page 1: Return address – x 0.25–7.73 in, y 0.21–1.26 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- letter, page 1: Fold lines – keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds)
- letter, page 1: YLHQ production marks – x 0.25–1.75 in, y 10.25–10.75 in
- letter, page 1: YLHQ production marks – x 0.25–2.08 in, y 9.95–10.75 in
- envelope, page 1: YLHQ production marks – x 1.02–6.05 in, y 0.87–3.55 in
- letter, page 1: Top of letter – keep the top 2.0 in of the letter free of key content

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 11 in high (letter); envelope 9.5 in wide x 4.125 in high
- Bleed: None on the letter. Export at exactly 8.5 x 11 in.
- Safe margin: 1 in on the letter (single-sided) inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. The letter is folded in thirds to fit the #10 envelope: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Dear {{FullName}}," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")?
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Paper color: white or yellow (where the website offers it)? Do you want a photo or logo, and where?
5. Does your design run color or photos to the edge? (The AI extends backgrounds past the trim to be safe.)
Only use these placeholders, typed exactly: {{AgentPhone}}, {{FullName}}, {{PropertyAddress}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Calibri, ctorres, Lato, PremiumUltra16, PremiumUltra26. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Letter with #10 Envelope, windowed – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds · Envelope window
- **Trim:** 8.5 in wide x 11 in high (letter); window envelope 9.5 in wide x 4.125 in high
- **Bleed:** None. Export at exactly 8.5 x 11 in.
- **Safe margin:** 1 in (the larger of the two values in YLHQ files; prepress confirms)
- **Cut and folds:** Cut line is the trim size. Folded in thirds so the address block shows through the window: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- **Window:** The delivery address and barcode must show through the envelope window. Keep that block exactly where the zones put it and nothing else inside the window area (zone plus 0.25 in).
- **Printed sides:** 1

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | letter | page 1 | x 1.38–5.50 in, y 2.19–2.84 in |
| USPS barcode (IMb) | letter | page 1 | x 0.71–4.04 in, y 2.81–3.15 in |
| Return address | letter | page 1 | x 1.04–3.12 in, y 0.42–1.14 in |
| Return address | envelope | page 1 | x 0.40–3.48 in, y 0.39–0.97 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| Envelope window | letter | page 1 | keep x 0.46–5.75 in, y 1.94–3.40 in clear on the letter (the address and barcode block plus 0.25 in) |
| Fold lines | letter | page 1 | keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds) |
| YLHQ production marks | letter | page 1 | x 3.16–7.97 in, y 0.44–2.20 in |
| YLHQ production marks | envelope | page 1 | x 0.40–2.65 in, y 0.97–1.14 in |

## Where these numbers come from
- Zones and bleed: YLHQ print template (the windowed letter has no master of its own; values are borrowed from the check letter, prepress confirms). Window clearance: USPS (the whole address and barcode stay visible through the window, 1/8 in from the window edges).

## Fonts
- Printed text: Arial, Bradley Hand ITC Std Bold, Lindy Med Blur, OLMhandwriting, Times New Roman, PremiumUltra family (PremiumUltra1–32; YLHQ handwriting-style set)

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Letter with #10 Envelope, windowed. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- letter, page 1: Delivery address – x 1.38–5.50 in, y 2.19–2.84 in
- letter, page 1: USPS barcode (IMb) – x 0.71–4.04 in, y 2.81–3.15 in
- letter, page 1: Return address – x 1.04–3.12 in, y 0.42–1.14 in
- envelope, page 1: Return address – x 0.40–3.48 in, y 0.39–0.97 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- letter, page 1: Envelope window – keep x 0.46–5.75 in, y 1.94–3.40 in clear on the letter (the address and barcode block plus 0.25 in)
- letter, page 1: Fold lines – keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds)
- letter, page 1: YLHQ production marks – x 3.16–7.97 in, y 0.44–2.20 in
- envelope, page 1: YLHQ production marks – x 0.40–2.65 in, y 0.97–1.14 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 11 in high (letter); window envelope 9.5 in wide x 4.125 in high
- Bleed: None. Export at exactly 8.5 x 11 in.
- Safe margin: 1 in (the larger of the two values in YLHQ files; prepress confirms) inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Folded in thirds so the address block shows through the window: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- Window: The delivery address and barcode must show through the envelope window. Keep that block exactly where the zones put it and nothing else inside the window area (zone plus 0.25 in).
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Dear {{FullName}}," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")?
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Paper color: white or yellow (where the website offers it)? Do you want a photo or logo, and where?
Only use these placeholders, typed exactly: {{AgentPhone}}, {{FullName}}, {{PropertyAddress}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Bradley Hand ITC Std Bold, Lindy Med Blur, OLMhandwriting, Times New Roman, PremiumUltra family (PremiumUltra1–32; YLHQ handwriting-style set). If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Letter with #10 Envelope, family style – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** 8.5 in wide x 11 in high (letter); #10 envelope 9.5 in wide x 4.125 in high
- **Bleed:** None. Export at exactly 8.5 x 11 in.
- **Safe margin:** 1 in
- **Cut and folds:** Cut line is the trim size. Folded in thirds: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- **Printed sides:** 1

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | envelope | page 1 | x 3.03–9.00 in, y 1.66–3.25 in |
| USPS barcode (IMb) | envelope | page 1 | x 3.11–9.00 in, y 2.65–3.64 in |
| Return address | envelope | page 1 | x 0.25–7.73 in, y 0.21–1.26 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| Fold lines | letter | page 1 | keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds) |
| YLHQ production marks | letter | page 1 | x 7.26–8.23 in, y 10.30–10.50 in |
| YLHQ production marks | envelope | page 1 | x 1.02–6.05 in, y 0.87–3.55 in |

## Where these numbers come from
- Trim, bleed, safe margin: YLHQ print template. Envelope zones: the #10 envelope master (same as Letter with #10 Envelope). Folds: letter thirds.

## Fonts
- Printed text: Arial, Calibri, ctorres, Lato, Lindy Med Blur

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Letter with #10 Envelope, family style. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- envelope, page 1: Delivery address – x 3.03–9.00 in, y 1.66–3.25 in
- envelope, page 1: USPS barcode (IMb) – x 3.11–9.00 in, y 2.65–3.64 in
- envelope, page 1: Return address – x 0.25–7.73 in, y 0.21–1.26 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- letter, page 1: Fold lines – keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds)
- letter, page 1: YLHQ production marks – x 7.26–8.23 in, y 10.30–10.50 in
- envelope, page 1: YLHQ production marks – x 1.02–6.05 in, y 0.87–3.55 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 11 in high (letter); #10 envelope 9.5 in wide x 4.125 in high
- Bleed: None. Export at exactly 8.5 x 11 in.
- Safe margin: 1 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Folded in thirds: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Hi {{FirstName}}," – "Dear {{LastName}} Family," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")?
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. Paper color: white or yellow (where the website offers it)? Do you want a photo or logo, and where?
Only use these placeholders, typed exactly: {{FirstName}}, {{LastName}}, {{AgentName}}, {{PropertyAddress}}, {{AgentPhone}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Calibri, ctorres, Lato, Lindy Med Blur. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Check Letter – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds · Envelope window
- **Trim:** 8.5 in wide x 11 in high (letter); window envelope 9.5 in wide x 4.125 in high
- **Bleed:** None. Export at exactly 8.5 x 11 in.
- **Safe margin:** 1 in
- **Cut and folds:** Cut line is the trim size. Always mailed in a windowed envelope, folded in thirds: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- **Window:** Always in a windowed envelope. The delivery address and barcode must show through the window. Keep the whole window area clear (zone plus 0.25 in) and keep the check itself outside it.
- **Printed sides:** 1

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | letter | page 1 | x 2.05–7.82 in, y 0.95–3.03 in |
| USPS barcode (IMb) | letter | page 1 | x 2.01–6.12 in, y 3.04–3.41 in |
| Return address | letter | page 1 | x 2.05–6.00 in, y 0.99–1.84 in |
| Return address | envelope | page 1 | x 0.40–3.48 in, y 0.39–0.97 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| Envelope window | letter | page 1 | keep x 1.76–8.07 in, y 0.70–3.66 in clear on the letter (the address and barcode block plus 0.25 in) |
| Fold lines | letter | page 1 | keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds) |
| YLHQ production marks | letter | page 1 | x 2.07–3.19 in, y 2.85–3.06 in |
| YLHQ production marks | envelope | page 1 | x 0.40–2.65 in, y 0.97–1.14 in |

## Where these numbers come from
- Trim, bleed, safe margin and zones: YLHQ check letter print template. Window clearance: USPS.

## Fonts
- Printed text: Arial, Bradley Hand ITC Std Bold, OLMhandwriting, Times New Roman, PremiumUltra family (PremiumUltra1–32; YLHQ handwriting-style set)

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Check Letter. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- letter, page 1: Delivery address – x 2.05–7.82 in, y 0.95–3.03 in
- letter, page 1: USPS barcode (IMb) – x 2.01–6.12 in, y 3.04–3.41 in
- letter, page 1: Return address – x 2.05–6.00 in, y 0.99–1.84 in
- envelope, page 1: Return address – x 0.40–3.48 in, y 0.39–0.97 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- letter, page 1: Envelope window – keep x 1.76–8.07 in, y 0.70–3.66 in clear on the letter (the address and barcode block plus 0.25 in)
- letter, page 1: Fold lines – keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds)
- letter, page 1: YLHQ production marks – x 2.07–3.19 in, y 2.85–3.06 in
- envelope, page 1: YLHQ production marks – x 0.40–2.65 in, y 0.97–1.14 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 11 in high (letter); window envelope 9.5 in wide x 4.125 in high
- Bleed: None. Export at exactly 8.5 x 11 in.
- Safe margin: 1 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Always mailed in a windowed envelope, folded in thirds: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in.
- Window: Always in a windowed envelope. The delivery address and barcode must show through the window. Keep the whole window area clear (zone plus 0.25 in) and keep the check itself outside it.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Hi {{FirstName}}," – "Dear {{LastName}} Family," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")?
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. Do you want the variable offer {{Offer}} on the check as the amount? Where on the page should the check sit (top, middle or bottom third, outside the window area)?
6. Show the written-out amount {{OfferInWords}} on the check?
7. Who should the check be made out to? Options: {{FirstName}} {{LastName}}, or your own wording.
8. Memo line: the property address {{PropertyAddress}}, or your own text?
9. Paper color: white or yellow (where the website offers it)? Do you want a photo or logo, and where?
Only use these placeholders, typed exactly: {{AgentName}}, {{FirstName}}, {{LastName}}, {{OfferInWords}}, {{Offer}}, {{PropertyAddress}}, {{AgentPhone}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Bradley Hand ITC Std Bold, OLMhandwriting, Times New Roman, PremiumUltra family (PremiumUltra1–32; YLHQ handwriting-style set). If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Tri-Fold Letter – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** Set by YLHQ at proof (no master template yet)
- **Bleed:** Extend backgrounds 0.16 in past the trim to be safe. YLHQ confirms at proof.
- **Safe margin:** 0.25 in
- **Cut and folds:** Folded in thirds: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in. Exact panels are set at proof.
- **Printed sides:** Set at proof

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | mailing panel | outside panel | USPS: left 0.5 in from the left edge; between 0.625 in and 2.75 in up from the bottom of the mailing panel |
| USPS barcode (IMb) | mailing panel | outside panel | USPS: lower-right clear zone, 4.75 in wide x 0.625 in tall, against the bottom-right corner |
| Return address | mailing panel | outside panel | USPS: upper-left corner of the mailing panel, 0.5 in from the left edge |
| Postage | mailing panel | outside panel | USPS: upper-right corner, at least 0.25 in from the top and right edges, plus 0.5 in clear to its left and below |
| Fold lines | letter | page 1 | keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds) |

## Where these numbers come from
- No YLHQ master exists for the tri-fold yet. Mailing-panel zones below are the USPS standard for letter-size mail; YLHQ confirms the final positions at proof. Bleed and safe margin are conservative choices.

## Fonts
- Printed text: YLHQ's standard fonts

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Tri-Fold Letter. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- mailing panel, outside panel: Delivery address – USPS: left 0.5 in from the left edge; between 0.625 in and 2.75 in up from the bottom of the mailing panel
- mailing panel, outside panel: USPS barcode (IMb) – USPS: lower-right clear zone, 4.75 in wide x 0.625 in tall, against the bottom-right corner
- mailing panel, outside panel: Return address – USPS: upper-left corner of the mailing panel, 0.5 in from the left edge
- mailing panel, outside panel: Postage – USPS: upper-right corner, at least 0.25 in from the top and right edges, plus 0.5 in clear to its left and below
- letter, page 1: Fold lines – keep text and faces 0.25 in clear of y 3.67 in and y 7.33 in (letter folded in thirds)

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): Set by YLHQ at proof (no master template yet)
- Bleed: Extend backgrounds 0.16 in past the trim to be safe. YLHQ confirms at proof.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Folded in thirds: keep text and faces 0.25 in clear of the folds at y 3.67 in and y 7.33 in. Exact panels are set at proof.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. What should your message say? Include your greeting, the property address, your phone number and any offer wording you want.
Only use these placeholders, typed exactly: none for this product – YLHQ adds the personal details at proof. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: YLHQ's standard fonts. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Pressure Sealed Letter, style A – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** 8.5 in wide x 11 in high
- **Bleed:** None. Export at exactly 8.5 x 11 in.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. The sheet is folded and pressure-sealed: no art or text across the fold or glue panels. Exact fold lines are set at proof.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | sheet | page 1 | x 1.61–4.30 in, y 9.80–10.52 in |
| USPS barcode (IMb) | sheet | page 2 | x 0.33–4.11 in, y 3.64–4.13 in |
| Return address | sheet | page 2 | x 3.05–7.90 in, y 6.68–7.30 in |
| Postage (indicia) | sheet | page 2 | x 0.78–1.58 in, y 6.57–7.08 in |
| Pressure-seal fold / glue panels | sheet | both pages | finishing team confirms exact position at proof |
| YLHQ production marks | sheet | page 1 | x 6.72–8.02 in, y 8.36–8.55 in |
| YLHQ production marks | sheet | page 2 | x 6.85–7.77 in, y 6.56–6.77 in |

## Where these numbers come from
- Trim, bleed and safe margin: YLHQ print template. Zones: YLHQ print template. Fold and glue panel positions are not fixed yet (finishing team confirms at proof).

## Fonts
- Printed text: Arial, Arial Black, Bookman Old Style, Calibri, Courier New, Myriad Pro, PremiumUltra16, PremiumUltra26, Times New Roman

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Pressure Sealed Letter, style A. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- sheet, page 1: Delivery address – x 1.61–4.30 in, y 9.80–10.52 in
- sheet, page 2: USPS barcode (IMb) – x 0.33–4.11 in, y 3.64–4.13 in
- sheet, page 2: Return address – x 3.05–7.90 in, y 6.68–7.30 in
- sheet, page 2: Postage (indicia) – x 0.78–1.58 in, y 6.57–7.08 in
- sheet, both pages: Pressure-seal fold / glue panels – finishing team confirms exact position at proof
- sheet, page 1: YLHQ production marks – x 6.72–8.02 in, y 8.36–8.55 in
- sheet, page 2: YLHQ production marks – x 6.85–7.77 in, y 6.56–6.77 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 11 in high
- Bleed: None. Export at exactly 8.5 x 11 in.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. The sheet is folded and pressure-sealed: no art or text across the fold or glue panels. Exact fold lines are set at proof.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Hi {{FirstName}}," – "Dear {{FullName}}," – "Dear {{LastName}} Family," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")? Optionally with {{PropertyCity}}.
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. Do you want a variable offer amount ({{Offer}})? If yes, where: in the headline – inside a message sentence – in a callout box. Also show it written out ({{OfferInWords}})?
6. Do you want the mailing date ({{MailingDate}}) printed on the piece? If yes, where?
7. What should the outside panel say, and what goes on the inside message panel?
Only use these placeholders, typed exactly: {{AgentName}}, {{AgentPhone}}, {{FullName}}, {{Offer}}, {{MailingDate}}, {{OfferInWords}}, {{FirstName}}, {{LastName}}, {{PropertyAddress}}, {{PropertyCity}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Arial Black, Bookman Old Style, Calibri, Courier New, Myriad Pro, PremiumUltra16, PremiumUltra26, Times New Roman. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Pressure Sealed Letter, style B – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** 8.5 in wide x 11 in high
- **Bleed:** None. Export at exactly 8.5 x 11 in.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. The sheet is folded and pressure-sealed: no art or text across the fold or glue panels. Exact fold lines are set at proof.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | sheet | page 1 | x 2.73–5.66 in, y 9.52–10.39 in |
| USPS barcode (IMb) | sheet | page 1 | x 2.73–5.95 in, y 9.27–9.52 in |
| Return address | sheet | page 1 | x 4.84–8.25 in, y 8.97–9.27 in |
| Return address | sheet | page 2 | x 4.11–7.96 in, y 6.36–7.10 in |
| Postage (indicia) | sheet | page 2 | x 0.77–1.57 in, y 6.50–7.00 in |
| Pressure-seal fold / glue panels | sheet | both pages | finishing team confirms exact position at proof |
| YLHQ production marks | sheet | page 1 | x 6.56–7.26 in, y 9.80–9.97 in |
| YLHQ production marks | sheet | page 2 | x 6.79–7.96 in, y 6.15–6.35 in |

## Where these numbers come from
- Trim, bleed and safe margin: YLHQ print template. Zones: YLHQ print template. Fold and glue panel positions are not fixed yet (finishing team confirms at proof).

## Fonts
- Printed text: Arial, Arial Black, Courier New, Impact, Myriad Pro, OldEnglishFive, PremiumUltra16, SignaturexDemoRegular, Times New Roman

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Pressure Sealed Letter, style B. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- sheet, page 1: Delivery address – x 2.73–5.66 in, y 9.52–10.39 in
- sheet, page 1: USPS barcode (IMb) – x 2.73–5.95 in, y 9.27–9.52 in
- sheet, page 1: Return address – x 4.84–8.25 in, y 8.97–9.27 in
- sheet, page 2: Return address – x 4.11–7.96 in, y 6.36–7.10 in
- sheet, page 2: Postage (indicia) – x 0.77–1.57 in, y 6.50–7.00 in
- sheet, both pages: Pressure-seal fold / glue panels – finishing team confirms exact position at proof
- sheet, page 1: YLHQ production marks – x 6.56–7.26 in, y 9.80–9.97 in
- sheet, page 2: YLHQ production marks – x 6.79–7.96 in, y 6.15–6.35 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 11 in high
- Bleed: None. Export at exactly 8.5 x 11 in.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. The sheet is folded and pressure-sealed: no art or text across the fold or glue panels. Exact fold lines are set at proof.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Dear {{FullName}}," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")? Optionally with {{PropertyCity}}.
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. Do you want a variable offer amount ({{Offer}})? If yes, where: in the headline – inside a message sentence – in a callout box. Also show it written out ({{OfferInWords}})?
6. What should the outside panel say, and what goes on the inside message panel?
Only use these placeholders, typed exactly: {{FullName}}, {{AgentPhone}}, {{AgentName}}, {{OfferInWords}}, {{PropertyCity}}, {{PropertyAddress}}, {{Offer}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Arial Black, Courier New, Impact, Myriad Pro, OldEnglishFive, PremiumUltra16, SignaturexDemoRegular, Times New Roman. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Printed Greeting Cards & Folded Notes – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** 11 in wide x 8.5 in high flat (two 5.5 x 8.5 in panels); envelope as in the zones
- **Bleed:** None. Export at exactly 11 x 8.5 in.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. One fold down the middle at x 5.5 in: keep text and faces 0.25 in clear of the fold (x 5.25–5.75 in).
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | envelope | page 1 | x 3.31–8.75 in, y 2.99–4.77 in |
| USPS barcode (IMb) | envelope | page 1 | x 3.44–8.27 in, y 4.78–5.14 in |
| Return address | envelope | page 1 | x 0.25–3.87 in, y 0.39–1.56 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| Fold line | card | both pages | vertical fold at x 5.5 in; keep x 5.25–5.75 in clear of text and faces |
| YLHQ production marks | card | page 1 | x 0.25–2.15 in, y 7.82–8.50 in |
| YLHQ production marks | card | page 2 | x 10.43–10.75 in, y 8.05–8.50 in |
| YLHQ production marks | envelope | page 1 | x 1.69–3.17 in, y 4.66–5.00 in |

## Where these numbers come from
- Trim, bleed and safe margin: YLHQ print template. Fold at the middle of the 11 in sheet (two 5.5 in panels). Envelope zones: YLHQ print template. Postage keep-clear: conservative, upper right per USPS.

## Fonts
- Printed text: Arial, astDunn, astPea, Montserrat-Regular, PremiumUltra16
- Handwriting styles: Cursive or Print

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Printed Greeting Cards & Folded Notes. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- envelope, page 1: Delivery address – x 3.31–8.75 in, y 2.99–4.77 in
- envelope, page 1: USPS barcode (IMb) – x 3.44–8.27 in, y 4.78–5.14 in
- envelope, page 1: Return address – x 0.25–3.87 in, y 0.39–1.56 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- card, both pages: Fold line – vertical fold at x 5.5 in; keep x 5.25–5.75 in clear of text and faces
- card, page 1: YLHQ production marks – x 0.25–2.15 in, y 7.82–8.50 in
- card, page 2: YLHQ production marks – x 10.43–10.75 in, y 8.05–8.50 in
- envelope, page 1: YLHQ production marks – x 1.69–3.17 in, y 4.66–5.00 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 11 in wide x 8.5 in high flat (two 5.5 x 8.5 in panels); envelope as in the zones
- Bleed: None. Export at exactly 11 x 8.5 in.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. One fold down the middle at x 5.5 in: keep text and faces 0.25 in clear of the fold (x 5.25–5.75 in).
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. Which YLHQ handwriting style do you want for the handwritten text? Choose from: Cursive or Print. (the two handwriting styles YLHQ offers) Ink color: Blue, Black or Red where the website offers it.
2. What should the handwritten message say? Keep it short and do not use hyphens (-). Which of these go in it: {{FirstName}}, {{PropertyAddress}}, {{AgentName}}, {{AgentPhone}}?
3. What should the front of the card show?
4. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
5. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
Only use these placeholders, typed exactly: {{FirstName}}, {{PropertyAddress}}, {{AgentPhone}}, {{AgentName}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, astDunn, astPea, Montserrat-Regular, PremiumUltra16. If the customer asks for another font, offer the closest one from this list.
HANDWRITTEN TEXT: use the YLHQ handwriting style the customer picks: Cursive or Print.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# 4.25 x 5.5 Postcard – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage
- **Trim:** 5.5 in wide x 4.25 in high (landscape, as read)
- **Bleed:** 0.16 in on every side when art touches an edge (final page 5.82 x 4.57 in). If nothing touches an edge, export at exactly 5.5 x 4.25 in.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. Backgrounds run to the bleed edge; text and faces stay 0.25 in inside the trim.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | card | page 1 | x 1.39–5.25 in, y 2.12–4.00 in |
| Delivery address and USPS barcode (IMb) block (alternate layout, keep clear too) | card | page 1 | x 1.32–5.04 in, y 1.96–3.80 in |
| USPS barcode (IMb) | card | page 1 | x 1.32–5.25 in, y 1.79–4.11 in |
| Return address | card | page 1 | x 0.21–4.47 in, y 0.18–1.23 in |
| Return address (alternate layout, keep clear too) | card | page 1 | x 0.25–3.91 in, y 0.25–0.89 in |
| Postage (indicia) | card | page 1 | x 4.34–5.25 in, y 0.24–1.36 in |
| Postage (alternate layout, keep clear too) | card | page 1 | x 4.42–5.25 in, y 0.24–0.78 in |
| YLHQ production marks | card | page 1 | x 0.25–3.33 in, y 0.59–1.42 in |
| YLHQ production marks (alternate layout, keep clear too) | card | page 1 | starts at x 0.25 in, y 0.90 in (top-left corner) |

## Where these numbers come from
- Trim, bleed and safe margin: YLHQ print templates (most 4.25 x 5.5 designs use 0.16 in bleed, some none; prepress confirms per design). Zones: YLHQ print template.

## Fonts
- Printed text: Arial, Arial Black, Calibri, Century Gothic, COOPBL, Courier New, ctorres, Givens, Levy, Lindy Med Blur, Myriad Pro, Poppins-Black, Poppins-Bold, Poppins-Regular, PremiumUltra16, PremiumUltra21, PremiumUltra26, Segoe UI

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the 4.25 x 5.5 Postcard. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- card, page 1: Delivery address – x 1.39–5.25 in, y 2.12–4.00 in
- card, page 1: Delivery address and USPS barcode (IMb) block (alternate layout, keep clear too) – x 1.32–5.04 in, y 1.96–3.80 in
- card, page 1: USPS barcode (IMb) – x 1.32–5.25 in, y 1.79–4.11 in
- card, page 1: Return address – x 0.21–4.47 in, y 0.18–1.23 in
- card, page 1: Return address (alternate layout, keep clear too) – x 0.25–3.91 in, y 0.25–0.89 in
- card, page 1: Postage (indicia) – x 4.34–5.25 in, y 0.24–1.36 in
- card, page 1: Postage (alternate layout, keep clear too) – x 4.42–5.25 in, y 0.24–0.78 in
- card, page 1: YLHQ production marks – x 0.25–3.33 in, y 0.59–1.42 in
- card, page 1: YLHQ production marks (alternate layout, keep clear too) – starts at x 0.25 in, y 0.90 in (top-left corner)

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 5.5 in wide x 4.25 in high (landscape, as read)
- Bleed: 0.16 in on every side when art touches an edge (final page 5.82 x 4.57 in). If nothing touches an edge, export at exactly 5.5 x 4.25 in.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Backgrounds run to the bleed edge; text and faces stay 0.25 in inside the trim.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Hi {{FirstName}}," – "Dear {{FullName}}," – "Dear {{LastName}} Family," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")? Optionally with {{PropertyCity}}, {{PropertyState}}, {{PropertyZip}}.
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. Do you want a variable offer amount ({{Offer}})? If yes, where: in the headline – inside a message sentence – in a callout box.
6. What goes on the design side (photo, headline, offer)? On the address side your message can go only in the open area outside the locked zones.
7. Does your design run color or photos to the edge? (The AI extends backgrounds past the trim to be safe.)
Only use these placeholders, typed exactly: {{FullName}}, {{FirstName}}, {{PropertyAddress}}, {{AgentName}}, {{AgentPhone}}, {{LastName}}, {{PropertyCity}}, {{PropertyState}}, {{PropertyZip}}, {{Offer}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Arial Black, Calibri, Century Gothic, COOPBL, Courier New, ctorres, Givens, Levy, Lindy Med Blur, Myriad Pro, Poppins-Black, Poppins-Bold, Poppins-Regular, PremiumUltra16, PremiumUltra21, PremiumUltra26, Segoe UI. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Half Page Postcard (8.5 x 5.5) – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage
- **Trim:** 8.5 in wide x 5.5 in high (landscape, as read)
- **Bleed:** None. Export at exactly 8.5 x 5.5 in. If your art touches an edge, run it to the edge and YLHQ extends it into the bleed when it checks the file.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. Keep text and faces 0.25 in inside the trim.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | card | page 1 | x 3.01–8.25 in, y 2.99–5.25 in |
| USPS barcode (IMb) | card | page 1 | x 2.94–8.04 in, y 2.40–2.81 in |
| Return address | card | page 1 | x 0.21–5.56 in, y 0.21–1.08 in |
| Postage (indicia) | card | page 1 | x 7.40–8.24 in, y 0.24–0.78 in |
| YLHQ production marks | card | page 1 | x 0.25–1.67 in, y 1.04–1.26 in |

## Where these numbers come from
- Trim, bleed (none) and safe margin: YLHQ print template (some older half page orders used 0.16 in; prepress confirms). Zones: YLHQ print template.

## Fonts
- Printed text: Arial, astPea, ctorres, Lindy Med Blur, Myriad Pro, PremiumUltra15

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Half Page Postcard (8.5 x 5.5). Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- card, page 1: Delivery address – x 3.01–8.25 in, y 2.99–5.25 in
- card, page 1: USPS barcode (IMb) – x 2.94–8.04 in, y 2.40–2.81 in
- card, page 1: Return address – x 0.21–5.56 in, y 0.21–1.08 in
- card, page 1: Postage (indicia) – x 7.40–8.24 in, y 0.24–0.78 in
- card, page 1: YLHQ production marks – x 0.25–1.67 in, y 1.04–1.26 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 8.5 in wide x 5.5 in high (landscape, as read)
- Bleed: None. Export at exactly 8.5 x 5.5 in. If your art touches an edge, run it to the edge and YLHQ extends it into the bleed when it checks the file.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Keep text and faces 0.25 in inside the trim.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Hi {{FirstName}}," – "Dear {{FullName}}," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")?
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. What goes on the design side (photo, headline, offer)? On the address side your message can go only in the open area outside the locked zones.
Only use these placeholders, typed exactly: {{FirstName}}, {{PropertyAddress}}, {{AgentPhone}}, {{AgentName}}, {{FullName}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, astPea, ctorres, Lindy Med Blur, Myriad Pro, PremiumUltra15. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Jumbo Postcard (5.5 x 11) – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage
- **Trim:** 11 in wide x 5.5 in high (landscape, as read)
- **Bleed:** 0.16 in on every side (final page 11.32 x 5.82 in).
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. Backgrounds run to the bleed edge; text and faces stay 0.25 in inside the trim.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | card | page 1 | x 6.77–10.74 in, y 3.23–5.25 in |
| USPS barcode (IMb) | card | page 1 | x 6.77–10.74 in, y 2.98–3.43 in |
| Return address | card | page 1 | x 0.25–4.50 in, y 0.25–1.19 in (upper left; same as the flower style jumbo) |
| Postage (indicia) | card | page 1 | x 10.03–10.76 in, y 0.25–0.79 in |
| YLHQ production marks | card | page 1 | x 6.75–8.28 in, y 1.39–1.60 in |

## Where these numbers come from
- Trim, bleed and safe margin: YLHQ print template. Return address zone: same upper-left area as the flower style jumbo (YLHQ print template); the jumbo master lists no return address.

## Fonts
- Printed text: Arial, Myriad Pro

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Jumbo Postcard (5.5 x 11). Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- card, page 1: Delivery address – x 6.77–10.74 in, y 3.23–5.25 in
- card, page 1: USPS barcode (IMb) – x 6.77–10.74 in, y 2.98–3.43 in
- card, page 1: Return address – x 0.25–4.50 in, y 0.25–1.19 in (upper left; same as the flower style jumbo)
- card, page 1: Postage (indicia) – x 10.03–10.76 in, y 0.25–0.79 in
- card, page 1: YLHQ production marks – x 6.75–8.28 in, y 1.39–1.60 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 11 in wide x 5.5 in high (landscape, as read)
- Bleed: 0.16 in on every side (final page 11.32 x 5.82 in).
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Backgrounds run to the bleed edge; text and faces stay 0.25 in inside the trim.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Dear {{FullName}}," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")? Optionally with {{PropertyCity}}, {{PropertyState}}, {{PropertyZip}}.
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. What goes on the design side (photo, headline, offer)? On the address side your message can go only in the open area outside the locked zones.
Only use these placeholders, typed exactly: {{FullName}}, {{PropertyAddress}}, {{PropertyCity}}, {{PropertyState}}, {{PropertyZip}}, {{AgentName}}, {{AgentPhone}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, Myriad Pro. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Jumbo Postcard, flower style – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage
- **Trim:** 11 in wide x 5.5 in high (landscape, as read)
- **Bleed:** None. Export at exactly 11 x 5.5 in.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. Keep text and faces 0.25 in inside the trim.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address and USPS barcode (IMb) block | card | page 1 | x 4.50–10.54 in, y 2.40–5.04 in |
| Return address | card | page 1 | x 0.25–4.50 in, y 0.25–1.19 in |
| Postage (indicia) | card | page 1 | x 9.91–10.75 in, y 0.25–0.79 in |
| YLHQ production marks | card | page 1 | x 0.25–1.53 in, y 1.19–1.41 in |

## Where these numbers come from
- Trim, bleed (none) and safe margin: YLHQ print template (the regular jumbo uses 0.16 in; prepress confirms). Zones: YLHQ print template. The delivery address and barcode share the one block.

## Fonts
- Printed text: Arial, astPea, Lindy Med Blur, Myriad Pro, PremiumUltra15

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Jumbo Postcard, flower style. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- card, page 1: Delivery address and USPS barcode (IMb) block – x 4.50–10.54 in, y 2.40–5.04 in
- card, page 1: Return address – x 0.25–4.50 in, y 0.25–1.19 in
- card, page 1: Postage (indicia) – x 9.91–10.75 in, y 0.25–0.79 in
- card, page 1: YLHQ production marks – x 0.25–1.53 in, y 1.19–1.41 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 11 in wide x 5.5 in high (landscape, as read)
- Bleed: None. Export at exactly 11 x 5.5 in.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Keep text and faces 0.25 in inside the trim.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. How should we greet the recipient? Options: "Dear {{FullName}}," – or no name.
2. Do you want the property address in the copy (e.g. "I'd like to make an offer on {{PropertyAddress}}")?
3. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
4. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
5. What goes on the design side (photo, headline, offer)? On the address side your message can go only in the open area outside the locked zones.
Only use these placeholders, typed exactly: {{FullName}}, {{PropertyAddress}}, {{AgentPhone}}, {{AgentName}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, astPea, Lindy Med Blur, Myriad Pro, PremiumUltra15. If the customer asks for another font, offer the closest one from this list.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Actual Handwritten Greeting Cards & Folded Notes – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage · Folds
- **Trim:** 5.5 in wide x 8.5 in high flat; folded to 5.5 x 4.25 in; envelope as in the zones
- **Bleed:** None. Export at exactly 5.5 x 8.5 in.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. One horizontal fold at y 4.25 in: keep y 4.00–4.50 in clear of text and faces. The handwriting machine writes inside; leave the message area blank.
- **Printed sides:** 2 (front and back)

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | envelope | page 1 | x 1.74–6.25 in, y 2.12–3.35 in |
| USPS barcode (IMb) | envelope | page 1 | x 1.74–6.04 in, y 3.12–3.76 in |
| Return address | envelope | page 1 | x 0.25–3.77 in, y 0.25–1.22 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| Fold line | note | both pages | horizontal fold at y 4.25 in (template guide 4.2471 in) – keep 0.25 in clear each side (y 4.00–4.50 in) |
| YLHQ production marks | note | page 1 | x 0.25–2.00 in, y 7.78–8.50 in |
| YLHQ production marks | note | page 2 | x 4.90–5.24 in, y 8.03–8.49 in |
| YLHQ production marks | envelope | page 1 | x 0.71–1.79 in, y 3.19–3.72 in |
| Handwritten message area | note | page 2 (inside) | x 0.25–5.25 in, y 4.50–8.25 in – the handwriting machine writes the message here; keep it blank in the artwork |

## Where these numbers come from
- Trim, bleed, safe margin, fold and zones: YLHQ print template. Postage keep-clear: conservative, upper right per USPS.

## Fonts
- Printed text: Arial, astDunn, astPea, astQEiAuto, ctorres, Lindy, Montserrat-Regular, OLMhandwriting, PremiumUltra16, PremiumUltra21, PremiumUltra26
- Handwriting styles: Cursive or Print

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Actual Handwritten Greeting Cards & Folded Notes. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- envelope, page 1: Delivery address – x 1.74–6.25 in, y 2.12–3.35 in
- envelope, page 1: USPS barcode (IMb) – x 1.74–6.04 in, y 3.12–3.76 in
- envelope, page 1: Return address – x 0.25–3.77 in, y 0.25–1.22 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- note, both pages: Fold line – horizontal fold at y 4.25 in (template guide 4.2471 in) – keep 0.25 in clear each side (y 4.00–4.50 in)
- note, page 1: YLHQ production marks – x 0.25–2.00 in, y 7.78–8.50 in
- note, page 2: YLHQ production marks – x 4.90–5.24 in, y 8.03–8.49 in
- envelope, page 1: YLHQ production marks – x 0.71–1.79 in, y 3.19–3.72 in
- note, page 2 (inside): Handwritten message area – x 0.25–5.25 in, y 4.50–8.25 in – the handwriting machine writes the message here; keep it blank in the artwork

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 5.5 in wide x 8.5 in high flat; folded to 5.5 x 4.25 in; envelope as in the zones
- Bleed: None. Export at exactly 5.5 x 8.5 in.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. One horizontal fold at y 4.25 in: keep y 4.00–4.50 in clear of text and faces. The handwriting machine writes inside; leave the message area blank.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. Which YLHQ handwriting style do you want for the handwritten text? Choose from: Cursive or Print. (the two handwriting styles YLHQ offers) Ink color: Blue, Black or Red where the website offers it.
2. What should the handwritten message say? Keep it short and do not use hyphens (-). Which of these go in it: {{FullName}}, {{PropertyAddress}}, {{AgentName}}, {{AgentPhone}}?
3. What should the front cover show (photo, illustration, "Thank you", your logo)? The cover is printed upside-down on the flat sheet so it reads correctly once folded – the AI lays it out that way.
4. Where should your phone number ({{AgentPhone}}) go? Options: a large call-to-action line under the message – in your signature block – a banner across the top – a P.S. line.
5. Where should your name ({{AgentName}}) go? Options: signature under the message – header at the top – next to your photo or logo.
Only use these placeholders, typed exactly: {{AgentName}}, {{FullName}}, {{PropertyAddress}}, {{AgentPhone}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, astDunn, astPea, astQEiAuto, ctorres, Lindy, Montserrat-Regular, OLMhandwriting, PremiumUltra16, PremiumUltra21, PremiumUltra26. If the customer asks for another font, offer the closest one from this list.
HANDWRITTEN TEXT: use the YLHQ handwriting style the customer picks: Cursive or Print.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# #10 Envelope designs – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage
- **Trim:** 9.5 in wide x 4.125 in high
- **Bleed:** 0.125 in for most designs; 0.5 in only for full-coverage designs; none if art stays inside the trim.
- **Safe margin:** Left 0.25 in, top 0.25 in, right 0.5 in, bottom 0.25 in
- **Cut and folds:** Cut line is the trim size. Backgrounds run to the bleed edge; text and logos stay inside the safe margin.
- **Printed sides:** 1

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | envelope | page 1 | x 3.03–9.00 in, y 1.66–3.25 in |
| USPS barcode (IMb) | envelope | page 1 | x 3.11–9.00 in, y 2.65–3.64 in |
| Return address | envelope | page 1 | x 0.25–7.73 in, y 0.21–1.26 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| YLHQ production marks | envelope | page 1 | x 1.02–6.05 in, y 0.87–3.55 in |

## Where these numbers come from
- Trim, bleed and safe margins: YLHQ #10 envelope print template. Postage keep-clear: conservative, upper right per USPS.

## Fonts
- Printed text: Arial, PremiumUltra26
- Handwriting styles: Cursive or Print

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the #10 Envelope designs. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- envelope, page 1: Delivery address – x 3.03–9.00 in, y 1.66–3.25 in
- envelope, page 1: USPS barcode (IMb) – x 3.11–9.00 in, y 2.65–3.64 in
- envelope, page 1: Return address – x 0.25–7.73 in, y 0.21–1.26 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- envelope, page 1: YLHQ production marks – x 1.02–6.05 in, y 0.87–3.55 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 9.5 in wide x 4.125 in high
- Bleed: 0.125 in for most designs; 0.5 in only for full-coverage designs; none if art stays inside the trim.
- Safe margin: Left 0.25 in, top 0.25 in, right 0.5 in, bottom 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Backgrounds run to the bleed edge; text and logos stay inside the safe margin.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. Which YLHQ handwriting style do you want for the handwritten text? Choose from: Cursive or Print. (the two handwriting styles YLHQ offers) Ink color: Blue, Black or Red where the website offers it.
2. Should your name ({{AgentName}}) print above the return address?
3. Do you want a teaser line, artwork or a color background on the front? Where: left of the address block, along the bottom-left, or across the top – outside the locked zones.
Only use these placeholders, typed exactly: {{FullName}}, {{AgentName}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, PremiumUltra26. If the customer asks for another font, offer the closest one from this list.
HANDWRITTEN TEXT: use the YLHQ handwriting style the customer picks: Cursive or Print.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.


---

# Invitation (A6) Envelope designs – Design it with AI

## Guardrails at a glance
- **Locked (YLHQ prints these, keep them empty):** Delivery address · USPS barcode (IMb) · Return address · Postage
- **Trim:** 6.5 in wide x 4.75 in high
- **Bleed:** None, or 0.5 in for full-coverage designs.
- **Safe margin:** 0.25 in
- **Cut and folds:** Cut line is the trim size. Backgrounds run to the bleed edge; text and logos stay inside the safe margin.
- **Printed sides:** 1

## Locked zones – keep them empty

Positions are in inches from the top-left corner of the trimmed page (add the bleed if your page includes it).

| What | Piece | Page | Position |
|---|---|---|---|
| Delivery address | envelope | page 1 | x 1.74–6.25 in, y 2.12–3.35 in |
| USPS barcode (IMb) | envelope | page 1 | x 1.74–6.04 in, y 3.12–3.76 in |
| Return address | envelope | page 1 | x 0.25–3.77 in, y 0.25–1.22 in |
| Postage (stamp/meter) | envelope | front | keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges) |
| YLHQ production marks | envelope | page 1 | x 0.71–1.79 in, y 3.19–3.72 in |

## Where these numbers come from
- Trim, bleed and safe margin: YLHQ A6 envelope print template. Postage keep-clear: conservative, upper right per USPS.

## Fonts
- Printed text: Arial, astQEiAuto, ctorres, Lindy, OLMhandwriting, PremiumUltra21, PremiumUltra26
- Handwriting styles: Cursive or Print

## Customer prompt (copy everything in the box)

```text
(Paste this into Grok, ChatGPT, Claude, or any AI design tool.)
You are helping a Yellow Letter HQ customer design the Invitation (A6) Envelope designs. Follow these steps in order. The locked areas and page rules in STEP 1 are fixed by the post office and our presses.

STEP 1 – LOCKED AREAS AND PAGE RULES (do not change these)
YLHQ prints the delivery address, USPS barcode, return address and postage itself. Leave those areas completely EMPTY: no text, logo, photo, color, shading, line or pattern inside them, and never draw an address, barcode, stamp or postage. Keep 0.125 in of extra clear space around each one.
Positions are in inches from the top-left corner of the trimmed page: x is left to right, y is top to bottom. If your page includes bleed, add the bleed to every x and y.

LOCKED ZONES
- envelope, page 1: Delivery address – x 1.74–6.25 in, y 2.12–3.35 in
- envelope, page 1: USPS barcode (IMb) – x 1.74–6.04 in, y 3.12–3.76 in
- envelope, page 1: Return address – x 0.25–3.77 in, y 0.25–1.22 in
- envelope, front: Postage (stamp/meter) – keep the top-right 2.00 x 1.25 in of the envelope clear (conservative; USPS puts postage in the upper right, 0.25 in from the edges)
- envelope, page 1: YLHQ production marks – x 0.71–1.79 in, y 3.19–3.72 in

PAGE SIZE, BLEED AND CUT
- Trim (final cut size): 6.5 in wide x 4.75 in high
- Bleed: None, or 0.5 in for full-coverage designs.
- Safe margin: 0.25 in inside the trim. Keep text, logos and faces inside it.
- Cut and folds: Cut line is the trim size. Backgrounds run to the bleed edge; text and logos stay inside the safe margin.
- Backgrounds and photos that touch an edge must run all the way to the bleed edge. If the product has no bleed, export at exactly the trim size.
- YLHQ locks ONLY the USPS and print requirements above. Everything else is the customer's choice – layout, colors, images, copy and where each personal detail goes. Do not add design rules of your own.

STEP 2 – INTERVIEW THE CUSTOMER BEFORE DESIGNING
Ask these questions ONE AT A TIME and wait for each answer. For each placement question, offer 2–3 spots inside the safe area and outside the locked zones:
1. Which YLHQ handwriting style do you want for the handwritten text? Choose from: Cursive or Print. (the two handwriting styles YLHQ offers) Ink color: Blue, Black or Red where the website offers it.
2. Should your name ({{AgentName}}) print above the return address?
3. Do you want a teaser line, artwork or a color background on the front? Where: left of the address block, along the bottom-left, or across the top – outside the locked zones.
Only use these placeholders, typed exactly: {{FullName}}, {{AgentName}}. Never invent placeholders, and never draw addresses, barcodes, stamps or postage.

STEP 3 – FONTS
Printed text uses ONLY these YLHQ fonts: Arial, astQEiAuto, ctorres, Lindy, OLMhandwriting, PremiumUltra21, PremiumUltra26. If the customer asks for another font, offer the closest one from this list.
HANDWRITTEN TEXT: use the YLHQ handwriting style the customer picks: Cursive or Print.

STEP 4 – GENERATE THE DESIGN
- Build the design inside the safe margin and outside every locked zone, putting each placeholder exactly where the customer chose.
- Images: 300 ppi or more at final size (lower prints only if the customer accepts it at upload; under 150 ppi will not print). Use only images and logos the customer owns or has rights to.
- Output, pick one:
  1. PDF (preferred): print-ready at trim + bleed, one page per side in order (front, back), fonts embedded, placeholders left as live text.
  2. HTML: one self-contained .html file. One <section class="ylhq-page"> per printed side, in order, sized in inches at trim + bleed (for example style="width:5.82in;height:4.57in;position:relative"). Draw every locked zone as an EMPTY box so our designer can see it: <div class="ylhq-locked" data-zone="barcode" style="position:absolute;left:Xin;top:Yin;width:Win;height:Hin"></div> (data-zone is address, barcode, return, postage, marks, fold or window; left and top are x and y plus the bleed). Embed the fonts and images, or link files we can download. Keep placeholders as typed text.
  3. Only if neither is possible: one PNG or JPG per side at that size, at least 300 ppi.
- Before you finish, check that nothing sits inside a locked zone, nothing crosses a fold, and all text is inside the safe margin.
- Finish with a short list of where each placeholder was placed.
```

## Upload
- Send a print-ready PDF, or an HTML file built as the prompt describes. A PNG or JPG at 300 ppi or more is accepted as a last resort.
- Tick the box confirming you own or have rights to every image and logo.
- A YLHQ designer downloads your file, checks it against the locked zones, bleed and cut rules, and builds the usable template in your account. You then get a proof to approve before anything prints.
