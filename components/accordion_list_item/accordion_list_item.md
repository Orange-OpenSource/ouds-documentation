---
id: accordion-list-item
category: Content display
family: Accordion
---

# Accordion list item

An accordion list item is a UI element shaped like a row, that reveals or hides related content within the current context.

# Guideline

<img src="images/hero_image_accordion_list_item.png" alt="hero_image_accordion_list_item" width="864">

## Anatomy

<img src="images/accordion_list_item@anatomy_img.png" alt="accordion_list_item@anatomy_img" width="864">

| # | Element | Purpose | Optional |
|---|---------|---------|----------|
| 1 | Container | The full-width trigger row that expands and collapses the section, with optional background | No |
| 2 | Leading container | Icon, image, avatar, flag or slot that helps users recognise the section | Yes |
| 3 | Label | Names the section; Default, Bold or Slot, with optional overline and extra label | No |
| 4 | Description | Supporting text below the label that says what the section contains | Yes |
| 5 | Trailing container | Secondary information such as text, a badge or a tag | Yes |
| 6 | Expanding indicator | Chevron or plus icon that shows whether the section is open, at the end or the start | No |
| 7 | Expanded container | The revealed content: Expanded text and/or the Expand slot | Yes |
| 8 | Divider | Separates adjacent accordion items that share the same surface | Yes |

## Definition

An accordion list item is a UI element shaped like a row, that reveals or hides related content within the current context.

Accordion items are typically stacked vertically, allowing users to scan sections and expand only the information they need.

## Size

<!-- zh-row -->

**`Default`** Use the Default size in most interfaces.  
It provides sufficient spacing for standard accordion lists, multiline labels and visual elements.

**`Small`** Use the Small size in compact layouts where information density is important.

The Small size is best suited to:  
• Short labels.  
• Simple supporting information.  
• Compact desktop accordion lists.

⚠️ Do not mix Default and Small items within the same continuous accordion unless they represent clearly different sections or levels of hierarchy.

<img src="images/accordion_list_item@size_img.png" alt="accordion_list_item@size_img" width="433">

## Alignment

<!-- zh-row -->

**`Center`** Center alignment is the default for items containing:  
• A single-line label.  
• Short supporting content.  
• Leading and trailing elements with similar dimensions.

⚠️ Do not use Center alignment when it makes an icon, avatar, value or Expanding indicator appear visually disconnected from the main label.

**`Top`** Use Top alignment when:  
• The label wraps onto multiple lines.  
• A Description or Extra label is displayed.  
• The Bottom slot is enabled.  
• Leading or Trailing content must remain aligned with the beginning of the text.  
• The different content areas have noticeably different heights.

⚠️ Top alignment only changes the visual alignment of the trigger content. It must not affect the expand or collapse behaviour.

<img src="images/accordion_list_item@alignment_img.png" alt="accordion_list_item@alignment_img" width="433">

## Expanded

<!-- zh-row -->

**`False`** Use the collapsed state when the additional content is hidden. Only the trigger content remains visible, allowing users to scan the available accordion sections quickly.

**`True`** Use the expanded state when the additional content related to the trigger is visible. The revealed content should directly explain, complete or provide additional information about the Label above it.

⚠️ Expanded content must remain clearly associated with its trigger. Avoid revealing content that introduces an unrelated topic or appears to belong to another accordion item.

<img src="images/accordion_list_item@expanded_img.png" alt="accordion_list_item@expanded_img" width="433">

## Expanded text

<!-- zh-row -->

**`False`** No standard text content is displayed in the expanded area.  
Use this option when the expanded content is provided only through Expanded slot, or when no additional text is required.

**`True`** Standard text content is displayed below the accordion trigger when the item is expanded.

Use it for:  
• Short explanations.  
• Additional details.  
• Instructions.  
• Supporting information related to the accordion topic.

⚠️ Keep Expanded text focused on the topic introduced by the trigger. For complex structures, multiple components or interactive content, use Expanded slot instead.

<img src="images/accordion_list_item@expanded_text_img.png" alt="accordion_list_item@expanded_text_img" width="433">

## Slot (Below text)

The Below text slot adds custom supporting content directly below the main text content.  
Use it when additional information needs to remain closely associated with the Label, Description or other text content rather than span the complete trigger width.  
The slot follows the position and alignment of the text container. Its exact placement may vary depending on the Accordion component structure.

<!-- zh-row -->

**`False`** No additional content is displayed below the main trigger content.

**`True`** A custom content area is displayed directly below the main text content.

⚠️ Keep Below text content concise.  
⚠️ Use Slot (bottom) when the content requires a wider area outside the text container.  
⚠️ Use Slot (Expand) when the content should only become visible after expansion.

<img src="images/accordion_list_item@slot_below_text_img.png" alt="accordion_list_item@slot_below_text_img" width="433">

## Slot (Bottom)

The Bottom slot adds custom supporting content below the complete trigger content.  
Use it when information needs to remain visible independently of the Expanded state and requires more space or flexibility than the standard text properties.  
The slot is positioned at the bottom of the trigger area. Its exact width and alignment may vary depending on the Accordion component structure.

<!-- zh-row -->

