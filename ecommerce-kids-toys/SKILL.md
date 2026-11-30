---
name: google-ads-ecommerce-kids-toys
description: Google Shopping, Performance Max and Search for online shops selling children's clothing and toys, with notes for Switzerland and other multi-language markets. Use with google-ads-core when building or auditing a kids' fashion or toy store account.
---

# Google Ads for children's clothing and toy shops

Written from a five-month online launch for a children's fashion and toy retailer in Switzerland: a Shopify store, Google Shopping and Meta ads, product bundles, a loyalty program and email. Load `core/SKILL.md` first. Core is written for lead generation, so swap "cost per lead" for cost per purchase and return on ad spend (ROAS) throughout.

## Policy and feed notes

### Google and Merchant Center

- Shopping ads need a Merchant Center account linked to Google Ads, and they follow the Shopping ads policies, which are separate from the Google Ads policies. In the EEA and Switzerland you take part in Shopping ads through a Comparison Shopping Service (CSS) of your choice. Source: [Requirements for Shopping ads](https://support.google.com/google-ads/answer/6275312).
- Clothing needs gender, age group and colour, and shoes need size as well. Offers missing them don't show. Source: [Missing value fix](https://support.google.com/merchants/answer/14916941).
- Age group is required for free listings of all apparel, and for Shopping ads on apparel in some countries (including the US, UK, Germany and France). Submit it for every market anyway, and for toys too, so products show when shoppers filter by age. Values: newborn, infant, toddler, kids, adult. Source: [Age group](https://support.google.com/merchants/answer/6324463).
- The landing page and checkout have to be in the same language as the feed. Source: [Supported languages and currencies](https://support.google.com/merchants/answer/160637).
- Remove recalled products from the feed the same day the recall is announced.
- Kids' swimwear and underwear: flat-lay or mannequin photos are safer than photos of children wearing them, which can be flagged.

### Switzerland

- Build one Shopping campaign per language (German, French and Italian if you sell across the country), each with its own feed and prices in CHF. A German feed made for Germany can also reach German speakers in Switzerland, but prices and delivery terms have to suit Swiss shoppers. Source: [Show products in multiple countries](https://support.google.com/merchants/answer/7448571).
- Toys sold in Switzerland fall under the Swiss Toys Ordinance (SR 817.023.11), which follows the EU Toy Safety Directive and the SN EN 71 standards. Keep the supplier's conformity documents for every toy you list. Source: [BLV, toys](https://www.blv.admin.ch/de/spielzeuge).
- Show prices in CHF including VAT, plus delivery costs, before checkout.
- This is not legal advice. Check product safety duties with the supplier and a Swiss advisor.

## What converts

| Conversion | Notes |
| --- | --- |
| Purchase with order value | Main conversion. Pass the real basket value and currency |
| Begin checkout | Secondary only |
| Add to cart | Secondary only. Use it for remarketing lists |
| Email or loyalty signup | Secondary. Worth tracking because repeat orders come from this list |

## Campaign structure

| Campaign | What goes in it |
| --- | --- |
| Shopping or Performance Max: bestsellers | In-stock, higher-margin bestsellers, picked with a custom label |
| Shopping: rest of catalogue | Everything else, lower ROAS target or lower bids |
| Search: brand | Store name. Keep it out of Performance Max with a brand exclusion |
| Search: categories | Kids' clothing, toys by age, gift searches |
| Seasonal | Christmas, St. Nicholas (6 December in Switzerland), Easter, back to school, birthdays |
| Remarketing | Cart abandoners, and past buyers when their child is due for the next size |

Custom labels that help: margin band, season, age range, bestseller, bundle.

Product titles do most of the keyword work in Shopping. A useful pattern is product type, then age or size, colour, material and brand, for example "Wooden stacking rainbow, 12 pieces, ages 1+, [Brand]".

## Keyword groups

For Search campaigns. Write them in each language you target.

```
kids clothes online
children's clothing [city]
baby clothes online
toddler clothes
girls dresses
boys winter jacket
kids shoes
wooden toys
educational toys
toys for 3 year old
gift for 5 year old girl
baby gift set
montessori toys
toy shop [city]
```

Swiss German examples: `kinderkleider online`, `spielzeug kaufen schweiz`, `holzspielzeug`, `geschenk 3 jährige`. French: `vêtements enfant`, `jouets en bois`. Italian: `abbigliamento bambini`, `giocattoli in legno`.

## Negative keywords

Add to the core universal list:

```
free
diy
how to make
coloring pages
sewing pattern
template
second hand
used
ricardo
tutti
wholesale
bulk
jobs
recall
```

Notes:

- ricardo and tutti are Swiss second-hand marketplaces. Swap in the local equivalents for other countries.
- Keep "gift" terms. Gift shoppers convert well and buy bundles.

## Ad copy

Headlines (30 characters max):

```headlines
Kids' Clothes & Toys Online
Gifts for Every Age
Free Delivery Over CHF [X]
Shop Wooden Toys
Toys Sorted by Age
Save With Gift Bundles
Winter Jackets for Kids
Order Today, Gift This Week
Easy Returns Within [X] Days
Swiss Shop, Fast Delivery
Loyalty Points on Every Order
Baby Gift Sets
Sizes From Newborn to 12
EN 71 Tested Toys
Pay With TWINT
```

Descriptions (90 characters max):

```descriptions
Clothes and toys for kids up to 12, sorted by age. Delivered across Switzerland.
Build a gift bundle and save. Wrapped and sent within [X] days, with easy returns.
Earn loyalty points on every order and get early access to new collections.
Wooden and educational toys chosen by age, with safety info on every product page.
```

Use "Order Today, Gift This Week" only if delivery times back it up, "EN 71 Tested Toys" only with conformity documents, and "Pay With TWINT" only if the checkout takes TWINT.

## Keyword funnel

See `funnel-and-psychology/SKILL.md` for the method and ROAS math.

| Stage | Example searches | Where they land | What to expect |
| --- | --- | --- | --- |
| BOFU | store name, exact product names, "[product] kaufen", toys for 3 year old girl | Product page | Highest ROAS. Gift searches with an age are close to purchase |
| MOFU | best toys for 3 year old, waterproof kids winter jacket, wooden vs plastic toys | Category page filtered by age or a short guide | Decent ROAS in Q4, weaker the rest of the year |
| TOFU | gift ideas for kids, what is montessori, kids' clothing sizes explained | Blog, gift guides | Low direct sales. Use for remarketing and email signups |

## Customer biases that work here

Most buyers are parents, grandparents and gift givers. They want safety, the right size and delivery on time.

| Bias | How to use it here | Watch out |
| --- | --- | --- |
| Social proof | Product reviews, number of families served | Real reviews only |
| Loss aversion | Free delivery threshold ("CHF 12 away from free delivery") | Keep the threshold honest and visible |
| Decoy effect | Three bundle sizes where the middle one is clearly the best value | Every bundle must be a real offer |
| Anchoring | Compare-at price on sale items | Only a price you actually charged before. Google and Swiss rules both require it |
| Reciprocity | Free gift wrap or a small extra in the parcel | Say clearly what's included |
| Real scarcity | Low stock on seasonal items | Must match the stock in the feed |

## Assets

- Sitelinks: Baby, Girls, Boys, Toys by Age, Gift Sets, Sale.
- Callouts: Free Returns, Ships From Switzerland, Gift Wrapping, TWINT Accepted.
- Promotion assets and Merchant Center promotions for seasonal offers.
- Price assets for categories ("Baby gift sets from CHF [X]").
- Image assets on Search with flat-lay product photos.

## Landing page checklist

- [ ] Price in CHF including VAT, delivery cost and delivery time on the product page
- [ ] Size guide that converts age to height in cm
- [ ] Age range and safety warnings on every toy page
- [ ] Stock status and price match the feed
- [ ] Return policy linked from every product page
- [ ] Page language matches the feed language
- [ ] Company name and address in the legal notice (Impressum)
- [ ] Product structured data so Merchant Center can read price and availability

## Bidding and budget

- Start on Maximize conversion value once purchases come through with real values. Add a ROAS target after about 30 purchases in a month.
- For a small catalogue, standard Shopping gives more control than Performance Max. Move bestsellers to Performance Max once tracking and the feed are clean, and add a brand exclusion so brand searches don't flatter its ROAS.
- Weight the budget toward November and December. A large share of the year's toy sales happens in the weeks before Christmas, and St. Nicholas adds an early December peak in Switzerland.
- Children outgrow clothes quickly. A remarketing list of past buyers, shown the next size up a few months later, costs little and brings repeat orders.

## Common mistakes

1. Missing age group, gender or colour on clothing, so offers never show.
2. One German feed for the whole of Switzerland when shoppers in Romandy and Ticino search in French and Italian.
3. Compare-at prices that were never charged.
4. Recalled or out-of-stock products left in the feed.
5. Brand searches inside Performance Max making ROAS look better than it is.
6. Treating the launch like lead generation and optimizing for add-to-cart instead of purchase value.
