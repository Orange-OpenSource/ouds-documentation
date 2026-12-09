---
id: contained-tabs
category: Navigation
family: Tabs
---

# Contained tabs

Contained tabs is a UI element with a contained style that lets users switch between related views or sections within a defined container or content area.

# Guideline

<img src="images/hero_image_contained_tabs.png" alt="hero_image_contained_tabs" width="864">

## Anatomy

<img src="images/contained-tabs@anatomy_img.png" alt="contained-tabs@anatomy_img" width="864">

| # | Element | Purpose | Optional |
|---|---------|---------|----------|
| 1 | Container | The row that holds the tabs, the divider and the scroll controls | No |
| 2 | Divider container | Holds the divider beneath the tabs; with Full width = True, the divider extends into the grid margin | No |
| 3 | Grid margin container | Aligns the first tab with the left grid margin when Grid margin = True | Yes |
| 4 | Tab 1 | The first tab, always displayed | No |
| 5 | Tab 2 | The second tab, always displayed | No |
| 6 | Tab 3 | An additional tab; Tab 3 to Tab 10 each display one more tab | Yes |
| 7 | Scroll control | The Previous or Next control that scrolls the tab list horizontally (Distribution = Start aligned only) | Yes |
| 8 | Gradient | Fades the tabs that pass behind the scroll control | Yes |
| 9 | Button container | Holds the scroll control button | Yes |

## Definition

Contained tabs is a UI element with a contained style that lets users switch between related views or sections within a defined container or content area.  
The contained style visually groups the tabs within a shared container, creating clearer separation from the surrounding content.

### Differences between tab types

• Contained tabs  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─ Content navigation  
• Line tabs  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─ Page navigation  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─ Content navigation

&nbsp;

### Key definitions
Line tabs are not a chip group, a button group, segmented control, or the main navigation bar of an app.

→ Tabs: Navigates between related views or sections within the same context (where do I want to go?).  
→ Chip group: Filters or categorizes content according to one or more criteria (what do I want to see?).  
→ Button group: Groups several related actions together (what do I want to do?).  
→ Segmented control: Changes the representation or mode of the same information (how do I want to see it?).

## Layout

Layout applies to all the tabs of the component. Use Text + Leading asset or Text + Top asset only when the asset makes the labels easier to understand.

⚠️ **It is strongly recommended not to use different tab configurations within the same Contained tabs (for example, "Text only" tabs alongside "Text + Leading asset" tabs).**

<!-- zh-row -->

**`Text only`** Each tab displays its Label, without an asset.

**`Text + Leading asset`** An asset is displayed before the Label of each tab.

**`Text + Top asset`** Use Text + Top asset when the labels are short and the asset helps draw attention. An asset is displayed above the Label of each tab, and the row is taller than with the other layouts.

**`Asset only`** Each tab displays an asset without a Label. Use Asset that users recognise without a Label. Label strong and Description are not available.

<img src="images/contained-tabs@layout_img.png" alt="contained-tabs@layout_img" width="433">

> ### ℹ️ Text alternative for asset-only tabs
> When using an Asset only layout (Asset type: Icon, Image or slot), always provide a meaningful text alternative to ensure that the tab's purpose remains understandable to users relying on assistive technologies.  
> Use an accessible name through aria-label or visually hidden text (e.g. .sr-only) to describe the tab's purpose.  
> The text alternative must describe the function or destination of the tab, rather than simply the visual appearance of the asset.

## Distribution

In Start aligned, a row whose tabs exceed its width should scroll horizontally. When one of its partly hidden tabs is selected or receives keyboard focus, the row should scroll to display it entirely.

<!-- zh-row -->

**`Justified`** The visible tabs share the width of the row equally, and the content of each tab is centred. The row does not scroll horizontally, and scroll controls Previous and Next are not available.

**`Start aligned`** Use Start aligned when the tabs can exceed the width of the row. Each tab fits its content, and the tabs are aligned to the left of the row. Scroll controls Previous and Next are available.

<img src="images/contained-tabs@distribution_img.png" alt="contained-tabs@distribution_img" width="433">

## State

<!-- zh-row -->

**`Enabled`** Indicates that the tab is available for interaction. Users can select it to display its associated content or view.

**`Disabled`** Indicates that the tab is temporarily unavailable for interaction. Users cannot select it, and its associated content cannot be accessed through this tab. Their asset, indicators (badge or tag) also switch to their Disabled version.

**`Skeleton`** Displays a placeholder version of the tab while its content or data is loading. It indicates that the interface is not yet ready for interaction.  
A Skeleton covers the complete row, the tabs, the divider and the scroll controls are hidden, and the sticky background is not displayed.

<img src="images/contained-tabs@state_img.png" alt="contained-tabs@state_img" width="433">

> **ℹ️ Note (Enabled + Disabled tabs):**  
> The Tabs component can be entirely disabled, meaning that all individual tabs are disabled and cannot be selected.  
> Alternatively, only specific tabs can be disabled while the others remain enabled and interactive.  
> This is useful when certain sections are temporarily unavailable or inaccessible to the user, for example, when a tab requires a subscription or a specific permission that the user does not have.

## Grid margin

The Grid margin property defines how the Tabs component aligns with the page grid and its surrounding container. It determines whether the component must span the full width of the frame or can be positioned within a more restricted layout.

<!-- zh-row -->

**`True`** When enabled, the Tabs component must span the full width of the frame (edge to edge). The first tab is automatically aligned with the left grid margin, ensuring consistency with the page layout.

When the Divider property is enabled, an additional Full width option becomes available to define the divider's horizontal alignment:  
  • Full width = True: The divider spans the entire width of the frame, starting from the left edge of the screen and extending into the grid margins.  
  • Full width = False: The divider starts at the same position as the first tab, aligned with the left grid margin.

When Divider = False, the divider is hidden and the Full width option is not available.  
Hiding the divider is particularly useful when the Tabs component is placed inside another component with a background color different from the page background, such as a header or a colored content container.

**`False`** When disabled, the Tabs component is no longer required to span the full width of the frame. It can be freely positioned within a frame or a restricted-width container, independently of the page grid margins.

This configuration is useful when:  
  • Organizing content within a specific area: For example, when a page contains several distinct content sections, each with its own dedicated Tabs component.  
  • Creating a centered layout: When tabs need to be centered within the page or a container without extending across the entire available width.  
  • Embedding tabs in another component: When the component needs to fit naturally within a card, panel or other constrained content area.

The Divider property can still be enabled or disabled. However, when Divider = True, no Full width option is available: the divider automatically follows the width and alignment of the Tabs component.  
The Sticky background variant is not available when Grid margin = False.

<img src="images/contained-tabs@grid_margin_img.png" alt="contained-tabs@grid_margin_img" width="433">

## Tab 3, 4, etc...

Tab 1 and Tab 2 are always displayed. Tab 3 to Tab 10 each display one more tab.  
Although the number of tabs is technically unlimited, keep the number of tabs to a minimum, ideally no more than 7.

<!-- zh-row -->

**`True`** Tab 3, 4, etc...is displayed.

**`False`** Tab 3, 4, etc...is not displayed.

<img src="images/contained-tabs@tab_img.png" alt="contained-tabs@tab_img" width="433">

## Scroll controls: Previous / Next