**`False`** No additional content is displayed below the main trigger content.

**`True`** A custom supporting area is displayed below the main trigger content.

⚠️ Bottom slot content remains part of the trigger and should not behave as an independent action.  
⚠️ Use Slot (below text) when the information needs to remain closely aligned with the main text content.  
⚠️ Use Slot (Expand) when the content should only become visible after expansion.

<img src="images/accordion_list_item@slot_bottom_img.png" alt="accordion_list_item@slot_bottom_img" width="433">

## Slot (Expand)

The Expand slot adds custom content inside the expanded area of the Accordion.  
Use it when the revealed content requires a structure that cannot be represented clearly by standard Expanded text alone.  
The slot is displayed only when the Accordion is expanded. Its exact placement inside the expanded area may vary depending on the Accordion component structure.

<!-- zh-row -->

**`False`** No additional content is displayed below the main trigger content.

**`True`** A custom content area is displayed when the Accordion is expanded.

⚠️ Use Slot (below text) or Slot (bottom) when the content needs to remain visible in both collapsed and expanded states.

<img src="images/accordion_list_item@slot_expand_img.png" alt="accordion_list_item@slot_expand_img" width="433">

## Alternative icon

<!-- zh-row -->

**`False`** Use the default chevron as the Expanding indicator. The direction of the chevron changes with the Expanded state to communicate whether the section can be opened or closed.  
This is the recommended option for standard accordion patterns.

**`True`** Use the alternative expand / collapse icon when the product context requires the + pattern instead of a chevron.  
The icon must communicate the same expanded state consistently across all items within the same accordion.

⚠️ Do not mix chevron and + indicators within the same accordion. Different indicators may suggest different behaviours even when the interaction is identical.

<img src="images/accordion_list_item@alternative_icon_img.png" alt="accordion_list_item@alternative_icon_img" width="433">

## Reverse

<!-- zh-row -->

**`False`** Use False as the standard layout. The Expanding indicator is displayed at the logical end of the trigger, after the main content and any optional Trailing content.

True  
Use Reverse when the Expanding indicator needs to appear at the logical start of the trigger. The indicator is positioned before the main content.

⚠️ Keep the same indicator position for equivalent items within the same accordion. Do not alternate between standard and reversed layouts only for visual variety.

<img src="images/accordion_list_item@reverse_img.png" alt="accordion_list_item@reverse_img" width="433">

## Leading

Leading content appears before the main Label and supports recognition or identification of the accordion topic. Use it when a visual element helps users understand the section more quickly.

⚠️ Leading content remains part of the complete accordion trigger and must not behave as an independent action.

<!-- zh-row -->

**`False`** No Leading content is displayed. The main content starts at the default horizontal padding.

**`True`** A Leading container is displayed before the main content. Use the Leading container type property to define its content, such as an Icon, Image, Avatar, Flag thumbnail or custom Slot.

<img src="images/accordion_list_item@leading_img.png" alt="accordion_list_item@leading_img" width="433">

## Leading container type

### Icon
Use an Icon to reinforce the meaning of the accordion topic or help users identify a familiar category, object, service or status.

<!-- zh-row -->

#### Size
Controls the visual prominence of the icon.

⚠️ Use the same icon size for equivalent items within the same accordion. Do not mix sizes arbitrarily. Different sizes may suggest a hierarchy or importance that does not exist.

**`Medium`** Use for standard and compact accordion items. This is the preferred size when the icon provides secondary visual support.

**`Large`** Use when the icon needs stronger prominence or when the item has a larger height, multiline content or additional supporting information.

<img src="images/accordion_list_item@leading_container_type_icon_size_img.png" alt="accordion_list_item@leading_container_type_icon_size_img" width="433">

<!-- zh-row -->

#### Status
Defines the semantic colour applied to the icon.

&nbsp;

**Not functional**

**`Neutral`** Use when the icon does not communicate a specific semantic status.

&nbsp;

**Functional**

⚠️ Use semantic statuses only when the icon represents the same meaning as the status. Do not use a semantic colour only for decoration or visual variety.

**`Positive`** Use for successful, completed or beneficial states.

**`Info`** Use for neutral information that requires additional attention.

**`Warning`** Use for situations that may require caution or user awareness.

**`Negative`** Use for errors, failures, destructive outcomes or critical problems.

<img src="images/accordion_list_item@leading_container_type_icon_status_img.png" alt="accordion_list_item@leading_container_type_icon_status_img" width="433">

<!-- zh-row -->

#### Badge
Controls whether an additional badge is displayed with the icon.

**`False`** Display the icon without a badge.

**`True`** Display a badge when a notification must be associated with the icon.

<img src="images/accordion_list_item@leading_container_type_icon_badge_img.png" alt="accordion_list_item@leading_container_type_icon_badge_img" width="433">

### Image
Use an image when visual identification of the accordion section is important, for example for a product, service, destination, article or media topic.  
The image should help users recognise the subject before expanding the section.

<!-- zh-row -->

#### Size
Controls the dimensions and visual prominence of the image.

⚠️ Use the same image size for equivalent items within the same accordion. Do not mix sizes arbitrarily. Different sizes may suggest a hierarchy or importance that does not exist.

