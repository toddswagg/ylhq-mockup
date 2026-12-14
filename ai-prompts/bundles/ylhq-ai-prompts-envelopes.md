# Yellow Letter HQ – Design it with AI – All Envelopes

Each section below is one prompt. Copy one section into Grok, ChatGPT, Claude or any AI design tool.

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