⚠️ **These 2 variants are only available for the Distribution=Start aligned variant.**  
As the `Distribution=Justified` option does not allow horizontal scrolling, scroll controls are only available when `Distribution=Left aligned`.

<!-- zh-row -->

### Next

**`True`** Displays the Next scroll control, allowing users to scroll horizontally towards the end of the Tabs component and reveal tabs hidden on the right.

**`False`** Hides the Next scroll control. Users cannot use this control to navigate further towards the end of the tab list.

&nbsp;

### Previous

**`True`** Displays the Previous scroll control, allowing users to scroll horizontally towards the beginning of the Tabs component and reveal tabs hidden on the left.

**`False`** Hides the Previous scroll control. Users cannot use this control to navigate back towards the beginning of the tab list.

<img src="images/contained-tabs@scroll_controls_img.png" alt="contained-tabs@scroll_controls_img" width="433">

> ### ℹ️ Scroll controls in horizontal swipe layouts
> When tabs are displayed in a horizontally scrollable (swipe) layout, Previous and Next scroll controls must always be provided to ensure that users have an alternative way to navigate through the entire tab list, beyond touch gestures.  
> These controls provide an additional navigation method for pointer-based users and help ensure that all tabs remain accessible, regardless of the input method.

## ⚠️ Horizontal scrolling behaviour

Scroll controls are intended to help users navigate through a horizontally overflowing list of tabs without changing the overall layout or reducing the size of individual tabs.

<!-- zh-row -->

### Expected behaviour
• Scroll controls should only be displayed when the tabs exceed the available horizontal space.  
• The Next control is displayed when additional tabs are hidden beyond the right edge of the visible area.  
• The Previous control is displayed when additional tabs are hidden beyond the left edge of the visible area.  
• When the beginning or end of the tab list is reached, the corresponding scroll control should disappear or become disabled.  
• Scrolling must never change the selected tab automatically. The currently selected tab remains selected until the user explicitly chooses another one.

&nbsp;

### Interaction and animation
• Selecting a scroll control triggers a smooth horizontal scrolling animation in the corresponding direction.  
• When briefly pressed, the animation should move the tab list far enough to reveal additional tabs (three tabs at a time or scroll the list by a distance equivalent to 70% of the component’s visible width, rather than moving 3 tabs at a time. This makes navigation more efficient when many tabs are present.), while maintaining a clear and predictable navigation experience.  
• When continuously pressed (until interruption), the scroll movement should feel fluid, continuously and responsive, without abrupt jumps or unnecessary delays.  
• When a user selects a tab that is partially hidden behind a scroll control, the tab list automatically scrolls to bring the selected tab fully into view.  
• The automatic scrolling should use a smooth animation and move only as far as necessary to make the selected tab fully visible (without necessarily being centered within the scrollable area).  
• When the user reaches either end of the tab list, the scrolling stops naturally and the corresponding scroll control is no longer available.  
• The horizontal scrolling behaviour should also support touch and trackpad interactions, where applicable.

&nbsp;

### Accessibility and directionality
• Keyboard navigation: Ensure that all tabs are accessible using keyboard navigation. Horizontal scrolling must not prevent users from reaching or interacting with off-screen tabs.  
• Focus visibility: The focused tab must always remain fully visible within the scrollable area. When keyboard navigation moves focus to an off-screen tab, the container should automatically scroll to reveal it.  
• Screen reader support: Use appropriate semantic roles and ARIA attributes to communicate the tab structure, selected state, relationships between tabs and their associated panels, and the current position within the tab navigation.  
• Directionality (RTL): In right-to-left (RTL) layouts, ensure that the horizontal scrolling direction, scroll controls, tab order and keyboard navigation are adapted consistently to the reading direction.

<img src="images/contained-tabs@horizontal_scrolling_behaviour_img.png" alt="contained-tabs@horizontal_scrolling_behaviour_img" width="433">

<!-- zh-row -->

### Expand tab vs horizontal scrolling

• Avoid combining Expand tabs with horizontal scrolling solely to manage tab overflow.  
• Horizontal scrolling should remain the preferred solution for accessing tabs that exceed the available width.  
• It is not recommended but, Expand tabs may coexist with horizontal scrolling when they provide access to a distinct set of related sub-sections, rather than simply hiding additional tabs.  
• Ensure that both navigation mechanisms remain clearly distinguishable and that the Expand tab is fully visible when interacting with its dropdown.

#### Scrolling and dropdown interaction
• Scroll interaction: Temporarily disable horizontal scrolling of the Tabs container while an Expand tab dropdown is open. This prevents gesture conflicts and ensures that the dropdown remains stable and fully accessible throughout the interaction (Scroll controls=disabled).  
• Dropdown dismissal: Restore horizontal scrolling once the dropdown is dismissed, regardless of how it is closed (selection, outside click, Escape key or other dismissal action).

#### Accessibility and directionality
• Keyboard navigation: Ensure that all tabs, including Expand tabs, and their dropdown options are fully accessible using keyboard navigation. Horizontal scrolling must not prevent users from reaching or interacting with off-screen tabs.  
• Focus visibility: The focused tab must always remain fully visible within the scrollable area. When keyboard navigation moves focus to an off-screen tab, the container should automatically scroll to reveal it.  
• Dropdown interaction: Expand tabs must support keyboard interaction, including opening and closing the dropdown, navigating between its options, and returning focus to the Expand tab when the dropdown is dismissed.  
• Screen reader support: Clearly communicate the Expand tab's interactive nature, its expanded or collapsed state, and the relationship between the tab and its dropdown options using appropriate semantic roles and ARIA attributes.  
• Directionality (RTL): In right-to-left (RTL) layouts, ensure that the horizontal scrolling direction, scroll controls, tab order and dropdown positioning are adapted consistently to the reading direction.

<img src="images/contained-tabs@horizontal_scrolling_behaviour_img2.png" alt="contained-tabs@horizontal_scrolling_behaviour_img2" width="433">

<!-- zh-row -->

### Dropdown positioning (right edge adjustment)

When an Expand tab is positioned close to the right edge of the viewport, the available space may be insufficient to display the associated dropdown while maintaining its default left alignment.

In this case, the dropdown should automatically adjust its horizontal position to remain fully visible within the viewport:  
• Default positioning: The dropdown is left-aligned with its associated Expand tab.  
• Right edge adjustment: When the available space is insufficient, the dropdown shifts horizontally to the left, while maintaining its right edge within the viewport.  
• The dropdown must remain visually associated with its triggering Expand tab.  
• The dropdown must never overflow the viewport or have its content clipped.

<img src="images/contained-tabs@dropdown_positioning_img.png" alt="contained-tabs@dropdown_positioning_img" width="433">

<!-- zh-row -->

### Technical dropdown adjustments with an Expand tab

Although this adjustment cannot currently be configured in Figma, it can be implemented technically to harmonise the horizontal padding of an Expand tab with that of its associated dropdown.

**`Without adjustment`** Do not adjust the dropdown's horizontal padding to match the Expand tab in the following situations:  
• When Distribution = Justified, as the horizontal padding varies depending on the number of tabs and the available screen width.  
• When Distribution = Start aligned and the horizontal padding is set to 0px.  
In these configurations, the dropdown should retain its default horizontal padding.