**`Medium`** Use in compact or information-dense accordions where the image remains secondary to the text.

**`Large`** Use in standard accordion items where visual identification is important.

**`Xlarge`** Use when the image is a significant part of recognising the content, such as a product or media preview.

<img src="images/accordion_list_item@leading_container_type_image_size_img.png" alt="accordion_list_item@leading_container_type_image_size_img" width="433">

<!-- zh-row -->

#### Ratio
Defines the aspect ratio of the image container.

⚠️ Do not crop meaningful content in a way that makes the image difficult to understand. Use an appropriate focal point when the source image is cropped automatically.

**`1x1`** Use for square visual content such as products, logos, album covers or profile-related imagery.

**`16x9`** Use for landscape content such as editorial images or wide media thumbnails.

<img src="images/accordion_list_item@leading_container_type_image_ratio_img.png" alt="accordion_list_item@leading_container_type_image_ratio_img" width="433">

<!-- zh-row -->

#### Rounded corner
Defines whether the image is displayed with square or rounded corners. The corner style should reflect the type of content and remain consistent with the visual language used elsewhere in the product.

**`False`** Displays the image with square corners.

**`True`** Displays the image with rounded corners.

<img src="images/accordion_list_item@leading_container_type_image_rounded_corner_img.png" alt="accordion_list_item@leading_container_type_image_rounded_corner_img" width="433">

<!-- zh-row -->

**⚠️ Motion & Animation accessibility rules**

The use of motion and animation in our products and components requires particular attention to the accessibility guidelines available in the dedicated section of this documentation.

&nbsp;

#### Animated
Displays animated content, such as a GIF or WEBP file. Use when the animation provides meaningful visual information or helps communicate the nature of the content.

**`False`** Displays a static image. Use when animation does not provide meaningful information or when a still representation is sufficient.

**`True`** Displays animated content. Use when the animation provides meaningful visual information or helps communicate the nature of the content.

<img src="images/accordion_list_item@leading_container_type_image_animated_img.png" alt="accordion_list_item@leading_container_type_image_animated_img" width="433">

### Avatar
Use an avatar when the accordion section relates to a person, profile, team, organisation or account. An avatar supports visual recognition but must always be accompanied by a visible text label identifying the represented entity.

<!-- zh-row -->

#### Size

**`Medium`** Use in compact accordions or when the avatar is secondary to the content.

**`Large`** Use in standard people or account sections.

**`Xlarge`** Use when identity is a primary part of the section or when additional avatar details must remain visible.

<img src="images/accordion_list_item@leading_container_type_avatar_size_img.png" alt="accordion_list_item@leading_container_type_avatar_size_img" width="433">

<!-- zh-row -->

#### Type
Defines the content displayed inside the avatar.

**`Image`** Use when a profile image, portrait or organisation logo is available. Avoid images containing small text or complex details.

**`Initials`** Use as a fallback when no suitable image is available. Initials should be generated consistently from the displayed name.  
• Use a predictable rule, such as the first letters of the first and last names. Do not rely on initials alone to identify the person, as several users may share the same initials.

**`Icon`** Use for generic accounts, anonymous profiles, teams or entities that do not have an individual image or initials.

<img src="images/accordion_list_item@leading_container_type_avatar_type_img.png" alt="accordion_list_item@leading_container_type_avatar_type_img" width="433">

<!-- zh-row -->

#### Badge
Controls whether a badge is displayed on the avatar.

**`False`** Display the avatar without additional status information.

**`True`** Display a badge when a secondary status must be associated with the avatar, such as availability, verification or account state.

⚠️ Do not use the badge as the only way to communicate an important state. The same information should be available through text or assistive technology.  
When Badge is enabled, additional properties become available.

<img src="images/accordion_list_item@leading_container_type_avatar_badge_img.png" alt="accordion_list_item@leading_container_type_avatar_badge_img" width="433">

<!-- zh-row -->

#### Badge type
Defines the visual content used in the avatar.

**`Badge`** Use for simple state indicators. Do not rely on colour alone to communicate a functional status. Provide an additional text label or accessible description.

**`Badge Icon`** Use when the badge carries important or specific information. The icon must support understanding without relying on colour alone and should have an accessible description when required.

⚠️ For Neutral and Accent statuses, the icon can be adapted to the context. For functional statuses, the icon is predefined and must not be changed, ensuring consistent and accessible status communication across the design system.

<img src="images/accordion_list_item@leading_container_type_avatar_badge_type_img.png" alt="accordion_list_item@leading_container_type_avatar_badge_type_img" width="433">

<!-- zh-row -->

#### Badge status
Defines the semantic colour of the badge.

⚠️ Colour alone must not communicate the state. Provide a visible label, description, tooltip where appropriate, or an accessible text equivalent in implementation.

&nbsp;

**Non functional**

**`Neutral`** Use for non-semantic or inactive information.

**`Accent`** Use to highlight a branded or selected state that is not positive, negative or informational.

&nbsp;

**Functional**

**`Positive`** Use for available, active, verified or successful states.

**`Info`** Use for additional neutral information.

**`Warning`** Use for a state requiring attention or caution.

