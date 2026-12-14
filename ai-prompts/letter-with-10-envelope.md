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