**`With adjustment`** When Distribution = Start aligned and the horizontal padding is greater than 0px and specifically between 12px (minimum) and 20px (maximum), it is recommended to adjust the dropdown's horizontal padding to match that of the Expand tab.  
This ensures that the labels of the dropdown options are vertically aligned with the label of the Expand tab, creating a more consistent visual alignment.

<img src="images/contained-tabs@technical_dropdown_adjustments_img.png" alt="contained-tabs@technical_dropdown_adjustments_img" width="433">

## Divider (+Additional Full width option)

When Grid margin = True, an additional Full width option becomes available to define the divider's horizontal alignment:

<!-- zh-row -->

**`True`** The divider spans the entire width of the frame, starting from the left edge of the screen and extending into the grid margins.

**`False`** The divider starts at the same position as the first tab, aligned with the left grid margin.

When Grid margin = False, the Full width option is not available. The divider automatically follows the width and alignment of the Tabs component.

<img src="images/contained-tabs@divider_img.png" alt="contained-tabs@divider_img" width="433">

## Sticky

⚠️ **The Sticky property is only available when Grid margin = True**

The Sticky property controls the appearance of the Tabs component when it remains fixed at the top of the viewport while the user scrolls through the page. It adds additional internal spacing above or below  the tabs (depending on the brand theme), a background overlay and a drop shadow to ensure sufficient visual separation from the content scrolling underneath.

<!-- zh-row -->

**`False`** Does not apply a background overlay or a drop shadow to the Tabs component. The component retains its default appearance, without additional visual separation from the surrounding content.

**`True`** Applies a background overlay and a drop shadow to the Tabs component. These visual treatments help maintain the readability of the tabs and distinguish them from the underlying content when the page is scrolled.  
This configuration is intended for sticky Tabs components that remain visible while users navigate through a page.

### 🎬 Transition and animation
When the Tabs component switches between its default and sticky states, the visual transition should remain subtle and consistent.  
• **Default → Sticky**  
The background overlay and drop shadow appear simultaneously.  
Both properties transition progressively from transparent to their defined appearance.  
Duration: 200 ms.  
Easing: Ease Out.  
Delay: 0 ms.  
• **Sticky → Default**  
The background overlay and drop shadow progressively disappear.  
Duration: 200 ms.  
Easing: Ease In.  
Delay: 0 ms.

<img src="images/contained-tabs@sticky_background_img.png" alt="contained-tabs@sticky_background_img" width="433">

<!-- zh-row -->

### Expand tabs in sticky contexts

• Expand tabs may be used within a Sticky background (overlay), provided that the dropdown remains fully visible, properly positioned and accessible throughout the interaction.  
• Ensure that the dropdown appears above the underlying content and does not get clipped by the sticky container. Its opening must not interfere with the scrolling or interaction of the associated content.  
• Pay particular attention to dropdown positioning, layering and dismissal behaviour to ensure a consistent and predictable user experience.

<img src="images/contained-tabs@expand_tabs_in_sticky_contexts_img.png" alt="contained-tabs@expand_tabs_in_sticky_contexts_img" width="433">

### Design vs technical Implementation

When Sticky=True, the component includes three inseparable visual properties:  
• Top or bottom padding: Additional internal spacing above or below the tabs.  
• Background overlay: An opaque background that appears when the component becomes sticky.  
• Drop shadow: A shadow that appears when the component becomes sticky.

In Figma, all three properties are displayed together when Sticky=True.  
In production, the additional top or bottom padding is present from the initial rendering, whether the component is displayed within the page content or becomes sticky. The background overlay and drop shadow only appear when the component transitions into its sticky position. This implementation ensures a consistent component height throughout the scrolling experience and prevents unexpected layout shifts.

> ℹ️ Note: As the additional padding is applied from the initial rendering in production, the component may have a different height in its non-sticky position compared to its representation in Figma.

## ⚠️ Sticky navigation model

Sticky Tabs remain fixed at the top of the viewport while users scroll through the associated content. They provide persistent access to navigation options and help users maintain their position within an interface.  
Sticky Tabs can be used in two different contexts, depending on the navigation model.

<!-- zh-row -->

### Navigation between views or content
Sticky Tabs can be used to switch between different views or content panels within the same page or application context. In this configuration:  
  • Selecting a tab displays its associated content without necessarily scrolling to a specific position within the page.  
  • The selected state is controlled by the user's interaction with the Tabs component.  
  • The selected tab remains active while users scroll vertically through its associated content.  
  • The sticky navigation remains visible to provide persistent access to the other views.

&nbsp;

### In-page section navigation (Anchor navigation)
Sticky Tabs can also be used as an in-page navigation system to provide direct access to different sections of a vertically scrollable page. In this configuration:  
  • Each tab is associated with a specific section of the page through an anchor.  
  • Selecting a tab triggers a vertical scroll towards its associated section.  
  • The selected state is automatically updated as users scroll through the page, reflecting the section currently being viewed (scroll-spy behaviour).  
  • The sticky navigation remains visible throughout the scrolling experience, allowing users to navigate directly to other sections at any time.

<img src="images/contained-tabs@sticky_navigation_model_img.png" alt="contained-tabs@sticky_navigation_model_img" width="433">

> **ℹ️ Please note:**  
> • Use sticky Tabs when persistent access to navigation options provides meaningful value throughout the browsing experience.  
> • When using anchor navigation, ensure that each destination section remains clearly identifiable and is not hidden behind the sticky navigation after scrolling.  
> • Avoid using sticky Tabs when the page content is too short to justify persistent navigation.

## ⚠️ In-page anchor scrolling behaviour

When Sticky Tabs are used with an in-page anchor navigation system, the selected state must remain synchronized with the user's position within the page.  
This behaviour applies to both Default and Expand tabs, while taking into account their different interaction models.

<!-- zh-row -->

### Default tabs

#### Tab activation
• Selecting a Default tab triggers a smooth vertical scroll towards its associated section.  
• The selected state is immediately applied to the activated tab to provide instant interaction feedback.  
• During programmatic scrolling, the activated tab remains selected, even if other sections temporarily cross the scroll-spy activation threshold.  
• Once the destination section is reached, the scroll-spy system resumes its normal behaviour.  
• If the destination section is already visible at the expected position, no unnecessary scrolling animation should occur.

#### Vertical scrolling (scroll-spy)
• When users scroll vertically through the page, the selected state automatically updates to reflect the section currently being viewed.  
• A tab becomes selected when its associated section reaches the defined scroll-spy activation threshold, typically positioned just below the sticky navigation.  
• The previously selected tab is automatically deselected when another section becomes active.  
• This behaviour must work consistently in both downward and upward scrolling directions.  
• The selected tab must remain synchronized with the most relevant section, avoiding unnecessary or excessively frequent state changes.

#### Horizontal visibility
• If the Tabs component is horizontally scrollable, the newly selected tab must automatically become fully visible within the available scrolling area.  
• When a tab becomes selected through vertical scrolling, the horizontal tab list should scroll only when necessary to reveal it.  
• The horizontal scrolling animation should remain smooth and must not interfere with the user's vertical scrolling.

**🎬 Animated preview:**  
• Mobile vertical scrolling  
• Mobile horizontal scrolling  
• Desktop vertical and horizontal scrolling