**`Negative`** Use for unavailable, failed, blocked or notification states.

<img src="images/accordion_list_item@leading_container_type_avatar_badge_status_img.png" alt="accordion_list_item@leading_container_type_avatar_badge_status_img" width="433">

<!-- zh-row -->

### Flag
Use a flag to represent a country, territory or regional context when this information helps users identify the accordion section.  
A flag may support visual recognition, but it must not replace the corresponding country, territory or language name. Flags should be used carefully because countries, languages and nationalities do not always have a one-to-one relationship.

⚠️ Always provide the corresponding country, territory or language name as visible text. The accessible name should describe the represented country or territory, not the visual appearance of the flag.

<img src="images/accordion_list_item@leading_container_type_flag_img.png" alt="accordion_list_item@leading_container_type_flag_img" width="433">

<!-- zh-row -->

### Slot
Use Slot for custom leading content that cannot be represented by Icon, Image, Avatar or Flag.  
Slot provides flexibility for specific product requirements but should be used as an exception rather than the default solution.

&nbsp;

#### ⚠️ Interaction
The complete Accordion trigger already controls whether its associated content is expanded or collapsed.

Custom Slot content inside the trigger must not contain:  
• Buttons  
• Links  
• Checkboxes  
• Radio buttons  
• Toggles  
• Menus  
• Any independently focusable element

Nested interactive elements create conflicting activation and focus behaviour and may make it unclear whether an interaction expands the accordion or activates another control.  
When an independent action is required, place it inside the expanded content or use another component designed to support multiple actions.

<img src="images/accordion_list_item@leading_container_type_slot_img.png" alt="accordion_list_item@leading_container_type_slot_img" width="433">

## Trailing

Trailing content appears after the main content and communicates secondary information related to the accordion section.  
It may be used for a value, status, category or supplementary visual element that helps users understand the section before expanding it.  
Trailing content remains part of the accordion trigger and must not behave as an independent action.

<!-- zh-row -->

**`False`** No Trailing content is displayed. The main content can use the available width before the Expanding indicator.

**`True`** A Trailing container is displayed after the main content and before the Expanding indicator. Use the Trailing container type property to define its content, such as Text, Badge, Tag, Icon, Image, Avatar, Flag or custom Slot.

⚠️ Keep sufficient visual separation between the Trailing content and Expanding indicator so that the secondary information is not mistaken for the expand / collapse control.

<img src="images/accordion_list_item@trailing_img.png" alt="accordion_list_item@trailing_img" width="433">

## Trailing container type

<!-- zh-row -->

### Shared container type
The following types reuse the properties and guidance documented under Leading container type:  
Icon, Image, Avatar, Flag and Slot.

Their meaning and nested properties remain the same. Only their position within the trigger changes.

⚠️ Trailing content remains part of the same accordion trigger and must not suggest an independent action.

⚠️ Avoid using the same container type in both Leading and Trailing positions within the same item unless there is a clear content reason.

<img src="images/accordion_list_item@trailing_container_type_shared_container_types_img.png" alt="accordion_list_item@trailing_container_type_shared_container_types_img" width="433">

### Trailing Text
Use Text to display a short value or secondary piece of information associated with the accordion section.

⚠️ Keep Trailing text concise. When the information requires a sentence or explanation, use the Description or place the information inside the expanded content instead.

⚠️ Trailing text must not look like a separate link or action.

⚠️ Keep trailing text to 1–2 words whenever possible. Longer content can reduce the space available for the primary label and cause excessive wrapping, especially when users zoom in or increase the text size.

<!-- zh-row -->

**`Label`** Use Label for standard secondary information that should remain clearly readable without drawing more attention than the primary Label.

**`Label muted`** Use Label muted for low-priority metadata that supports the item but is not essential to understanding the accordion topic.

**`Label strong`** Use Label strong when the value requires additional visual emphasis, for example when users need to compare important values across several accordion sections.

**`Label + Extra label`** Use Label + Extra label when a value requires a short qualifier, unit or supporting label.

<img src="images/accordion_list_item@trailing_container_type_text_img.png" alt="accordion_list_item@trailing_container_type_text_img" width="433">

### Trailing Badge
Use a Badge to communicate a compact status or notification associated with the accordion section.  
A Badge contains secondary information and must not replace the primary Label or Description.

<!-- zh-row -->

#### Type

**`Badge`** Use Badge for a short textual status. Keep the label concise and use terminology consistently throughout the product.

**`Badge count`** Use Badge count to display a short numerical quantity related to the accordion section, such as unread items, notifications or occurrences.

The count must have a clear relationship with the primary Label. Users should not need to guess what is being counted.

⚠️ When the meaning of the count is not obvious from the Label, provide additional context through visible or accessible text.

<img src="images/accordion_list_item@trailing_container_type_badge_type_img.png" alt="accordion_list_item@trailing_container_type_badge_type_img" width="433">

<!-- zh-row -->

#### Status
The Status property defines the semantic colour and meaning of the Badge.

⚠️ Colour must not be the only way the meaning is communicated. Provide an equivalent accessible description.

&nbsp;

**Not functional**

