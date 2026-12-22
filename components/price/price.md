---
id: price
category: Content display
family: None
---

# Price

A price is a UI element that displays monetary information, helping users understand the cost of a product, service, or offer.

# Guideline

<img src="images/hero_image_price.png" alt="hero_image_price" width="864">

## Anatomy

<img src="images/price@anatomy_img.png" alt="price@anatomy_img" width="864">

| # | Element | Purpose | Optional |
|---|---------|---------|----------|
| 1 | Price prefix | Indicates that the amount is a starting or maximum price, for example “From” | Yes |
| 2 | Original price | The struck-through price before the discount, shown for comparison | Yes |
| 3 | Price | The amount to pay | No |
| 4 | Currency | The currency of the amount, placed before or after it | Yes |
| 5 | Tax information | The tax treatment of the amount, for example excluding or including tax | Yes |
| 6 | Installment count | The number of payments, when Recurring = False | Yes |
| 7 | Payment alternative | Links the installment terms to the upfront price, for example “or XX €” | Yes |
| 8 | Legal notice | The payment conditions of the product or service | Yes |
| 9 | Link | A helper link to more information about the product, service or payment conditions | Yes |

## Definition

A price is a UI element that displays monetary information, helping users understand the cost of a product, service, or offer.

Price supports one-time and recurring payments, displaying additional details like original price, minimum price, or installment options. It includes currency, billing period, tax info, and contextual labels to clarify pricing conditions. The layout adapts to different contexts and local currency conventions.

## Size

<!-- zh-row -->

**`Xlarge`** Best used when price is a key piece of information—for example, when presenting an offer or a product on a landing page or a banner.

**`Large`** Preferred when the price is a key piece of information: an offer presentation, a product page or a commercial highlight.

**`Medium`** Best used when the price is a key piece of information: for presenting an offer, on a product page, or within a card.

**`Small`** Use in denser interfaces or summaries. The information needed to understand the price must remain readable.

These uses are recommendations, to be adapted to the context of the page.

<img src="images/price@size_img.png" alt="price@size_img" width="433">

## Original price

<!-- zh-row -->

**`False`** When the original price is false, the price is displayed without a discount

**`True`** Allows the current price to be compared with a reference price. Its position can be set to Above or Below.

<img src="images/price@original_price_img.png" alt="price@original_price_img" width="433">

## Original price position

<!-- zh-row -->

Allows the current price to be compared with a reference price.

**`Top`** The original price is located on top of the discounted price.

**`Bottom`** The original price is located below the discount price.

**`Trailing`** The original price is positioned to the right of the discounted price. However, in a responsive layout, the original price may automatically shift below it.

<img src="images/price@original_price_position_img.png" alt="price@original_price_position_img" width="433">

## Alignment

<!-- zh-row -->

**`Start`** Recommended for integrating the price into start-aligned content, particularly near a title or description.

**`Center`** Suited to centred compositions, such as some subscription cards.

**`End`** Aligns the price to the end of a block, particularly in a summary or a list of offers.

<img src="images/price@alignment_img.png" alt="price@alignment_img" width="433">

## Currency position

<!-- zh-row -->

The currency may be placed before (Leading) or after (Trailing) the amount. The associated spacing is also configurable.

Adapt the currency, its position, separators and spacing to the conventions of the target language and market. Keep formatting consistent within the same view.

<img src="images/price@currency_position_img.png" alt="price@currency_position_img" width="433">

## Recurring

⚠️ **Warning**  
This component includes frames labeled "Space" that contain a narrow non-breaking space (Unicode character U+202F). It is imperative to keep this character as is to ensure proper typographic rendering and to prevent unwanted line breaks.

<!-- zh-row -->

**`False`** Presents the price of a non-recurring purchase. It may be accompanied by instalment payment terms and an alternative upfront price.  
When several payment options are displayed, clarify how they relate: the amount of each instalment, the number of instalments and the alternative upfront payment. Do not allow the amount of an instalment to be confused with the total cost.

**`True`** Presents an amount associated with a billing period, for example a monthly price.  
The billing period must remain clearly associated with the amount. If the offer includes a temporary promotional rate, specify its duration and the rate that applies afterwards in the associated information.

<img src="images/price@recurring_img.png" alt="price@recurring_img" width="433">

## ⚠️ Currency

⚠️ **Warning**  
This component includes frames labeled "Space" that contain a narrow non-breaking space (Unicode character U+202F). It is imperative to keep this character as is to ensure proper typographic rendering and to prevent unwanted line breaks.

<!-- zh-row -->

**The currency is required to display a price.**  
**A price should never be displayed without a currency.**

**`True`** The currency follows or precedes the price.

**`False`** The currency can be False if the price is replaced by text information, for example, "included" or "Already owned".