<img src="images/contained-tabs@anchor_scrolling_behaviour_default_tabs_img.png" alt="contained-tabs@anchor_scrolling_behaviour_default_tabs_img" width="433">

<!-- zh-row -->

### Expand tabs

Expand tabs provide access to a dropdown containing multiple navigation options. They can be used to group related sections or provide access to subsections within a page.

#### Tab activation and dropdown interaction
• Activating an Expand tab opens its associated dropdown without immediately triggering vertical scrolling.  
• Selecting an option within the dropdown triggers a smooth vertical scroll towards the corresponding section.  
• The dropdown automatically closes once an option has been selected.  
• The selected navigation state is updated to reflect the destination section (with a dynamic label).  
• During programmatic scrolling, the selected state must remain associated with the activated destination, following the same behaviour as Default tabs.  
• Clicking outside the dropdown or activating another navigation option closes the currently open dropdown.

#### Vertical scrolling (scroll-spy)
• When users scroll vertically through the page, the Expand tab associated with the currently visible section becomes selected.  
• If the active section corresponds to one of the Expand tab's dropdown options, the Expand tab must reflect this active state (with a dynamic label).  
• The corresponding dropdown option must also be identified as the current section when the dropdown is subsequently opened.  
• The dropdown must remain closed during automatic scroll-spy updates. It must never open automatically as a result of vertical scrolling.  
• When users scroll into a section associated with another Default or Expand tab, the selected state must update accordingly.  
• The Expanded state and Selected state must remain independent: an Expand tab can be selected without its dropdown being open.

#### Dropdown positioning and visibility
• When an Expand tab is activated, its dropdown must remain properly positioned relative to the sticky navigation.  
• The dropdown must appear above the underlying content and must not be clipped by the sticky container.  
• Its position must remain stable and accessible throughout the interaction, including when the page is scrolled.  
• If the dropdown is open while the user initiates vertical scrolling, it should close to prevent interaction conflicts and maintain a predictable browsing experience.

**🎬 Animated preview:**  
• Mobile vertical scrolling  
• Mobile horizontal scrolling  
• Desktop vertical and horizontal scrolling

<img src="images/contained-tabs@anchor_scrolling_behaviour_expand_tabs_img.png" alt="contained-tabs@anchor_scrolling_behaviour_expand_tabs_img" width="433">

> **ℹ️ Please note:**  
> • Use smooth scrolling when users activate navigation options, while respecting the operating system's reduced-motion preferences.  
> • Ensure that the sticky navigation height is taken into account when calculating anchor destinations, so that section headings are not hidden behind the sticky container.  
> • Avoid triggering multiple competing scroll animations when users activate different navigation options in quick succession. The most recent navigation request should take precedence.  
> • Scroll-spy updates should be based on a consistent activation threshold to prevent rapid switching between selected tabs when users scroll around section boundaries.

## Combining different tabs within the same page

Different tab types can be combined within a page to support multiple levels of navigation. However, their combination must maintain a clear hierarchy between primary page navigation and secondary content navigation.

&nbsp;

### 1. Line tabs (Page navigation) + Contained tabs (Content navigation)

**Recommended**

Use Line tabs at the top of the page to navigate between main page sections or views. Contained tabs can then be used further down the page to switch between views within a specific content area.  
This combination clearly distinguishes page-level navigation from navigation within a defined content area.

&nbsp;

### 2. Line tabs (Primary navigation) + Line tabs (Secondary navigation)

**Recommended**

Two Line tabs components can be combined when multiple levels of navigation are required.  
• The first Line tabs component should use Bold labels (Strong label = True) to establish the primary navigation level.  
• The second Line tabs component should use Regular labels (Strong label = False) to establish a secondary navigation level within the selected page or section.  
The visual hierarchy must remain clear, ensuring that the two navigation levels are not perceived as equivalent.

&nbsp;

### 3. Line tabs (Page navigation) + Line tabs (Content navigation)

**Caution**

Line tabs can also be used for both page-level and content-level navigation when the secondary navigation belongs to the page structure rather than to a distinct, visually contained content area.  
In this case, the same typographic hierarchy should be applied:  
• Bold labels (Strong label = True) for primary page navigation.  
• Regular labels (Strong label = False) for secondary content navigation.

&nbsp;

### 4. Contained tabs + Contained tabs

**Not recommended**

Avoid combining two Contained tabs components within the same page. Their similar visual appearance can make it difficult to distinguish between navigation levels and may create competing visual containers.  
If multiple navigation levels are required, use Line tabs for the primary navigation and reserve Contained tabs for secondary content navigation.

&nbsp;

### 5. Contained tabs (Content navigation) + Line tabs (Page navigation)

**Not allowed**

Do not place Line tabs below Contained tabs within the same page.  
Primary page navigation must always remain at the top of the page, before any secondary content navigation. A Line tabs component must never appear as a lower-level navigation following a Contained tabs component.

> **ℹ️ Please note:**  
> • Primary page navigation must always precede secondary content navigation.  
> • Use typography (Strong label = True/False) to reinforce the hierarchy when combining multiple Line tabs components.  
> • Avoid combining multiple navigation components with the same visual hierarchy when they serve different navigation levels.  
> • Choose the tab type according to its navigation purpose, not solely according to its visual appearance.

## Multiline and responsiveness

<!-- zh-row -->

### Multiline and responsive distribution behaviour
Tab labels must always remain on a single line. Multiline labels are not recommended.

&nbsp;

### Max-width vs full-width
This component doesn’t have a default max-width, it’s width depends on the grid’s margin property.  
The Grid margin property defines how the Tabs component aligns with the page grid and its surrounding container. It determines whether the component must span the full width of the frame or can be positioned within a more restricted layout.  
  • When Grid margin = True, the component must span the full width of the frame (edge to edge).  
  • When Grid margin = False, the component is no longer required to span the full width of the frame. It can be freely positioned within a frame or a restricted-width container, independently of the page grid margins.

&nbsp;

### User zoom in/out
The behavior of the text during user zoom in/out must follow a fundamental principle: the text must remain readable, accessible, and must never break the structure or lose information.  
  • The text must always scale proportionally with user zoom. Text resizing must never be blocked.  
  • Zooming must never cause text to be truncated or hidden. The component must expand vertically to allow line wrapping.  
  • The component’s height and width must be flexible, never fixed, in order to automatically adapt its dimensions according to the level of zoom.  
  • In order to preserve the minimum interactive area during user zoom out, each nested tab component have a min-width and a min-height of 48px.  
  • Even though some elements that make up the component may have a max-height or a max-width, technically, during user zoom in, these limitations are not fixed but must be scalable in order to adapt to the user’s zoom level.  
  • As the chevron icon (Expand tab) is functional, it must follow the same rules as text.  
  • Even if the current indicator is functional, it is wide enough not to be affected by user zoom; it remain fixed in size.  
  • As the divider is not functional, user zoom in/out doesn’t affect it’s size; it remain fixed in size (decorative use).  
  • In its “Text + asset” variant, user zoom in/out doesn’t affect the size of the assets; they remain fixed in size (decorative use).  
  • As the text is missing, in its “Asset only” variant, the asset follow the same rules as the text.  
  • The behaviours of the Navigation button (scroll controls), Badge, Badge count and Tag components during user zoom are available in the corresponding documentation.

