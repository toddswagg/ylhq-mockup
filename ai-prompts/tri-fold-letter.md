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
