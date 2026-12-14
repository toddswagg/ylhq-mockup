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