**`Neutral`** Used for general labels without specific emphasis.

**`Accent`** Use to highlight branded or noteworthy information that does not correspond to a functional status.  
Do not use Accent only to make the accordion item more visually prominent.

&nbsp;

**Functional**

**`Positive`** Use for successful, active, available or completed states.

**`Info`** Use for additional neutral information that may require attention but does not indicate success or risk.

**`Warning`** Use for states that require caution, awareness or future action.

**`Negative`** Draws attention to important or critical information.  
Often used for errors, restrictions, or urgent messages, but not exclusively for failures.

<img src="images/accordion_list_item@trailing_container_type_badge_status_img.png" alt="accordion_list_item@trailing_container_type_badge_status_img" width="433">

<!-- zh-row -->

#### Badge size

**`XSmall`** Use for very compact Badges within Small accordion items or dense layouts.

**`Small`** Use for standard compact notification badge.

**`Medium`** Use when the Badge requires stronger visibility or accompanies a larger accordion item.

**`Large`** Use only in spacious layouts where the Badge is a significant secondary element.

⚠️ Regardless of size, the Badge should remain visually secondary to the accordion Label and Expanding indicator.

<img src="images/accordion_list_item@trailing_container_type_badge_size_img.png" alt="accordion_list_item@trailing_container_type_badge_size_img" width="433">

<!-- zh-row -->

#### Badge count size

**`Medium`** Use Medium for standard or compact accordion items.

**`Large`** Use Large when the accordion item uses larger dimensions or when a larger Badge count is required to remain visually balanced with the surrounding content.

<img src="images/accordion_list_item@trailing_container_type_badge_count_size_img.png" alt="accordion_list_item@trailing_container_type_badge_count_size_img" width="433">

<!-- zh-row -->

#### State

**`Enabled`** Use when the Badge communicates a current and applicable status or count.

**`Disabled`** Use when the information represented by the Badge is inactive, unavailable or no longer applicable.  
The Badge state is independent from the Accordion list item state. A Disabled Badge does not disable the accordion or prevent users from expanding it.

⚠️ Do not use Disabled merely to reduce the visual emphasis of the Badge.

<img src="images/accordion_list_item@trailing_container_type_badge_state_img.png" alt="accordion_list_item@trailing_container_type_badge_state_img" width="433">

### Trailing Tag
Use a Tag to communicate a category, attribute, classification or compact status related to the accordion section. A Tag can provide useful context before expansion and help users scan or compare several accordion items.

⚠️ The Tag is informational within the accordion trigger. It must not appear selectable or behave as an independent action.

⚠️ A Tag must not be used to communicate the Expanded state. Use the Expanding indicator for expand and collapse behaviour.

<!-- zh-row -->

#### Appearance

**`Emphasized`** Use Emphasized when the Tag communicates information that should be easy to notice while remaining secondary to the primary Label.

**`Muted`** Use Muted for low-priority categories or supporting metadata.

<img src="images/accordion_list_item@trailing_container_type_tag_appearance_img.png" alt="accordion_list_item@trailing_container_type_tag_appearance_img" width="433">

<!-- zh-row -->

#### Status

**Not functional**

**`Neutral`** Use Neutral for general categories, attributes or metadata without a specific semantic meaning.

**`Accent`** Use Accent for branded or noteworthy information that does not correspond to a functional status.

&nbsp;

**Functional**

⚠️ Always use the functional text associated with success.

**`Positive`** Indicates a successful or confirmed status, such as completed tasks or active states.

**`Warning`** Signals potential issues or actions that require user attention.

**`Negative`** Communicates errors, failed actions, or negative outcomes.

**`Info`** Represents informational content, tips, or supportive context.

<img src="images/accordion_list_item@trailing_container_type_tag_status_img.png" alt="accordion_list_item@trailing_container_type_tag_status_img" width="433">

<!-- zh-row -->

#### Layout

**`Text only`** A Tag that displays only text. Use for simple labels, categories or keywords without an additional visual indicator.

**`Text + Bullet`** A Tag with a small indicator alongside the text. Use when the indicator helps reinforce a status, presence or activity.

**`Text + Icon`** A Tag that includes an icon before the text. Use when the icon helps users recognise or understand the meaning of the Tag more quickly.

<img src="images/accordion_list_item@trailing_container_type_tag_layout_img.png" alt="accordion_list_item@trailing_container_type_tag_layout_img" width="433">

<!-- zh-row -->

#### Size

**`Small`** Use Small as the standard and recommended size within the Accordion list item.  
It keeps the Tag visually secondary, preserves space for the primary Label and Expanding indicator, and works well in compact or information-dense layouts.

**`Default`** Use Default when the accordion item uses a larger layout or when the Tag must align with other Default-size Tags in the same interface.

<img src="images/accordion_list_item@trailing_container_type_tag_size_img.png" alt="accordion_list_item@trailing_container_type_tag_size_img" width="433">

<!-- zh-row -->

#### State

**`Enabled`** The default state of the Tag, used to display current information or status.

**`Loading`** Use Loading when the information represented by the Tag is being updated and the loading state itself is useful to users.

