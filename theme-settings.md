---
title: Theme settings
updated: 2026-11-30
---

# Theme settings

Settings that apply to your whole shop: logo, colors, fonts, product cards, search and more. Change one here and every page follows.
{: .lede}

- 18 groups
- Open them from the gear icon in the theme editor
- Applies to every page
{: .facts}

## Where to find them

1. In your Shopify admin, open *Online Store > Themes*.
2. Next to {{ site.theme_name }}, select *Edit theme*.
3. In the left bar of the editor, select the gear icon (*Theme settings*).
4. Select a group to open it. The groups are listed in the order below.
5. Select *Save* when you are done.

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/editor-theme-settings-desktop-light.webp' | relative_url }}" alt="The Theme settings panel in the editor, listing the groups from Announcement bar and Background down to Theme style, with Buttons between Brand and Cart" width="305" height="992" loading="lazy">
    <figcaption>The Theme settings panel and its groups</figcaption>
  </figure>
</div>

A section's own settings come first: when a section has its own **Color scheme** or **Transparent background** setting, the section wins over the theme setting. Theme settings are the shop-wide starting point.

| Group | What it controls |
| --- | --- |
| [Announcement bar](#announcement-bar) | The message strip above the header |
| [Background](#background) | A picture behind the whole page |
| [Blog cards](#blog-cards) | How blog posts look in lists |
| [Brand](#brand) | Logo and favicon |
| [Buttons](#buttons) | The shape of every button |
| [Cart](#cart) | Cart note, vendor name and empty-cart suggestions |
| [Colors](#colors) | Color schemes, input corners and light/dark mode |
| [Content containers](#content-containers) | Border, corners and shadow of panels |
| [Currency format](#currency-format) | Currency code and the country selector |
| [Filters](#filters) | Whether the page jumps back up after a filter is chosen |
| [More results](#more-results) | Numbered pages, a Load more button or endless scrolling on collection and search pages |
| [Footer](#footer) | The footer logo |
| [Header](#header) | Sticky header and the mega menu |
| [Layout](#layout) | Page width, side margin and space between sections |
| [Pre-order](#pre-order) | A Pre-order label and button for items that sell past zero stock, and an optional Ships on line |
| [Price display](#price-display) | Hiding prices from shoppers who are not signed in, and "Ask for price" for tagged products |
| [Product cards](#product-cards) | The card used wherever products are listed, and the sale badge |
| [Product page](#product-page) | Reviews and the sold out inquiry button |
| [Search](#search) | Search as you type, popular searches and search behavior |
| [Social media](#social-media) | Links shown in the footer |
| [Typography](#typography) | Heading and body fonts and sizes |

Two more parts of the theme are not groups here but are explained on this page: [Motion](#motion) (set per section) and [Languages](#languages).

## Announcement bar

One strip above the header, shown on every page. Every header style shows it except **Floating capsule**.

| Setting | What it changes |
| --- | --- |
| **Show the announcement bar** | Turns the strip on or off. |
| **Message** | The text in the strip. Basic formatting such as bold or italic is allowed. A link set to open in a new window gets a small arrow after it. |
| **Link** | Where the message goes when selected. The whole message becomes the link, so links and formatting inside the message are left out. |
| **Let visitors close it** | Adds a close button. A closed bar stays closed until you change the message. |
| **Background** | The strip's background color. Leave both colors empty to follow the header color scheme: its button colors, or its background color on **Nebula float**. |
| **Foreground** | The color of the words and the close button. |
{: .settings}

> *Keep it short.* One line of news, an offer or delivery information reads best, especially on a phone.

{% include looks.html folder="headers" file="announcement-bar" name="Announcement bar" looks="Standard" plain="true" about="a short message above the header with a close button." %}

## Background

A picture behind the whole page.

| Setting | What it changes |
| --- | --- |
| **Background picture** | The picture. It stays in place while the page scrolls and fills the screen, using the focal point you set on the picture. It shows behind transparent sections. Text keeps the page color scheme, so pick a picture the text reads clearly on. |
| **Make all sections transparent** | Lets the page background show through every section that does not set its own. |
{: .settings}

> *Transparent sections need a picture.* With **Make all sections transparent** on but no **Background picture**, sections simply show the page color. A section's own **Transparent background** setting makes just that one section transparent; it cannot turn off this theme-wide switch.

## Blog cards

How blog posts look in the **Blog posts** section, on the blog page and wherever a post card is shown.

| Setting | What it changes |
| --- | --- |
| **Alignment** | Left, center or right alignment of the words on each card. |
| **Color scheme** | The colors of a framed card. Only used when the card has a surface (see **Style**). |
| **Picture padding** | Space between the card's edge and its picture, from 0 to 20 px. Only used when the card has a surface. |
| **Style** | Options: **Standard** (picture and words straight on the page) or **Card** (a framed card in the color scheme you pick). |
{: .settings}

### Surface

| Setting | What it changes |
| --- | --- |
| **Border** | The card's outline thickness, from 0 to 8 px. Its color comes from the color scheme. |
| **Corner rounding** | How round the card's corners are, from 0 to 40 px. |
| **Shadow** | The card's shadow, from 0 to 100%. One slider sets how far it falls, how soft it is and how dark. Zero means no shadow. |
{: .settings}

> *The Blog page decides too.* The **Ring** and **Stack** looks of the blog page always draw framed cards. The **Wave** look follows **Style**.

## Brand

| Setting | What it changes |
| --- | --- |
| **Favicon** | The small icon in the browser tab (32 x 32 px recommended). It is also used as the home-screen icon when a shopper saves your store on a phone, and is cropped square, so start from a square image. |
| **Logo** | Shown in the header, and on the password page and the gift card page. Leave empty to show your store name as text instead. Any shape works. |
| **Logo width** | How wide the logo is, from 50 to 300 px. In a narrow header the logo shrinks to fit. |
{: .settings}

## Buttons

| Setting | What it changes |
| --- | --- |
| **Button corners** | The shape of every button in the theme. **Pill** is fully round, **Soft** follows **Input corner rounding** (4 px unless you changed it) and **Square** has sharp corners. Every button gets the same height (48 px, or 44 px inside a search or signup bar), the same side space and the same lettering: 15 px, semi-bold, no capitals. Default: **Soft**. A button that sits inside a rounded box (the footer email signup, the password page and the search on the page not found) takes that box's rounding instead, so it never pokes past the box's round ends. The presets start on their own style: Seloriq **Soft**, Oakwood **Square**, Mauve **Pill**. |
{: .settings}

> *A section can keep its own look.* Sections with buttons have a **Button shape** setting that starts on **Same as theme**. Choose **Original look** there to keep that section's own corner, height and lettering. Shopify's own checkout buttons (Shop Pay and the others) are never restyled.

## Cart

| Setting | What it changes |
| --- | --- |
| **Empty cart suggestions** | A collection whose first four products are suggested when the cart is empty. Leave empty to show nothing. |
| **Let shoppers add a note** | Shows a note box on the cart page for instructions with the order. |
| **Show vendor** | Shows the maker's name above each product name in the cart. |
{: .settings}

## Colors

Color schemes, the page's own colors, the roundness of typing boxes and the light and dark mode. The two explanations below cover how a scheme and the mode switch work.

### Color schemes

A scheme is stored in the list at the top of this group. Select a scheme there to edit its colors, or select *Add scheme* to make another.

| Setting | What it changes |
| --- | --- |
| **Page color scheme** | The colors of the page itself, and of every section that does not choose a scheme of its own. |
| **Input corner rounding** | Rounds the corners of every typing box: search, the email signup and the contact form, and, with the **Soft** button style, every button. From 0 to 10 px. |
{: .settings}

### Light and dark mode

Every section that uses a color scheme follows this, and so does every page that uses none. The two full-screen scroll sections, **Hero scroll** and **Scroll story**, keep their own dark stage on purpose. Dark colors are worked out from the light ones, so there is nothing else to fill in.

| Setting | What it changes |
| --- | --- |
| **Default mode** | Options: **Light**, **Dark** or **Follow the visitor's device**. The mode a visitor sees the first time. |
| **Show the mode switch** | Adds a switch so a visitor can choose. On computers it is an icon in the header; on phones and tablets it is a row inside the menu. A visitor's choice is remembered on their device and wins over **Default mode**, except in the theme editor. With the switch off, a saved choice is ignored and **Default mode** applies to everyone. |
{: .settings}

### How color schemes work

A color scheme is a small set of colors that a section can wear. Every section with a **Color scheme** setting lets you pick one, so one edit to a scheme repaints every section using it.

Each scheme has six colors, in three groups as the editor shows them.

#### Surface

| Color | Used for |
| --- | --- |
| **Background** | The section's background. |
| **Background gradient** | An optional gradient. It replaces the solid background when set. |
{: .settings}

#### Text and links

| Color | Used for |
| --- | --- |
| **Foreground** | Text, lines and the keyboard focus ring on buttons and selected options. |
| **Accent** | Links, icons, focus rings and active states such as badges, selected options and active dots. |
{: .settings}

#### Buttons

| Color | Used for |
| --- | --- |
| **Button** | The fill of main buttons. |
| **Button label color** | The words on main buttons. |
{: .settings}

You only choose these colors. Card fills, borders, dimmed text and shadows are worked out from them, so they follow any change you make.

- **Page color scheme** sets the colors of the page itself. Sections with no scheme of their own follow it.
- You can have up to 21 schemes.
- Use the same scheme on neighboring sections to make them read as one band, and a different one to set a section apart.
- Every highlight in the theme (badges, bars, active dots, selected options) uses the scheme's **Accent**. There is no separate accent setting on sections, so set your brand color once.

> *Check contrast.* Pick a **Foreground** that reads clearly on the **Background** and a **Button label color** that reads on the **Button**. The theme keeps the dark mode versions readable for you, but your light colors are your own.

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/modes-home-desktop-light.webp' | relative_url }}" alt="A home page band in light mode" width="1440" height="900" loading="lazy">
    <figcaption>Light mode</figcaption>
  </figure>
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/modes-home-desktop-dark.webp' | relative_url }}" alt="The same band in dark mode, built by the theme from the light colors" width="1440" height="900" loading="lazy">
    <figcaption>Dark mode</figcaption>
  </figure>
</div>

### How light and dark mode works

You set the light colors only. The theme builds the dark version of every scheme for you and keeps its text readable.

- A scheme with a light background turns dark: the dark background is made from your text color (a little lighter), and your background color becomes the text. Accent and button colors are lightened just enough to stay readable on the dark background.
- A scheme that is already dark stays dark and goes a touch deeper. A dark band on a light page is therefore still dark in dark mode.
- A gradient is dropped in dark mode and the solid color is used, because a gradient made for light colors can look like a stain on a dark page.
- Two light schemes that differ only slightly are kept a shade apart in dark mode, so they still look like two schemes.
- **Hero scroll** and **Scroll story** keep their own dark colors in both modes.
- The switch is a three-step icon: each press goes to Light, then Dark, then the visitor's own device setting.

A visitor's choice is stored on their device, so it follows them back to your store, but only while the mode switch is on. In the theme editor the stored choice is ignored: to preview dark mode while editing, set **Default mode** to **Dark**, then put it back if you want another default.

> *Refresh to see the dark version.* The editor cannot preview dark colors live. After you change a scheme, refresh the preview to see how its dark version turned out.

> *Pictures do not change.* Your photos, logo and videos look the same in both modes, so choose a logo that stays readable on both a light and a dark page.

## Content containers

The look of panels and framed pictures across the theme.

### Surface

| Setting | What it changes |
| --- | --- |
| **Border** | Outline thickness, from 0 to 8 px. The color comes from the color scheme. |
| **Corner rounding** | Roundness of panels and picture frames, from 0 to 40 px. It shapes the pictures in **Video**, **Slideshow**, **Image gallery** and **Logo list** as well as panels in the cart, contact form, email signup, FAQ and product page. |
| **Shadow** | A shadow under panels, from 0 to 100%. One slider sets how far it falls, how soft it is and how dark. Zero means no shadow. |
{: .settings}

## Currency format

For example, $1.00 USD rather than $1.00.

| Setting | What it changes |
| --- | --- |
| **Show the currency code** | Shows the code after prices: $1.00 USD. It applies everywhere an amount appears: product pages and cards (including the price per unit), the cart (lines, subtotal, discounts and savings), volume prices, the search suggestions, the price chip and price bands in the collection filters, and the gift card page. Useful when you sell in more than one currency. |
| **Show country/region selector** | Lets a shopper choose the country they buy from, which sets their currency. It appears only when your store sells to more than one country, set in *Settings > Markets* in your Shopify admin. A language selector appears by itself when your store offers more than one language. |
{: .settings}

## Filters

How the collection and search pages behave when a shopper changes a filter.

| Setting | What it changes |
| --- | --- |
| **Jump to the top of the results after a filter** | Off (the starting choice) keeps the page where it is when a shopper chooses, removes or clears a filter. On scrolls back up to the start of the results each time, so a shopper who chose a filter low on a long page sees the new products at once. Shoppers whose device asks for less motion get an instant jump instead of a glide. Changing the sort never jumps. |
{: .settings}

## More results

How the collection and search pages show the next products when a list is longer than one page.

| Setting | What it changes |
| --- | --- |
| **Show more results with** | **Numbered pages** (the starting choice) shows Previous, the page numbers and Next under the list. **Load more button** adds a *Load more* button and a line such as *Showing 24 of 120*; each press adds the next page of products to the end of the list. **Endless scrolling** adds the next page by itself as the shopper nears the end of the list (the button stays as a fallback). Filters and sorting work the same in all three, and a new filter or sort starts the list again from its first page. Promotion tiles are shown on the first page only with the button and with endless scrolling, so a tile does not repeat on every page added. After the shopper opens a product, the Back button returns to the page of results that product was on. A shopper with scripts blocked, and a link to page 3, always get numbered pages. With endless scrolling the footer stays out of reach until every result has loaded, so prefer the button for long lists. |
{: .settings}

{% include looks.html folder="collection" file="load-more" name="Load more button" looks="Standard" plain="true" about="the Load more button and the line Showing 12 of 2063 under the products, Dealt cards look." %}

## Footer

| Setting | What it changes |
| --- | --- |
| **Footer logo** | The logo used in the **Curtain** footer. Leave empty to reuse the header logo. |
{: .settings}

The footer styles are covered in [Footers](footers.md).

## Header

| Setting | What it changes |
| --- | --- |
| **Keep the header on screen** | The bar stays at the top of the screen as the page scrolls. The announcement bar scrolls away with the page. In the **Sidecar** header on computers, the menu column always stays on screen. |
| **Show a floating search button on phones** | Off by default. Adds a round search button in the lower left corner of the screen on phones (500px and under). A tap opens the header's own search. It suits the headers that keep search inside the menu on phones (**Aurora glow**, **Floating capsule**, **Nebula float** and **Sidecar**); **Centered stack** already has search in its bottom bar, so it shows no button. The button moves up out of the way of the buy bar, the checkout bar, the filter bar and the cookie banner. |
| **Show the horizontal mega menu** | A menu item with two levels below it opens as columns instead of a single list. Works only with the **Centered stack** header; the other headers show sub-items their own way. For example, **Aurora glow** opens every item as a full-width sheet with pictures, and **Nebula float** walks its menu one level at a time. |
{: .settings}

The header's style is chosen by the header section itself: see [Headers](headers.md).

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/editor-results-and-header-desktop-light.webp' | relative_url }}" alt="The Filters group (Jump to the top of the results after a filter), the More results group (Show more results with Load more button) and the Header group (Keep the header on screen, mega menu and the floating search button) in the theme editor" width="240" height="626" loading="lazy">
    <figcaption>Filters, More results and Header in the editor</figcaption>
  </figure>
</div>

## Layout

| Setting | What it changes |
| --- | --- |
| **Page margin** | The least space kept at the left and right of the page, from 10 to 100 px. On phones and tablets a wide margin shrinks with the screen (at most 8% of its width) so the store name keeps room; computers keep the exact margin. |
| **Page width** | The widest the content gets on large screens, from 1000 to 1600 px. |
| **Space between sections** | A gap between one section and the next in the main part of a page, from 0 to 100 px. Zero leaves them touching, so they separate by their own backgrounds. |
{: .settings}

## Pre-order

Marks an item as a pre-order when Shopify already lets it sell at zero stock. You set that on the product itself: turn on stock tracking, leave the quantity at zero and tick *Continue selling when out of stock*. Nothing is invented: no dates, countdowns or stock numbers. The item is added and paid for exactly as before; only the words change.

| Setting | What it changes |
| --- | --- |
| **Show pre-order** | Off by default. When on, an item that sells at zero tracked stock shows a "Pre-order" label (in the same pill as a Sale label, taking its place) on every product card, including search, and in the search pop-up when **Show Sale and Sold out labels** is on. On the product page and in the quick view, the buy button reads "Pre-order" for that option and goes back to "Add to bag" when the shopper picks an option that is in stock. A sold out option still reads "Sold out". An item that is not tracked counts as in stock, never as a pre-order. A card shows the label for the option the page opens on. |
| **Ships-on metafield** | Optional. Type the namespace and key of a product metafield that holds the ship date, for example `custom.ships_on`. A date or text metafield then shows as "Ships on ..." under the buy buttons, only for a pre-order option and only when the product has a value. A date prints in your store's date format. Leave empty for no line. |
{: .settings}

{% include looks.html folder="settings" file="pre-order-card" name="Pre-order label on a product card" looks="Standard" plain="true" about="a product card with the Pre-order label in the pill on its picture." %}

{% include looks.html folder="product" file="pre-order" name="Pre-order buy button" looks="Standard" plain="true" about="the product page buy area with the buy button reading Pre-order." %}

> *The stock line.* In the **Stock level** block of the product page, a pre-order option says "Pre-order" instead of "In stock", and follows the option the shopper picks.

## Price display

Two optional ways to hide a price. Both are off until you turn them on, and both only change what is shown. They do not lock anything: the price is still in the page's data and at checkout, so use them for a quote-on-request or trade-account style of shop, not for secrecy.

| Setting | What it changes |
| --- | --- |
| **Show prices only to signed-in shoppers** | A shopper who is not signed in sees "Sign in to see prices", a link to the sign-in page, in place of the price and the Add to bag button. This happens on product cards, the search suggestions, the quick view, the product page (including its "Goes well with" rows and volume prices), Lineup cards and a testimonial's product. A signed-in shopper sees everything as usual. It does nothing when your store has customer accounts turned off, so nobody is sent to a page that does not exist. |
| **Tag for Ask for price** | Type one product tag, for example `ask-price`. Every product with that tag shows "Ask for price" and the inquiry button in place of its price and Add to bag, for every shopper, signed in or not. It needs an **Inquiry button link** (Product cards, under Sold out). Leave it empty to turn it off. When both settings apply to one product, the tag wins. |
{: .settings}

{% include looks.html folder="settings" file="price-display" name="Price display" looks="Standard" plain="true" about="cards that read Ask for price with an Inquire now button, and a card that reads Sign in to see prices." %}

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/editor-pre-order-price-display-desktop-light.webp' | relative_url }}" alt="The Pre-order group (Show pre-order and Ships-on metafield) above the Price display group (Show prices only to signed-in shoppers and Tag for Ask for price) in the theme editor" width="240" height="508" loading="lazy">
    <figcaption>Pre-order and Price display in the editor</figcaption>
  </figure>
</div>

> *Wording and matching.* The button's words come from **Inquiry button label** in Product cards. The tag is matched whole and ignores capital letters, so `ask-price` does not match `ask-price-2`.

## Product cards

The product card appears wherever products are listed. Set it once here and every card matches.

The home page's **Featured products**, **Related products** and the suggestions in an empty cart use every setting below. The collection and search pages use their own card layout and follow **Alignment**, **Picture shape**, **Custom shape from a picture**, **Crop pictures to fill**, **Hover style**, the sale badge and **Sold out products**. They ignore **Style** and **Color scheme**, and the editor says so under each of those settings. The **Border**, **Corner rounding** and **Shadow** settings below also frame the tiles in **Collection tiles**. On collection and search pages, **Border** and **Shadow** frame each card's picture while that page's **Picture shape** is **Rectangle**.

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/product-card-style-standard-desktop-light.webp' | relative_url }}" alt="A row of four product cards in Standard style, with the pictures, names and prices straight on the page" width="1440" height="642" loading="lazy">
    <figcaption>Style: Standard</figcaption>
  </figure>
</div>

<div class="pair" style="margin-top:18px">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/product-card-style-card-desktop-light.webp' | relative_url }}" alt="The same four product cards in Card style, each product on a framed card" width="1440" height="634" loading="lazy">
    <figcaption>Style: Card</figcaption>
  </figure>
</div>

<div class="pair" style="margin-top:18px">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/product-card-shape-square-desktop-light.webp' | relative_url }}" alt="Four product cards with square pictures" width="1440" height="562" loading="lazy">
    <figcaption>Picture shape: Square</figcaption>
  </figure>
</div>

<div class="pair" style="margin-top:18px">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/product-card-shape-portrait-desktop-light.webp' | relative_url }}" alt="Four product cards with tall portrait pictures" width="1440" height="723" loading="lazy">
    <figcaption>Picture shape: Portrait</figcaption>
  </figure>
</div>

<div class="pair" style="margin-top:18px">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/product-card-shape-landscape-desktop-light.webp' | relative_url }}" alt="Four product cards with landscape pictures" width="1440" height="481" loading="lazy">
    <figcaption>Picture shape: Landscape</figcaption>
  </figure>
</div>

<div class="pair" style="margin-top:18px">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/product-card-shape-wide-desktop-light.webp' | relative_url }}" alt="Four product cards with wide, shallow pictures" width="1440" height="421" loading="lazy">
    <figcaption>Picture shape: Wide</figcaption>
  </figure>
</div>

### Layout

| Setting | What it changes |
| --- | --- |
| **Style** | Options: **Standard** (the picture, name and price sit straight on the band) or **Card** (the product sits on a framed card in its own color scheme). Applies to the home page and Related products; collection and search pages use their own card look. |
| **Alignment** | Left, center or right alignment of the name and price. The Index look of the collection and search pages lists products in rows and keeps its own layout. |
| **Product name lines** | How many lines a long name may take. Options: **Automatic**, **1 line**, **2 lines**, **3 lines**. Collection and search pages always show the full product name. |
{: .settings}

### Picture

| Setting | What it changes |
| --- | --- |
| **Picture shape** | Crops every card picture to the same shape. Options: **Automatic** (the section decides), **Square**, **Portrait**, **Landscape**, **Wide**. |
| **Custom shape from a picture** | Optional. Upload an image and its proportions become the shape of every card, overriding **Picture shape**. |
| **Crop pictures to fill** | On, pictures fill the whole shape. Off, the whole picture fits inside the shape with space around it when its shape differs. |
{: .settings}

### Hover

| Setting | What it changes |
| --- | --- |
| **Hover style** | What a card does under a mouse. Options: **Zoom the picture**, **Show the second picture**, **No hover effect**. On a product with only one picture, **Show the second picture** zooms instead. Phones and tablets have no hover, so they ignore this. The presets start Seloriq on **Show the second picture**, Oakwood and Mauve on **Zoom the picture**. |
{: .settings}

### Surface

| Setting | What it changes |
| --- | --- |
| **Color scheme** | The colors of a card. Works only when **Style** is **Card**, on the home page and in Related products. |
| **Border** | Outline thickness, from 0 to 8 px. Its color comes from the color scheme. **Collection tiles** show it, and cards on collection and search pages show it while that page's **Picture shape** is **Rectangle**; on the home page and in Related products it works only when **Style** is **Card**. |
| **Corner rounding** | Roundness of the card and its picture, from 0 to 40 px. |
| **Shadow** | A shadow under the card, from 0 to 100%. Zero means no shadow. **Collection tiles** show it, and cards on collection and search pages show it while that page's **Picture shape** is **Rectangle**; on the home page and in Related products it works only when **Style** is **Card**. |
{: .settings}

### Sale badge

A badge on product cards that are reduced from their compare-at price. It shows on product cards everywhere, including search.

| Setting | What it changes |
| --- | --- |
| **Show a sale badge** | Turns the badge on or off. A sold out product never shows it. |
| **Badge style** | Options: **Sale label** (the word Sale) or **Percentage off** (for example 20% off). A product whose variants have different prices always shows the label, because one number would not be true for all of them. |
| **Minimum discount** | Hides the badge below this percentage. Zero shows it on every reduced product. The percentage is rounded down, so a badge never overstates a saving. |
{: .settings}

### Extra product card details

Extra lines for the product cards on the collection and search pages, and for the cards of **Featured products** and **Related products**. Every one is off until you turn it on, and each shows only what is true for that product: nothing is invented, and a product with nothing to show gets no line. With any of them on, each line has a row of its own, so the picture, name, price and button of cards side by side stay level.

| Setting | What it changes |
| --- | --- |
| **Show the SKU** | Shows the SKU of the card's first available variant under the product name. A product with no SKU shows nothing. |
| **Show the star rating** | Shows stars and the review count from the rating a review app saves on each product, the same fields the product page's **Rating** block reads. A product with no reviews shows nothing. |
| **Show stock** | Shows "In stock" from Shopify's real availability. It never shows on a sold out product, and a product sold past zero stock ("continue selling") with nothing on the shelf shows nothing. |
| **Low stock level** | With **Show stock** on, shows "Only 3 left" when the real count is this number or less. It needs stock tracking on every available option of the product; zero never shows a count. |
| **Show the product label** | Shows your own label on the picture, under any sale or sold out badge, for products that carry the tag set in **Label tag prefix**. |
| **Label tag prefix** | A product tag that starts with this text becomes the label: with `label:` the tag `label:New` shows New. If a product has several, the first one shows. |
| **Short description** | Options: **Off**, **Product description** or **A product metafield**. Shows a short line of text under the name. The name itself is never cut. |
| **Description metafield** | The namespace and key of the metafield, for example `custom.summary`. Used only when **Short description** is **A product metafield**. |
| **Description lines** | Options: **1 line** or **2 lines**. A longer text ends where the lines run out. |
{: .settings}

{% include looks.html folder="collection" file="card-details" name="Extra product card lines" looks="Standard" plain="true" about="cards with a label on the picture, a SKU, a short description, the price and a stock line." %}

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/editor-card-extras-desktop-light.webp' | relative_url }}" alt="The Extra product card details part of the Product cards group in the theme editor: Show the SKU, star rating, stock with Low stock level, product label with Label tag prefix, Short description with Description lines, color swatches and quick view" width="240" height="1248" loading="lazy">
    <figcaption>Extra product card details in the editor; Low stock level, Label tag prefix and Description lines appear only when their switch is on</figcaption>
  </figure>
</div>

### Color swatches

Round color dots under the price of each product that comes in two or more colors, so a shopper can see the colors without opening the product. Off by default, so your cards look as they do today.

Choosing a dot changes the card's picture to that color's picture, and the card's links (picture, name, quick view and buy button) to that color's page. A shopper whose browser blocks scripts taps a dot and goes straight to that color's page. The dots show as many as fit the card's width, then a "+3" that opens the product. A color that is sold out is faded with a stroke through it.

Each dot takes its color from the swatch you set for that option value in your admin (a color or a small picture). With no swatch set it shows the color's own product picture when the product has one, or the first letter of its name.

| Setting | What it changes |
| --- | --- |
| **Show color swatches** | Turns the dots on or off. They show on the collection and search pages (all five looks) and on the cards of **Featured products** and **Related products**. A product with fewer than two colors shows none. |
| **Color option names** | The product option names that count as a color, separated by commas. It starts with both spellings of the word, so a product option named either way counts; add any other name your products use, for example `Couleur`. Capitals do not matter. |
{: .settings}

{% include looks.html folder="settings" file="card-swatches" name="Color swatches" looks="Standard" plain="true" about="round color dots under the price of a card; a crossed-out dot is a color that is sold out." %}

### Quick view

| Setting | What it changes |
| --- | --- |
| **Open a quick view from product cards** | Adds a round Quick view button on the picture of every card on the collection and search pages (a **Quick view** link under the words on the Index look), and makes the picture on Related products open the panel. The panel shows the pictures, price, options, quantity and an "Add to bag" button. Off by default. **Featured products** has its own switch in the section. |
{: .settings}

### Sold out

| Setting | What it changes |
| --- | --- |
| **Sold out products** | Options: **Show sold out** (the card shows a Sold out label) or **Show an inquiry button** (the card keeps its Sold out label and shows a button in place of the buy control). |
| **Inquiry button label** | The words on the button. Leave empty to use "Inquire now". |
| **Inquiry button link** | Where the button goes, for example your contact page. With no link, the inquiry button is not shown, and the card falls back to the Sold out label. |
{: .settings}

## Product page

### Reviews

| Setting | What it changes |
| --- | --- |
| **Reviews from** | Options: **None** or **Shopify product reviews**. With **Shopify product reviews**, the **Rating** block on the product page shows stars and the review count. With **None**, the block shows nothing. |
{: .settings}

### Sold out

| Setting | What it changes |
| --- | --- |
| **Show an inquiry button on the product page** | On a sold out product, an inquiry button takes the place of the buy button. It uses **Inquiry button label** and **Inquiry button link** from Product cards, and does not appear until a link is set. |
{: .settings}

## Search

### Search as you type

| Setting | What it changes |
| --- | --- |
| **Suggest results as the shopper types** | Shows matching results in a drop-down while the shopper types, in every search box in the theme. The settings below do nothing while this is off. |
| **Show price** | Adds the price to each product suggestion. |
| **Show SKU** | Adds the SKU to each product suggestion. |
| **Show vendor** | Adds the maker's name to each product suggestion. |
| **Show a one-line description** | Adds one line of the product's description under its name. A longer description ends in "...". Off by default. |
| **Show collection pictures** | Adds a small picture to each collection suggestion: the collection's own picture, or its first product's picture when it has none. Collections appear only when **Search across** is set to **Everything**. Off by default. |
| **Show suggested search words** | Adds a short list of suggested words, such as "gift card", above the results. Each is a link that runs that search. Shopify builds the words from your products and from what shoppers search for, so a new store may see few. Off by default. |
{: .settings}

### More in the pop-up

| Setting | What it changes |
| --- | --- |
| **Show recent searches** | When a shopper taps the empty search box, shows their last five searches as links, with a Clear button. The searches are kept only in that shopper's own browser and are never sent to your store. If the browser blocks storage, the box simply works as before. Off by default. |
| **Show Add to bag** | Adds an Add to bag button under each product in the drop-down; the bag count in the header updates and the drop-down stays open. A product with options, a subscription or a minimum quantity shows a link to its page instead, and a sold out product shows no button. With the keyboard, Tab and Shift+Tab walk the products and their buttons, the down and up arrows move between products, and Escape goes back to the box. With this on, the drop-down is an ordinary list of links and buttons for screen readers. Off by default. |
| **Show Sale and Sold out labels** | Shows the same Sale, Sold out and Pre-order labels as the product cards, by the same rule and from the same **Sale badge** settings. Off by default. |
{: .settings}

{% include looks.html folder="headers" file="search-suggestions-more" name="Search suggestions with the extra rows" looks="Standard" plain="true" about="the search pop-up with Add to bag buttons, Sold out labels and stock lines under each product." %}

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/editor-search-pop-up-desktop-light.webp' | relative_url }}" alt="The Search group in the theme editor: Search as you type with price, SKU, vendor, description, collection pictures and suggested words, then More in the pop-up with recent searches, Add to bag and Sale and Sold out labels, then the amount and order of the suggestions" width="240" height="1248" loading="lazy">
    <figcaption>The Search group with the pop-up rows turned on</figcaption>
  </figure>
</div>

The star rating, stock line and product label of each product also show in the drop-down when you turn them on under **Product cards**, **Extra product card details**.

### Amount and order of the suggestions

| Setting | What it changes |
| --- | --- |
| **Maximum number of results** | The drop-down never shows more results than this, from 1 to 40, even when the numbers below allow more. The default is 6, the size it has always had. Suggested words are not counted. |
| **Number of products** | How many products the drop-down lists, from 1 to 10. The default is 4. |
| **Number of collections** | How many collections it lists, from 0 to 10. The default is 3, and 0 hides them. Collections appear only when **Search across** is set to **Everything**. |
| **Number of pages** | How many pages it lists, from 0 to 10. The default is 3, and 0 hides them. Pages appear only when **Search across** is set to **Everything**. Blog posts always show up to three. |
| **Order of the parts** | The order of the lists in the drop-down. Options: **Suggested words, products, collections, pages** (the default), **Suggested words, collections, pages, products**, **Products, collections, pages, suggested words** and **Collections, pages, products, suggested words**. Blog posts always follow pages. |
{: .settings}

### Search behavior

| Setting | What it changes |
| --- | --- |
| **Popular searches** | One term per line. Shown as quick links in the header's search box before anything is typed, and on the search page when nothing was found. |
| **Search across** | Options: **Products only** or **Everything** (products, collections, pages and blog posts). The hint inside every search box follows it: "Search products" for **Products only**, "Search articles, pages, or products" for **Everything**. |
{: .settings}

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/headers/search-suggestions-desktop-light.webp' | relative_url }}" alt="The search drop-down open under the search box, listing suggested products" width="1440" height="900" loading="lazy">
    <figcaption>The search drop-down with suggestions</figcaption>
  </figure>
</div>

## Social media

Only the platforms with a link filled in appear, so there is nothing to add or reorder.

| Setting | What it changes |
| --- | --- |
| **Facebook** | Link to your Facebook page. |
| **Instagram** | Link to your Instagram profile. |
| **LinkedIn** | Link to your LinkedIn page. |
| **Pinterest** | Link to your Pinterest profile. |
| **TikTok** | Link to your TikTok account. |
| **X** | Link to your X profile. |
| **YouTube** | Link to your YouTube channel. |
{: .settings}

The links show as icons in the footer, in whichever footer style you use.

## Typography

### Body text style

| Setting | What it changes |
| --- | --- |
| **Body font** | The font for all text other than headings. |
| **Body size** | Scales body text from 100 to 130%. 100% is the theme's own size. |
{: .settings}

### Heading style

| Setting | What it changes |
| --- | --- |
| **Heading font** | The font for headings. |
| **Heading scale** | Scales headings from 100 to 150%. 100% is the theme's own size. |
{: .settings}

Fonts come from Shopify's font library, so they load fast and need no license of your own.

## Motion

Your {{ site.theme_name }} pages move in a few ways, and every way respects visitors who ask their device for less movement.

### What moves

- *Reveals.* Words, cards and pictures arrive as they scroll into view. Most play back in reverse when you scroll up.
- *Scroll-driven scenes.* In **Hero scroll**, **Scroll story**, **Stacking cards**, **Horizontal scroll cards**, **Collection index** and the pinned deck look of **Pricing**, your own scrolling drives the movement: scroll down and it plays, scroll up and it rewinds.
- *Things that move on their own.* **Slideshow** slides can change by themselves, and the logo strip in **Hero scroll** and the **Logo list** drift or flip.
- *Hover effects.* Product cards zoom or show a second picture, and buttons and links react to a mouse. These run only on devices that have a mouse; phones and tablets skip them.
- *Menus and drawers* slide or fade open.

### When a visitor has reduced motion turned on

Phones, tablets and computers have a "reduce motion" setting in their accessibility options. When a visitor has it on:

- Sections that move on scroll show their finished layout instead, with nothing moving. For example, **Horizontal scroll cards** become a plain stacked list, **Collection index** becomes a plain list with still pictures, and **Video** shows no silent preview.
- **Slideshow** slides change without movement, and never change by themselves.
- Hover zooms stop, and menus and drawers open without sliding.
- Two scenes keep their pinned scroll, because it follows the visitor's own scrolling: **Scroll story** and **Stacking cards**. They lose the extras on top, such as the camera drift and the entrance fades.

This happens by itself. You do not need to set anything.

### The Motion, Animation and Scroll animation settings

Most sections that move have a setting to override this. It has two options:

| Setting | What it changes |
| --- | --- |
| **Off for visitors who reduce motion** | The default. Visitors who have reduce motion on see the section still. |
| **Always animate** | Shows the movement to everyone, including visitors who asked for less. |
{: .settings}

The setting is called **Scroll animation**, **Animation** or **Motion**, depending on the section:

| Label | Sections |
| --- | --- |
| **Scroll animation** | **Page not found**, **Article**, **Blog posts**, **Blog**, **Cart**, **Scroll story**, **Collection index**, **Collection tiles**, **Collection**, **Contact**, **Page**, **Featured products**, **Curtain** and **Big link** footers, **Hero scroll**, **Stacking cards**, **Horizontal scroll cards**, **Search**, **Testimonials** |
| **Animation** | **Expanding panels**, **Video**, **Logo list**, **Password**, **Image gallery**, **Slideshow** |
| **Motion** | **Email signup**, **Pricing**, **Story rows** |
{: .settings}

Sections that have no setting, such as the headers, the **Showcase** footer, **FAQ**, **Custom section** and **Product**, always follow the visitor's device.

Three sections have their own motion setting on top of this:

| Setting | What it changes |
| --- | --- |
| **Scroll animation** (in **Email signup**) | Options: **Words and floating drawings**, **Words only**, **None**. The heading's words rise one by one and the email box slides in. The drawings are faint envelopes and paper planes on computers. Set separately from **Motion**, which covers the visitor's device setting. |
| **Animation** (in **Trust badges**) | Options: **None**, **Fade up**, **Fade up, draw the icons, type the headings**. Visitors who ask for reduced motion see the finished band straight away. |
| **Caption entrance** (on the **Scroll story** **Caption** block) | The move a caption makes as it fades in, and the reverse as it fades out. Options: **Rise up**, **Drop down**, **Slide in from the left**, **Slide in from the right**, **Zoom in**, **Blur in**, **Fade only: no movement**. Scroll drives it; nothing runs on its own. |
{: .settings}

> *If a section looks still on your own screen.* Check whether your own device has reduce motion switched on before assuming something is broken. Choose **Always animate** on that section to see the movement while you edit, then put it back so visitors who asked for less are respected.

> *The Add section list does not scroll.* The preview that appears when you pick a section from *Add section* never scrolls, so scroll effects show their finished layout there. Scroll the real page in the editor to see them move.

> *Be kind with Always animate.* Some visitors turn reduce motion on because movement makes them unwell. Use **Always animate** only where the movement carries meaning, such as a scene that explains your product.

## Languages

{{ site.theme_name }} comes in English. You can still sell in other languages: Shopify's free app, Translate & Adapt, lets you translate your store's words.

### What gets translated

- *Your own text*, such as headings, button labels, the announcement message and the words you typed into sections and blocks.
- *The theme's built-in words*, such as "Sold out", cart messages and form labels.
- *Your products, collections, pages and blog posts*, which are not part of the theme but are translated in the same app.

If a field has no translation, shoppers see it in your store's main language.

### Translate your store

1. In your Shopify admin, open *Settings > Languages*.
2. Select *Add language*, choose the language, then select *Next*. Turn on each domain you want it on, then select *Done*. Translate & Adapt is installed for you the first time.
3. Open *Apps > Translate & Adapt* and choose the language.
4. Select the resource you want to translate, enter your translation and select *Save*. For the theme's own text, choose the resource for your theme.
5. To let the app fill in missing text, select *Auto-translate*, then *Translate*. Read the result before you publish it. Shopify limits how many languages automatic translation covers, and the limit depends on where your store is based, so check Shopify's help for your store.
6. Back in *Settings > Languages*, publish the language.

<div class="pair">
  <figure class="shot shot--desktop">
    <img src="{{ '/assets/images/settings/translate-and-adapt-desktop-light.webp' | relative_url }}" alt="Translate & Adapt open on Default theme content: a list of theme text groups on the left, and for each text its original wording and an empty box for the translation" width="1422" height="810" loading="lazy">
    <figcaption>Translate & Adapt on the theme's own text: the original wording sits beside the box for your translation</figcaption>
  </figure>
</div>

When your store has more than one published language, a language selector appears by itself next to the country selector (see [Currency format](#currency-format)). You do not need to turn it on.

> *Leave the code alone.* In text that contains HTML tags such as `<strong>` or text in curly brackets, translate only the words around them, never the tags or the brackets.

> *The editor stays in English.* The theme editor's own labels, such as **Color scheme**, are shown in English. Only what shoppers see is translated.

### Right-to-left languages

{{ site.theme_name }} does not support right-to-left languages such as Arabic, Hebrew, Persian and Urdu. It does not switch the page's reading direction, so these languages would show in a left-to-right layout. If you need one of them, [ask support](support.md) before you commit, so we can tell you where things stand.