<img src="images/contained-tabs@multiline_and_responsiveness_img.png" alt="contained-tabs@multiline_and_responsiveness_img" width="433">

> **ℹ️ Note 1:**  
> The Justified distribution should adapt when the available width is insufficient (labels too long or user zoom) to display all tab labels on a single line (rather than relying on a specific browser zoom level):  
>   • Whenever possible, the distribution should automatically switch to Start aligned (expected behavior on iOS)  
>   • If switching to Start aligned is technically not possible, the Justified distribution should be retained, with horizontal scrolling enabled to ensure all tabs remain accessible (expected behavior on web).  
>   • On Android, labels that are too long, or when the user has enabled text zoom, wrap onto multiple lines when necessary. (this is not a design recommendation, but rather an native constraint imposed by the OS)/

> **ℹ️ Note 2:**  
> When using Distribution = Justified, a tab containing a label that exceeds its available container width automatically expands to accommodate the text.  
> As a result, the width of that specific tab may become larger than the width of the other visible tabs within the same Tabs component, breaking the otherwise equal-width distribution.  
> Important: This behaviour is supported by the technical implementations but is not currently configurable or represented in the Figma component.

## Tab type

The Tabs component supports two types of tabs:

<!-- zh-row -->

**`Default`** A standard tab used to navigate between related views or sections.

**`Expand`** A tab that opens a dropdown menu containing additional options.  
Use the Expand type when several related options need to be grouped under a single entry. Ensure that the dropdown options remain logically related to the overall navigation context and that the combination of tab types remains clear and consistent for users.  
Expand tabs have no Description option.

Both tab types can be combined within the same Tabs component, allowing standard navigation tabs and dropdown-based options to coexist within a single navigation structure.

In a dashboard, a user may navigate between different sections using Default tabs, such as Overview, Activity and Reports. An Expand tab labelled More can provide access to additional sections or less frequently used options, such as Settings, History or Exports, without overcrowding the navigation bar.

### ⚠️ Expand tab vs horizontal scrolling
• Avoid combining Expand tabs with horizontal scrolling solely to manage tab overflow.  
• Horizontal scrolling should remain the preferred solution for accessing tabs that exceed the available width.  
• It is not recommended but, Expand tabs may coexist with horizontal scrolling when they provide access to a distinct set of related sub-sections, rather than simply hiding additional tabs.  
• Ensure that both navigation mechanisms remain clearly distinguishable and that the Expand tab is fully visible when interacting with its dropdown.

<img src="images/contained-tabs@tab_type_img.png" alt="contained-tabs@tab_type_img" width="433">

## Selected

<!-- zh-row -->

### Tab type: Default

The Selected property indicates whether a tab is currently active, visually distinguishing it from the other tabs and identifying the content or view currently displayed.

**`True`** Indicates that the tab is currently active and its associated content is displayed. The tab uses its selected visual appearance to communicate its active status. Only one tab is selected at a time.

**`False`** Indicates that the tab is not currently active. Its associated content is not displayed, and the tab retains its default appearance.

<img src="images/contained-tabs@selected_default_img.png" alt="contained-tabs@selected_default_img" width="433">

> **ℹ️ Selection behaviour:**  
> A tab can only be deselected when another tab is selected in its place. However, having a tab selected by default is not mandatory and depends on the navigation context:  
> • No default selection: Appropriate when the Tabs component is used for general navigation, such as in a page header, where no specific section needs to be active initially.  
> • Default selection required: Appropriate when the Tabs component controls the content displayed within a vertically scrollable page, such as a page using an anchor (scroll-spy) navigation system. In this context, a tab must always reflect the currently visible content section.

> **ℹ️ Partially hidden selected tab:**  
> When a user selects a tab that is partially hidden behind a scroll control, the tab list automatically scrolls to bring the selected tab fully into view.

<!-- zh-row -->

### Tab type: Expand

The Selected property indicates whether an Expand tab contains the currently active option. It allows the parent tab to visually communicate that one of its dropdown options is currently selected, even when the dropdown is closed.

**`True`** Indicates that one of the options within the dropdown is currently active. The parent tab adopts its selected visual appearance to reflect the active state of its associated option.  
When a user selects an option from the dropdown, the parent tab remains selected, even after the dropdown closes.

**`False`** Indicates that none of the options within the dropdown is currently active. The parent tab retains its default visual appearance, regardless of whether the dropdown is open or closed.

<img src="images/contained-tabs@selected_expand_img.png" alt="contained-tabs@selected_expand_img" width="433">

> **ℹ️ Partially hidden selected tab:**  
> When a user selects a tab that is partially hidden behind a scroll control, the tab list automatically scrolls to bring the selected tab fully into view.

<!-- zh-row -->

### ⚠️ Specific expand label behavior

The parent tab expand label can follow two different behaviours, depending on the intended navigation experience:

**`Dynamic label:`** The parent tab label updates to reflect the label of the selected dropdown option. Its width may increase or decrease depending on the length of the selected option. This approach is recommended when users need to identify their current selection directly from the navigation bar.

**`Static label:`** The parent tab label remains unchanged, regardless of the selected dropdown option. Its width therefore remains stable. This approach is recommended when the parent tab represents a broader category or section, rather than the selected option itself.

Both label behaviours are valid and should be chosen according to the navigation context.  
When using a Dynamic label, ensure that changes in label length do not cause excessive layout shifts or disrupt the surrounding tabs.  
When using a Static label, the parent tab must retain its Selected visual state to indicate that one of its dropdown options is active.  
In both cases, the currently active option must remain visually identifiable within the dropdown when it is opened.  
Regardless of the label behaviour, the currently selected dropdown item must always be visually identifiable when the dropdown is open. This is mandatory, in addition to the Selected state of the parent tab.

<img src="images/contained-tabs@specific_expand_label_behavior_dynamic_img.png" alt="contained-tabs@specific_expand_label_behavior_dynamic_img" width="433">

<img src="images/contained-tabs@specific_expand_label_behavior_static_img.png" alt="contained-tabs@specific_expand_label_behavior_static_img" width="433">

<!-- zh-row -->

> ### ℹ️ Horizontal scrolling behaviour with Dynamic labels
>
> When a Dynamic label changes, the overall width of the Tabs component may increase or decrease. If the combined width of all tabs exceeds the available space, horizontal scrolling must be enabled automatically, even if the component did not initially require scrolling. The scroll controls must adapt accordingly to allow users to access all tabs.
>
> Justified distribution configuration must not be used when at least one Expand tab uses a Dynamic label. Since Justified distribution does not support horizontal scrolling, changes in label length could cause the tabs to exceed the available width or compromise the layout. Use the Start aligned distribution instead.

<img src="images/contained-tabs@horizontal_scrolling_dynamic_labels_img.png" alt="contained-tabs@horizontal_scrolling_dynamic_labels_img" width="433">

## Expanded (Expand tab only)

The Expanded property controls the visibility of the dropdown associated with an Expand tab.

<!-- zh-row -->

**`True`** Displays the dropdown menu, revealing the additional options available within the Expand tab. The tab should update its visual affordance to show that the dropdown is open (with an upward chevron) and that it can be collapsed again. The dropdown remains open until the user selects an option, clicks outside the menu or triggers another action that closes it.