**`Disabled`** Use Disabled when the information represented by the Tag is unavailable, inactive or no longer applicable.  
The Tag state does not control the Accordion list item. A Disabled Tag does not prevent the section from being expanded.

**`Skeleton`** A placeholder state shown before the Tag content is available.

<img src="images/accordion_list_item@trailing_container_type_tag_state_img.png" alt="accordion_list_item@trailing_container_type_tag_state_img" width="433">

<!-- zh-row -->

#### Rounded corner

**`False`** Displays the Tag with square corners.  
Use when the product context requires a more structured visual treatment or when square Tags are used consistently elsewhere in the interface.

**`True`** Displays the Tag with fully rounded corners.  
Use the rounded appearance when it matches the visual language of the product and other Tags in the same interface.

⚠️ Keep the same corner treatment for equivalent Tags within the same accordion or product context.

This option is available for all brand themes

| Brand theme | Status |
|---|---|
| Orange | ✅ Available |
| Orange Compact | ✅ Available |
| Sosh | ✅ Available |
| Wireframe | ✅ Available |

<img src="images/accordion_list_item@trailing_container_type_tag_rounded_corner_img.png" alt="accordion_list_item@trailing_container_type_tag_rounded_corner_img" width="433">

## Divider

<!-- zh-row -->

**`False`** No Divider is displayed.  
Use this option when accordion items are already separated by spacing, individual backgrounds or another clear grouping method.

**`True`** A Divider is displayed between accordion items.

Use it when several items share the same surface and additional visual separation improves scanning.

⚠️ The Divider separates adjacent accordion items. It must not visually separate the trigger from its own expanded content.

<img src="images/accordion_list_item@divider_img.png" alt="accordion_list_item@divider_img" width="433">

## Background

<!-- zh-row -->

**`False`** The accordion item uses the surrounding container surface without an individual background. Use this option for standard continuous accordion lists.

**`True`** A Background is applied to the accordion trigger.  
Use it when an item needs stronger visual separation from the surrounding content or when accordion sections are presented as distinct grouped elements.

⚠️ Use the same background treatment for equivalent items within the same accordion. Avoid using Background only to make one section appear more important.

<img src="images/accordion_list_item@background_img.png" alt="accordion_list_item@background_img" width="433">

## Label type

<!-- zh-row -->

**`Default`** Use Default for most accordion items.  
It provides the standard visual hierarchy and should be the preferred option for common section names, questions and topics.

**`Bold`** Use Bold when the primary Label requires stronger emphasis.

Suitable for:  
• Important section names.  
• Accordion lists where Labels must be scanned quickly.

**`Slot`** Use Slot when the standard Label cannot support the required content structure.

The Slot may be used for custom primary content such as:  
• A product-specific text arrangement.  
• A combination of text elements not supported by the standard properties.

⚠️ The Label Slot remains part of the accordion trigger. Do not place an independent button, link or other interactive control inside it.

<img src="images/accordion_list_item@label_type_img.png" alt="accordion_list_item@label_type_img" width="433">

## Overline

<!-- zh-row -->

**`False`** No overline is displayed.

**`True`** A short contextual Label is displayed above the primary Label.  
Use an Overline to provide a short qualifier that helps users understand the context of the accordion section before reading its main Label.  
Keep the Overline concise and secondary to the primary Label.

<img src="images/accordion_list_item@overline_img.png" alt="accordion_list_item@overline_img" width="433">

## Extra label

<!-- zh-row -->

**`False`** No extra label is displayed.

**`True`** An additional short Label is displayed with the primary Label.

Use an Extra label for:  
• A secondary name.  
• A short complementary value.  
• A short piece of information directly related to the accordion section.

⚠️ The Extra label should provide useful context before expansion without competing with the primary Label.

<img src="images/accordion_list_item@extra_label_img.png" alt="accordion_list_item@extra_label_img" width="433">

## Description

<!-- zh-row -->

**`False`** No supporting description is displayed.

**`True`** Supporting text is displayed below the primary Label.  
Use a Description when users need additional context to understand the accordion topic or what information will be available after expansion.

⚠️ Keep the Description concise. Detailed information should normally be placed inside the Expanded content rather than duplicated in the trigger.

<img src="images/accordion_list_item@description_img.png" alt="accordion_list_item@description_img" width="433">

## Rich text

<!-- zh-row -->

Rich text should be used sparingly to improve scanning and highlight the most important part of the information. It must never compensate for unclear writing.

&nbsp;

### Strong text
• Strong text can be used sparingly in the Description or Expanded text to highlight key information, such as a status, date, amount or required step. Rich text must use the **Label/Medium/Strong** token only.  
• No other text styles or custom font weights should be used.

&nbsp;

### ⚠️ Underline text and Hyperlinks
• Underlined text must not be applied manually in the Description as users commonly interpret underlined content as a hyperlink.

<img src="images/accordion_list_item@rich_text_img.png" alt="accordion_list_item@rich_text_img" width="433">

## Technical layout adjustments

<!-- zh-row -->

Even though the component structure is unique in Figma for easier use by designers, its technical implementation may differ between Web and native environments to respect the layout conventions of each platform.  
The trigger and its Expanded content must nevertheless remain visually aligned and clearly perceived as parts of the same accordion section.