<img src="images/price@currency_img.png" alt="price@currency_img" width="433">

## Currency spacing

<!-- zh-row -->

**Depending on the country display, a space may precede or follow the price. The space option is only available if the currency is displayed (True).**

**if the currency is displayed (True):**

**`True`** A space is added between the currency and the price.

**`False`** There is not space between the price and the currency.

<img src="images/price@currency_img2.png" alt="price@currency_img2" width="433">

## Additional information

⚠️ **Warning**  
This component includes frames labeled "Space" that contain a narrow non-breaking space (Unicode character U+202F). It is imperative to keep this character as is to ensure proper typographic rendering and to prevent unwanted line breaks.

<!-- zh-row -->

**`Price prefix`** Display when the amount is the minimum or maximum price of a variable offer, rather than a guaranteed price for every configuration.

**`Tax information`** Clarifies the tax treatment of the displayed amount, for example excluding tax or including tax.

**`Recurrence`** Display the service frequency.

**`Original price`** Display the price of the product or service before the discount.

**`Installment count`** **This property is only available if Recurring is false.**  
Installment count  
Display the number of payments to be made.  
Payment alternative  
Show choice  
Upfront price  
Show price for a one-time payment.

**`Tag`** **This property is only available if Original price is true and Recurring is true.**  
Highlights additional commercial information without replacing the detailed conditions.

**`Legal notice`** Display the legal information allowing the user to know the payment conditions of the product or service.

**`Helper link`** Display the action of the link that provides more information about the product, service, or payment conditions.

<img src="images/price@additional_information_img.png" alt="price@additional_information_img" width="433">

## Multiline and responsiveness

<!-- zh-row -->

### Multiline
This component allows multi-line text editing. The number of lines is not limited.  
**Important**:  
  • Price, currency, and tax information are inextricably linked.  
  • When Recurring is false and installment count is true, then Payment alternative and Upfront price container are inextricably linked.  
  • When Recurring is true and Original price is true, then Original price is inextricably linked.

&nbsp;

### Max-width
The `max-width` property should be applied to the container, not to individual elements. This ensures consistent alignment, readable lines, and a harmonious vertical structure. Since this component is self-contained, it is up to the designer to manually add a `max-width` property.

&nbsp;

### User zoom in/out
The behavior of the text during user zoom in/out must follow a fundamental principle: the text must remain readable, accessible, and must never break the structure or lose information.  
  • The text must always scale proportionally with user zoom. Text resizing must never be blocked.  
  • Zooming must never cause text to be truncated or hidden. The component must expand vertically to allow line wrapping.  
  • The component’s height and width must be flexible, never fixed, in order to automatically adapt its dimensions according to the level of zoom.  
  • Even if, the component has a max-height or a max-width for resizing control purposes, technically, during user zoom in, these limitations are not fixed but must be scalable in order to adapt to the user’s zoom level.  
  • In order to preserve the same display rendering, numbers, uppercase/lowercase letters, and bullet points follow the same rules as the text.

<img src="images/price@multiline_and_responsiveness_img.png" alt="price@multiline_and_responsiveness_img" width="433">

# Specs

## Layout and spacing

<img src="images/price@spec_layout_spacing.png" alt="price@spec_layout_spacing" width="864">

# Accessibility

## Behaviour and accessibility

### Nature of the component
A price is information, not an action. It does not require Hover, Pressed or Focus states. The helper link, when present, retains its own interactive behaviours.

### Reading order
Provide a comprehensible reading order for the amount, currency, tax information and billing period. Assistive technologies must be able to distinguish the current price from the original price.

### Promotional price
Do not rely solely on colour or the strike-through on the original price to communicate a discount. Provide explicit textual context where necessary.

### Readability
Maintain sufficient contrast for amounts as well as secondary information. A smaller size must not make essential conditions difficult to read.

### Helper link
Use a label that describes its destination or purpose, for example “View offer terms”, and allow it to be used with a keyboard with visible focus.

# Develop

## Developer documentation

| Platform | Developer documentation |
|---|---|
| OUDS Web | Not available yet |
| OUDS Android | Not available yet |
| OUDS iOS | Not available yet |
| OUDS Flutter | Not available yet |

# Changelog

## Availability

| Platform | Resource | Status | Version |
|---|---|---|---|
| Figma | Design component | Early Access | 1.0.0 |
| OUDS Web (former Boosted) | Web dev documentation | To do | – |
| OUDS Android - Jetpack Compose | Android dev documentation | To do | – |
| OUDS iOS - Swift | iOS dev documentation | To do | – |
| OUDS Flutter | Flutter dev documentation | To do | – |

## Design changelog

| Date | Number | Notes |
|------|--------|-------|
| Dec 9, 2026 | 1.0.0 | Component creation |