**`False`** Hides the dropdown menu while keeping the Expand tab visible within the Tabs component. The tab should visually suggest that more information is available (with a downward chevron). Users can open the dropdown by interacting with the parent tab.

&nbsp;

### ⚠️ Expand tab vs horizontal scrolling
• Avoid combining Expand tabs with horizontal scrolling solely to manage tab overflow.  
• Horizontal scrolling should remain the preferred solution for accessing tabs that exceed the available width.  
• It is not recommended but, Expand tabs may coexist with horizontal scrolling when they provide access to a distinct set of related sub-sections, rather than simply hiding additional tabs.  
• Ensure that both navigation mechanisms remain clearly distinguishable and that the Expand tab is fully visible when interacting with its dropdown.

<img src="images/contained-tabs@expanded_img.png" alt="contained-tabs@expanded_img" width="433">

> ### ℹ️ Dropdown opening and closing behaviour
> The Expand tab dropdown must be triggered by an explicit user action (click or press), rather than automatically opening on hover.  
> The dropdown must also support keyboard interactions, including Enter / Space to open or close it and Escape to dismiss it and restore focus to the Expand tab.  
> Only one Expand tab dropdown should be open at a time within the same Tabs component.  
> Selecting an option from the dropdown closes it automatically.  
> Clicking outside the dropdown or activating another Expand tab closes the currently open dropdown.  
> The Expanded state is independent of the Selected state: opening a dropdown does not automatically make its parent tab selected.  
> The dropdown must remain visually associated with its parent tab and correctly positioned, including when the Tabs component supports horizontal scrolling.

## Label strong

The Label strong variant controls the typographic emphasis of each tab label, allowing designers to establish a visual hierarchy between primary and secondary navigation levels.

<!-- zh-row -->

**`True (default)`** The tab label is displayed in bold. This is the recommended setting for primary tabs, helping establish a stronger visual hierarchy and reinforce their importance.

**`False`** The tab label is displayed in regular. This is recommended for secondary tabs, typically used to establish a subordinate navigation level in relation to primary tabs.

### ⚠️ Consistency within a Tabs component
It is strongly recommended to maintain a consistent label weight across tabs within the same Tabs component.  
• Avoid mixing bold (Label strong=True) and regular (Label strong=False) labels, particularly when all tabs are expected to have the same level of importance. Introducing regular labels among predominantly bold labels can weaken visual consistency and hierarchy.  
• Conversely, mixing bold labels within a Tabs component where labels are predominantly regular is more acceptable. This can be used sparingly to highlight a specific tab and draw attention to it, provided the visual distinction serves a clear purpose.

<img src="images/contained-tabs@label_strong_img.png" alt="contained-tabs@label_strong_img" width="433">

<img src="images/contained-tabs@label_strong_consistency_img.png" alt="contained-tabs@label_strong_consistency_img" width="433">

## Description

The Description variant controls whether an additional descriptive text is displayed below the tab label, providing further context about the associated content.

<!-- zh-row -->

**`True`** A secondary descriptive text is displayed below the tab label, complementing the main label with additional information.

**`False`** No secondary descriptive text is displayed. Only the main tab label is visible.

### ⚠️ Consistency within a Tabs component
Mixing tabs with and without descriptive text within the same Tabs component is not allowed.  
All tabs must follow the same configuration to ensure visual consistency, balanced spacing and overall harmony across the component. Mixing different tab structures can create visual imbalance and disrupt the alignment and readability of the navigation.

<img src="images/contained-tabs@description_img.png" alt="contained-tabs@description_img" width="433">

## Indicators / Badges

⚠️ **The available variant depends on the tab's layout:**  
• Indicators: Available for “Text only” and “Text + Leading asset” layouts. Allows displaying either a Tag or a Badge.  
• Badge: Available for “Asset only” and “Text + Top asset” layouts. Allows displaying a Badge only.

The Indicators and Badge variants control the display of an additional visual indicator within a tab. Depending on the tab layout, the indicator can take the form of a tag or a badge, providing supplementary information. Use a Tag to communicate a short textual status or category (New, Beta), and a Badge to communicate a notification or numerical value.

<!-- zh-row -->

**`False (Default)`** No tag or badge is displayed.

**`True`** Displays a tag or badge, depending on the selected indicator type and tab layout.

<img src="images/contained-tabs@indicators_badges_img.png" alt="contained-tabs@indicators_badges_img" width="433">

> **ℹ️ Please note:**  
> Badge or Badge count can be used in this component:  
> • Badge must be used in “Xsmall” size.  
> • Badge count must be used in “Medium” size.

<!-- zh-row -->

### Badge: Usage and behaviour

A Badge can serve different purposes depending on the context and the information it conveys. Its behaviour must be defined according to its intended use case, particularly regarding whether its value should persist after the user opens the associated tab.

#### Notification: Disappears when the tab is opened
The badge indicates new or unread information. It disappears once the user opens the associated tab, as the notification is considered acknowledged or viewed.

#### Notification: Remains visible when the tab is opened
The badge indicates a notification or event that requires attention but is not automatically acknowledged by simply opening the associated tab. It remains visible until the underlying notification is explicitly handled or resolved.  
Example use case: A project management application displays a badge on the Tasks tab to indicate pending tasks requiring action. Opening the tab does not resolve these tasks, so the badge remains visible until the relevant tasks are completed.

#### Result counter: Remains visible and reflects the number of results
The badge displays the number of items or results associated with a specific tab. Unlike a notification, it is not intended to indicate unread or pending information, but rather to communicate the quantity of content available within that tab.

#### Numerical value and display limit
When a Badge displays a numerical value, two display approaches are possible depending on the importance of communicating the exact value.  
• **No display limit**  
The Badge displays the full numerical value, regardless of its size.  
Recommended when communicating the exact number is important to the user's understanding or decision-making.  
• **Limited display**  
The Badge displays the exact value up to 99. For values greater than 99, it displays 99+.  
Recommended when the exact number is not essential and the Badge primarily serves as a visual indicator of quantity or activity.  
Helps maintain a compact and consistent Badge size, preventing large numerical values from disrupting the Tabs layout.

**⚠️ The display limit must be consistent across all tabs within the same Tabs component.**

<img src="images/contained-tabs@badge_usage_and_behaviour_img.png" alt="contained-tabs@badge_usage_and_behaviour_img" width="433">

## Asset type

For the three layouts that include an asset (Text + Leading asset, Text + Top asset and Asset only), three asset types are available:

<!-- zh-row -->

**`Icon`** Displays a vector icon using a predefined, fixed size.

**`Image`** Displays a bitmap (jpeg, png) image using a predefined, fixed size. An additional Rounded corner option controls whether the image corners are rounded (True) or square (False).

**`Slot`** Provides a flexible content area allowing designers to insert their own asset and freely define its size.

<img src="images/contained-tabs@asset_type_img.png" alt="contained-tabs@asset_type_img" width="433">

> ### ⚠️ Consistency between vector and bitmap assets
> It is strongly recommended to avoid mixing vector assets (Icon) and bitmap assets (Image) within the same Tabs component.  
> Combining different asset rendering types can create visual inconsistencies in terms of proportions, rendering quality and overall appearance. Prefer using a consistent asset type across all tabs within the same component.