&nbsp;

### Web (mobile, tablet, and desktop)
The component is contained within the browser layout and respects its safety margins.  
It therefore does not extend into the area reserved for the margin grid.  
The component uses internal padding-inline, and its position follows the column structure defined by the surrounding container.  
When expanded, the revealed content follows the same horizontal alignment as its associated trigger.

&nbsp;

### Native app (Android, iOS, Flutter)
The component may use the complete screen display area according to the native edge-to-edge layout.  
Its internal padding-inline is therefore replaced by the corresponding grid-margin tokens.  
The trigger and Expanded content must follow the same grid alignment so that the relationship between them remains visually clear.

<img src="images/accordion_list_item@technical_layout_adjustments_img.png" alt="accordion_list_item@technical_layout_adjustments_img" width="433">

## Multiline and responsiveness

<!-- zh-row -->

### Multiline
The Accordion list item supports multiline content. The number of lines is not limited.  
The Label, Extra label, Description, Trailing text and other supported text content must wrap when there is not enough horizontal space.  
The trigger expands vertically to display its complete content. Do not use a fixed height or truncate information that users need to understand the accordion section.

⚠️ Use Top alignment when the Label wraps onto multiple lines or when the item contains a Description or Bottom slot. The Expanding indicator must remain visible and must not overlap, truncate or become visually disconnected from the trigger content.

⚠️ Keep the primary Label concise. Multiline content is supported, but excessively long Labels make accordion lists more difficult to scan.

&nbsp;

### Max-width vs full-width
The Accordion list item does not have a default maximum width. Its width is defined by its parent container or accordion layout.  
The trigger's interactive surface extends across its complete visible width. The clickable area must not be limited to the Label or Expanding indicator.  
On wide layouts, the text area may use a product-defined maximum width to maintain readability.  
The Background, Divider, Hover, Pressed and Focus treatments must continue to respect the complete accordion trigger.

The Expanding indicator remains positioned according to the Reverse property:  
• At the logical end when Reverse is False.  
• At the logical start when Reverse is True.

Optional Leading and Trailing content must not reduce the text area to an unusable width.

⚠️ Do not apply a text maximum width that creates a large visual gap between the Label, related Trailing content and Expanding indicator. The relationship between all parts of the trigger must remain clear.

&nbsp;

### User zoom in/out
The Accordion list item must remain readable, operable and complete when users zoom the interface or increase the text size.

The component must adapt without clipping, overlapping or hiding meaningful information.

⚠️ Avoid combining too many optional elements. Trailing content with Hug contents may leave too little space for the Label and Description, causing excessive wrapping. Prioritise the main text area and simplify non-essential content when space is limited.

• Text must resize with the user's browser or system settings. Text resizing must not be blocked.  
• The Label, Extra label, Description, Trailing text, Badge, Tag and Expanded text must wrap when required.  
• The trigger must expand vertically according to its content. Do not use a fixed height.  
• The complete visible trigger must remain one interactive target.  
• The Expanding indicator must remain visible and must not overlap the text or move onto a separate unrelated line.  
• Leading and Trailing content must remain aligned with the related text. Use Top alignment when increased text size creates multiline content.  
• Optional decorative content may be simplified on narrow layouts, but meaningful statuses and supporting information must remain available.  
• Do not truncate essential Labels, statuses, prices, dates or values to preserve the original desktop layout.  
• Hover, Focus and Pressed treatments must adapt to the increased trigger dimensions and continue to cover the complete interactive area.  
• The Expanding indicator must remain at the logical start or end according to the Reverse property after responsive reflow.  
• When expanded, the revealed content must reflow independently without changing the relationship between the trigger and its content.  
• The component must support longer translated content without changing its meaning or losing information.

⚠️ Do not reduce the font size, hide the Description or remove meaningful status information solely to keep the trigger on one line.

<img src="images/accordion_list_item@multiline_and_responsiveness_img.png" alt="accordion_list_item@multiline_and_responsiveness_img" width="433">

## Animation

When enabled, the accordion uses a smooth expansion animation (entry and exit) rather than appearing with an immediate cut.  
The accordion content expands from its collapsed state when opened, providing a clear visual transition that helps users understand the relationship between the trigger and the revealed content and establishes a stronger sense of spatial continuity.

## Slot spacing customization

# Specs

## Layout and spacing

<img src="images/accordion_list_item@spec_layout_spacing.png" alt="accordion_list_item@spec_layout_spacing" width="864">

## States

<!-- zh-row -->

**`Enabled`** Enabled is the default state. The item can be expanded or collapsed. The complete trigger row acts as a single control for changing the expanded state.

<img src="images/accordion_list_item@states_enabled_img.png" alt="accordion_list_item@states_enabled_img" width="433">

<!-- zh-row -->

**`Hover`** Hover provides visual feedback when a pointer is positioned over the trigger. Hover must not move content, change the item's dimensions or reveal information that is only intended to appear after expansion.

<img src="images/accordion_list_item@states_hover_img.png" alt="accordion_list_item@states_hover_img" width="433">

<!-- zh-row -->

