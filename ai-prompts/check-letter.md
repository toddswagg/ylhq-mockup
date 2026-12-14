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