> ### ⚠️ Consistent asset sizing when using Slot
> When the Slot asset type is used, all slots within the same Tabs component must use the same dimensions.  
> Although Slot allows flexibility in defining asset sizes, maintaining consistent dimensions is mandatory to ensure visual alignment, balanced spacing and overall harmony across the tabs.

# Specs

## Layout and spacing

### Layout: Text only, State: Enabled

<img src="images/contained-tabs@spec_layout_spacing_layout_text_only_state_enabled_01.png" alt="contained-tabs@spec_layout_spacing_layout_text_only_state_enabled_01" width="864">

<img src="images/contained-tabs@spec_layout_spacing_layout_text_only_state_enabled_02.png" alt="contained-tabs@spec_layout_spacing_layout_text_only_state_enabled_02" width="864">

<img src="images/contained-tabs@spec_layout_spacing_layout_text_only_state_enabled_03.png" alt="contained-tabs@spec_layout_spacing_layout_text_only_state_enabled_03" width="864">

### Distribution: Start aligned

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_01.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_01" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_02.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_02" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_03.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_03" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_04.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_04" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_05.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_05" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_06.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_06" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_07.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_07" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_08.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_08" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_09.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_09" width="864">

<img src="images/contained-tabs@spec_layout_spacing_distribution_start_aligned_10.png" alt="contained-tabs@spec_layout_spacing_distribution_start_aligned_10" width="864">

### Grid margin: False

<img src="images/contained-tabs@spec_layout_spacing_grid_margin_false_01.png" alt="contained-tabs@spec_layout_spacing_grid_margin_false_01" width="864">

<img src="images/contained-tabs@spec_layout_spacing_grid_margin_false_02.png" alt="contained-tabs@spec_layout_spacing_grid_margin_false_02" width="864">

### Sticky: True

<img src="images/contained-tabs@spec_layout_spacing_sticky_true_01.png" alt="contained-tabs@spec_layout_spacing_sticky_true_01" width="864">

## States

<!-- zh-row -->

**`Enabled`** The default state of a tab when it is available for interaction and has not yet been interacted with.

<img src="images/contained-tabs@states_enabled_img.png" alt="contained-tabs@states_enabled_img" width="433">

<!-- zh-row -->

**`Hover`** When a user places a pointing device over a tab, but has not yet taken action on it.

<img src="images/contained-tabs@states_hover_img.png" alt="contained-tabs@states_hover_img" width="433">

<!-- zh-row -->

**`Focus`** When a user navigates to a tab using a keyboard or voice command, but has not yet taken action on it. Mirrors the Hover state but includes an additional focus indicator.

<img src="images/contained-tabs@states_focus_img.png" alt="contained-tabs@states_focus_img" width="433">

<!-- zh-row -->

**`Pressed`** An intermediate state that provides visual feedback when a user presses or clicks a tab to trigger navigation or display its associated content.

<img src="images/contained-tabs@states_pressed_img.png" alt="contained-tabs@states_pressed_img" width="433">

<!-- zh-row -->

**`Disabled`** Indicates that a tab is unavailable for interaction. Users cannot activate it or access its associated content through this tab.

<img src="images/contained-tabs@states_disabled_img.png" alt="contained-tabs@states_disabled_img" width="433">

# Accessibility

## Motion & Animation accessibility rules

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

> ℹ️ The reduced motion preference can be configured by the user at the operating system level and is available to websites through the CSS prefers-reduced-motion media feature.

&nbsp;

### Concrete application to the Tabs

#### Pause, Stop, Hide
The Tabs component does not normally contain automatically moving, blinking, scrolling or updating content. Its animations are triggered by user interactions (e.g. selecting a tab, opening an Expand tab dropdown or navigating horizontally through the tabs).

Therefore, the Pause, Stop, Hide criterion generally does not apply to the Tabs component.

#### Reduced Motion
All non-essential motion-based animations within the Tabs component should be disabled, reduced or replaced when the user has enabled Reduced Motion.

This includes, but is not limited to:  
  • Tab selection transitions: remove animated transitions when switching between tabs (animated indicator movement).  
  • Horizontal scrolling: avoid animated automatic scrolling when revealing a selected or activated tab hidden behind a scroll control. Prefer an immediate position adjustment.  
  • Expand tab dropdown: avoid animated opening and closing transitions. Display or hide the dropdown without motion.  
  • Sticky behaviour: avoid animated transitions when switching between the standard and sticky Tabs appearances.

The functional behaviour of the component must remain unchanged. Users must still be able to navigate between tabs, access dropdown options and reveal hidden tabs, even when motion animations are disabled.

Reduced Motion does not necessarily mean removing all visual feedback. Non-motion-based state changes (e.g. colour, background, opacity or border changes) can still be used to communicate interaction and selection states, provided they remain accessible.

## Behaviour and accessibility

### Tabs pattern → Accessibility resources

The Tabs component must provide clear and accessible navigation between related views or content sections, while communicating the currently selected tab and its associated content. It must remain operable across input methods (keyboard, pointer and touch) and compatible with assistive technologies.  
Following these guidelines ensures a consistent navigation experience and supports compliance with WCAG accessibility standards.

&nbsp;

### Semantics and Structure
Tabs must be implemented using the appropriate semantic structure and ARIA roles to communicate their purpose and relationships to assistive technologies.  
• Use the WAI-ARIA Tabs pattern when implementing tabs that switch between associated content panels within the same context.  
• The tab list must use role="tablist".  
• Each tab must use role="tab".  
• Each associated content panel must use role="tabpanel".  
• Establish an explicit relationship between each tab and its associated panel using aria-controls and aria-labelledby.  
• Use aria-orientation to communicate the orientation of the tab list when necessary (horizontal or vertical).

Important: A Tabs component must not be confused with a navigation menu. If selecting a tab navigates to a different page or URL rather than switching between associated panels, use semantic links (<a>) instead of the ARIA Tabs pattern.

&nbsp;

### Accessible names and labels
Every tab must provide a clear and descriptive accessible name that identifies the content or destination it represents.  
• Text only / Text + Leading asset / Text + Top asset → The visible text label must provide the accessible name of the tab.  
• Asset only → Always provide an accessible name using aria-label or visually hidden text (e.g. .sr-only).  
• Decorative assets must be hidden from assistive technologies (e.g. aria-hidden="true") to avoid unnecessary announcements.  
• Avoid relying exclusively on icons, images, tags or badges to communicate the purpose of a tab.

Important: Additional descriptive text, badges and indicators should only be included in the accessible name when they provide essential information that cannot otherwise be communicated. Avoid unnecessarily long or repetitive announcements.

&nbsp;

### Selected state and screen reader compatibility
The Tabs component must clearly communicate which tab is currently selected.  
• Use aria-selected="true" for the active tab.  
• Use aria-selected="false" for inactive tabs.  
• Only one tab within a standard single-selection Tabs component can be selected at a time.  
• The selected tab must be visually distinguishable from inactive tabs, without relying exclusively on colour.  
• Ensure that the associated content panel is correctly identified and that its relationship with the selected tab is maintained.

When a tab is selected, screen readers must be able to identify both its label and its selected state.

&nbsp;