**`Focus`** Focus indicates that the Accordion list item is currently selected for keyboard interaction. Display one clear focus treatment around the complete trigger area.

<img src="images/accordion_list_item@states_focus_img.png" alt="accordion_list_item@states_focus_img" width="433">

<!-- zh-row -->

**`Pressed`** Pressed is a temporary state displayed while the accordion trigger is being activated. Apply the pressed treatment to the complete trigger area.

<img src="images/accordion_list_item@states_pressed_img.png" alt="accordion_list_item@states_pressed_img" width="433">

<!-- zh-row -->

**`Disabled`** Use Disabled when the accordion section is temporarily unavailable or cannot currently be expanded. A Disabled item must not respond to activation.

<img src="images/accordion_list_item@states_disabled_img.png" alt="accordion_list_item@states_disabled_img" width="433">

<!-- zh-row -->

**`Skeleton`** Use Skeleton while the accordion item's content is loading and the final trigger information is not yet available. A Skeleton item is a placeholder and must not expand or collapse.

<img src="images/accordion_list_item@states_skeleton_img.png" alt="accordion_list_item@states_skeleton_img" width="433">

# Accessibility

## Motion & Animation accessibility rules

<!-- zh-row -->

In terms of animation, there are accessibility criteria to consider: “Animation from Interactions” and “Pause, Stop, Hide.”  
These two main criteria address different issues:

&nbsp;

### Pause, Stop, Hide - WCAG 2.2.2
This concerns moving, blinking, scrolling, or automatically updating content.  
The question to ask is: does the animation start automatically and meet the criterion’s conditions?  
When a relevant animation lasts more than 5 seconds, users must be able to pause, stop, or hide it.  
The two criteria should therefore be evaluated independently.

&nbsp;

### Reduced Motion (Animation from Interactions) - WCAG 2.3.3
This primarily concerns motion-based animations triggered by user interaction.  
The question to ask is: is the movement essential to the functionality or to the information being conveyed?  
If not, the animation should be removed, reduced, or replaced when the user has enabled Reduced Motion.

ℹ️ The reduced motion preference can be configured by the user at the operating system level and is available to websites through the CSS prefers-reduced-motion media feature.

Concrete application to the Accordion:

&nbsp;

### Pause, Stop, Hide
The expansion and collapse of an accordion are triggered by the user and do not generally fall within the scope of this criterion.  
However, if the expanded content contains moving, blinking, scrolling, or automatically updating content, that content must be evaluated separately.

&nbsp;

### Reduced Motion
The animated expansion and collapse of an accordion are not essential to its functionality or to understanding its content.  
When Reduced Motion is enabled, the animated transition should therefore be removed or replaced with an instantaneous transition.  
Default: animated expansion and collapse  
Reduced Motion: instantaneous expansion and collapse

Concrete application to the illustrations or animated images (leading or trailing container):

&nbsp;

### Pause, Stop, Hide
For an animation that starts automatically and lasts more than 5 seconds, users must be able to pause, stop, or hide the animation when it is presented alongside other content.  
When the animation is short, lasting 5 seconds or less, no pause, stop, or hide control is required.

&nbsp;

### Reduced Motion
If Reduced Motion is enabled, any decorative or not essential animation that is not necessary to understand the content must be removed or replaced with a static representation.  
If an animation conveys essential information, that same information must remain available through a non-animated alternative.

<img src="images/accordion_list_item@motion_animation_accessibility_rules_img.png" alt="accordion_list_item@motion_animation_accessibility_rules_img" width="433">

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
| Figma | [Design component](https://r.orange.fr/r/S-ouds-design-accordion-list-item) | Early Access | 1.1.1 |
| OUDS Web (former Boosted) | Web dev documentation | To do | – |
| OUDS Android - Jetpack Compose | Android dev documentation | To do | – |
| OUDS iOS - Swift | iOS dev documentation | To do | – |
| OUDS Flutter | Flutter dev documentation | To do | – |

## Design changelog

| Date | Number | Notes |
|------|--------|-------|
| Nov 23, 2026 | 1.1.1 | Component update: Label strong property<br>Renamed the "Label bold" property to "Label strong" and the "Label type" value from "Bold" to "Strong" to align with OUDS typography terminology. Updated the component documentation accordingly. No visual changes. |
| Nov 10, 2026 | - | Documentation update: Slot spacing customization<ul><li>Clarified the spacing rules for Below text, Bottom, and Expand slots. Default padding, where present, is optional and can be modified or removed using semantic spacing tokens. Mandatory spacing must be applied outside the slots, within the parent frame.</ul> |
| Nov 2, 2026 | 1.1.0 | <ul><li>For the nested components “Avatar” and “Icon”, remove the control/list-item/color/badge-safety-area token.<br>The token is replaced with a core-team-specific token (ouds/color/bg-selection), allowing designers to manage visual rendering more precisely in Figma based on the backgrounds used.</ul> |
| Sep 1, 2026 | - | <ul><li>Documentation writing: Motion & Animation accessibility rules.</ul> |
| Jul 28, 2026 | 1.0.0 | **Version 2.6 of the design tokens is required for the development of this update.**<ul><li>Component creation</ul> |
