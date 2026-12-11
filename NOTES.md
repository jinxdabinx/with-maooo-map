# 毛毛去哪裡 map

Places from @with.maooo's TikTok captions, on a map with a category filter.

- Videos read: 66 (66 of 67 TikToks (all but one)).
- Places: 92. Categories: Food 55, Sights 33, Shopping 4.
- Cities: Taipei 60, New Taipei 28, Taichung 4.
- Pins: exact 84, street level 8.

## How it was made
1. Video list collected from the TikTok profile page (signed out).
2. Each video page downloaded; caption read from its embedded JSON.
3. Places taken from captions: addresses plus the shop name next to them; for captions that only list shop names, the name alone.
4. Pins from OpenStreetMap (Nominatim). "Exact" = house number matched; "street level" = right street; "found by name" = no address in the caption, pin came from searching the shop's name, so check it.
5. Category (Food, Shopping, Sights & activities, Stays) guessed from the name and caption words.

The same place in several videos is one entry, noted as "Also in N other videos".