### Keyboard navigation
The Tabs component must be fully operable using a keyboard, following the WAI-ARIA Tabs interaction pattern.  
For a horizontal Tabs component:  
• Tab → Moves focus into the tab list, targeting the currently selected tab (or the first tab if none is selected).  
• Left Arrow / Right Arrow → Moves focus between tabs.  
• Home → Moves focus to the first tab.  
• End → Moves focus to the last tab.  
• Enter / Space → Activates the focused tab when using manual activation.  
For a vertical Tabs component:  
• Up Arrow / Down Arrow → Moves focus between tabs.  
• Home / End → Moves focus to the first / last tab.  
• Enter / Space → Activates the focused tab when using manual activation.

**Important considerations:**  
• Use a roving tabindex strategy: only the active tab in the keyboard navigation sequence should be reachable through the regular Tab key.  
• The focus order must follow the visual order of the tabs.  
• Disabled tabs must not be activated or selected.  
• Keyboard navigation must respect the direction of the layout, including right-to-left (RTL) languages.

&nbsp;

### Automatic vs. Manual activation
Two activation behaviours are possible:  
• Automatic activation (recommended) → Selecting a tab automatically activates it as soon as it receives focus. This is recommended when associated content panels are available without noticeable latency.  
• Manual activation → Moving focus between tabs does not automatically change the selected tab. The user must press Enter or Space to activate it. This is recommended when activating a tab involves noticeable loading time or a significant content update.

Avoid automatic activation when it creates delays or disrupts keyboard navigation.

&nbsp;

### Visible focus
Every interactive tab must provide a clearly visible focus indicator when navigated using a keyboard.  
• The focus state must be visually distinguishable from the selected state.  
• Never rely exclusively on the selected indicator (e.g. underline or background) to communicate keyboard focus.  
• Never remove the native browser focus indicator without providing an accessible alternative.  
• Ensure that focus indicators have sufficient contrast against their surrounding backgrounds.  
• When Tabs are displayed in a scrollable container, automatically reveal the focused tab if it is partially or completely hidden.

Important: Focus and selection are two different concepts. A tab can receive keyboard focus without necessarily becoming selected, particularly when using manual activation.

&nbsp;

### Expand tab accessibility
When an Expand tab is used to display a dropdown, its interaction must remain accessible to pointer, touch and keyboard users.  
• The dropdown must open through an explicit user action (click, press, Enter or Space), never through Hover alone.  
• Provide an appropriate accessible name and communicate the expanded state using aria-expanded="true" or aria-expanded="false".  
• Associate the Expand tab with its dropdown using the appropriate ARIA relationship (e.g. aria-controls).  
• Pressing Escape must close the dropdown and restore focus to the Expand tab.  
• Users must be able to navigate and select dropdown options using the keyboard.  
• Clicking outside the dropdown must close it without unexpectedly changing the selected tab.  
• Ensure that the dropdown does not obscure the focused element or prevent access to other essential interface elements.

Important: The semantic pattern must reflect the actual dropdown content. A dropdown containing navigation links or menu actions may require a menu button pattern rather than a conventional tab pattern. Avoid mixing ARIA interaction patterns without a clear semantic distinction.

&nbsp;

### Scrollable tabs and navigation controls
When the number of tabs exceeds the available horizontal space, users must be able to access all tabs, including those initially hidden outside the visible area.  
• Accessible names → Previous and Next scroll controls must have descriptive accessible names (e.g. Previous tabs and Next tabs).  
• Pointer interaction → Scroll controls are intended for pointer-based interaction (mouse click) and must not introduce additional keyboard navigation stops.  
• Assistive technologies → Previous and Next scroll controls should not be exposed to assistive technologies or announced by screen readers, to avoid unnecessarily complicating the navigation experience.  
• Keyboard navigation → Users must be able to navigate directly between tabs using the appropriate keyboard commands (e.g. Left / Right Arrow for horizontal Tabs), including tabs initially hidden outside the visible area.  
• Touch navigation → Users must be able to scroll through the tab list using touch gestures, including swipe gestures with screen readers such as VoiceOver and TalkBack.  
• Automatic visibility → When a tab receives focus or becomes selected, automatically scroll the tab list to reveal it if necessary.  
• Scroll availability → The availability of scroll controls must be communicated visually when reaching the beginning or end of the scrollable area (e.g. using a disabled state).  
• Visual accessibility → Ensure that scroll controls do not permanently obscure tab labels or interactive elements.

Important: Automatic horizontal scrolling must not prevent users from understanding their current position or navigating through the tab list.

&nbsp;

### Sticky behaviour and focus visibility
When the Tabs component uses a sticky configuration, additional precautions are necessary to ensure that navigation remains accessible while scrolling vertically through the associated content.  
• The sticky Tabs component must not obscure focused elements or essential content.  
• When navigating to an associated content panel, ensure that its heading or first interactive element is not hidden behind the sticky Tabs component.  
• Apply an appropriate scroll offset (e.g. scroll-margin-top) when programmatically scrolling to content sections.  
• Ensure that the sticky transition does not cause unexpected layout shifts or loss of focus.

Important: Sticky positioning must never interfere with keyboard navigation or prevent users from accessing the content associated with the selected tab.

&nbsp;

### Badges, indicators and descriptive information
Badges, tags and descriptive text must provide meaningful information without creating unnecessary or repetitive announcements for screen reader users.  
• Badges → When displaying a numerical value, provide an accessible description of its meaning (e.g. 12 unread messages, rather than simply 12).  
• Notifications → If a badge represents unread or pending information, communicate its meaning clearly. Do not rely exclusively on its visual presence or colour.  
• Tags → Ensure that status information (e.g. New, Beta) is available to assistive technologies when relevant.  
• Description → Ensure that secondary descriptive text is correctly associated with its tab and does not replace the main accessible name.  
• Label strong → The distinction between Bold and Regular typography must not be the only way of communicating the hierarchy or importance of a tab.

Avoid announcing redundant information when the badge or description is already included in the accessible name or associated content.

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
| Figma | [Contained tabs design](https://r.orange.fr/r/S-ouds-design-contained-tabs) | Early Access | 1.0.0 |
| OUDS Web (former Boosted) | Not available yet | To do | – |
| OUDS Android - Jetpack Compose | Not available yet | To do | – |
| OUDS iOS - Swift | Not available yet | To do | – |
| OUDS Flutter | Not available yet | To do | – |

## Design changelog

| Date | Number | Notes |
|------|--------|-------|
| Oct 27, 2026 | 1.0.0 | **Version 2.8 of the design tokens is required for the development of this update.**<ul><li>Component creation</ul> |

## Technical implementation versioning

| Number | Notes |
|---|---|
| 1.0.0 | **Full version 1.0 support**<ul><li>Add support of expand tabs</li></ul> |
| 0.5.0 | **Tabs scroll control**<ul><li>Add next and previous scroll controls</li></ul> |
| 0.4.0 | **Sticky tabs**<ul><li>Add sticky tab support</li></ul> |
| 0.3.0 | **Tabs with rich text labels**<ul><li>Add rich text for tab label support</li></ul> |
| 0.2.0 | **Tabs with start aligned distribution**<ul><li>Add start aligned without navigation controls</li></ul> |
| 0.1.0 | **Tabs with justified distribution**<ul><li>Distribution justified only</li><li>All layout options</li><li>All grid margins options</li><li>All divider options</li><li>Multiline responsiveness</li></ul> |

