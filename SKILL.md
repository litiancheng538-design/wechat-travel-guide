---
name: wechat-travel-guide
description: Create evidence-based, family-friendly travel plans and polished WeChat-ready guide artifacts. Trigger whenever the user asks for a trip itinerary, road trip, city break, family travel plan, hotel-area or hotel-map recommendations, food suggestions, real travel photos, a mobile PDF, or a WeChat long image—even if they do not say “skill” or “travel guide.” The skill must research current web information, verify key facts with primary or authoritative sources, compare lodging areas and multiple hotel options, provide labeled nearby maps when lodging is requested, cite real image sources, optimize the route for the travelers' age and pace, and clearly label estimates and uncertainties.
---

# WeChat Travel Guide

Create a practical itinerary that a real group can follow and a polished guide that can be forwarded in WeChat. The quality bar is evidence, not fluent-sounding guesses: current opening hours, ticket rules, travel times, hotel details, and image provenance must be checked before they appear as facts.

## 1. Intake: collect only what is missing

Start by extracting answers already present in the conversation. Ask a compact set of follow-up questions only for information that would materially change the plan.

Ask about:

- **Trip frame:** origin, destinations or regions, travel dates, number of nights, hard return deadline, and whether dates are fixed.
- **Travelers:** number of people, ages, children, older adults, mobility limits, health constraints relevant to walking/heat/stairs, and whether one person drives.
- **Transport:** self-drive, high-speed rail, public transit, or mixed; vehicle constraints; willingness to change hotels; maximum comfortable driving time per day.
- **Pace and priorities:** must-see places, interests, disliked activities, indoor/outdoor balance, tolerance for crowds, walking, stairs, heat, and night activities.
- **Budget and rooms:** approximate total or nightly budget, room count, breakfast, parking, elevator, and whether free cancellation is required.
- **Hotel location preferences:** whether the group prioritizes being near the main attraction, restaurants/night views, highway access, a railway station, or a quiet area; ask whether a map showing the hotel area and nearby attractions is wanted (default to yes for a family guide).
- **Food:** allergies, dietary restrictions, spice tolerance, preferred meal style, and whether recommendations should be near each stop.
- **Delivery:** plain text, Markdown, phone-friendly PDF, WeChat long image, or multiple formats; preferred tone and language.

If the user has already answered a question, do not ask it again. If a missing detail has a safe default, state the assumption and continue. Ask before making a choice that could cause a missed deadline, unsafe driving day, inaccessible walk, or material budget change.

## 2. Research protocol: real, current, and traceable

Browse for any trip whose dates, prices, schedules, rules, weather, or availability could have changed. Do not rely on memory for current facts.

### Source priority

Use sources in this order:

1. Official attraction, museum, tourism bureau, railway, highway, hotel, or municipal pages.
2. Official reservation mini-programs or ticketing pages linked from those sites.
3. Reputable map/route services and established booking platforms for addresses, route estimates, parking, and room policies.
4. Reputable news agencies or licensed image repositories for real photos.

Use search snippets only to discover a page; open the page and verify the claim. If authoritative sources disagree, show the conflict and prefer the newest official notice. Record the access/check date for fast-changing information.

### What to verify

For every recommended attraction, verify:

- address and geographic relationship to the rest of the day;
- opening days, last entry, holiday/seasonal changes, reservation method, ticket price or free-entry rule;
- realistic visit duration and accessibility considerations;
- parking or drop-off information when self-driving;
- official phone or emergency contact when useful.

For every intercity leg, verify:

- route distance and normal navigation estimate;
- toll/highway assumptions and likely bottlenecks;
- a conservative buffer for breaks, traffic, weather, and finding parking;
- whether the leg makes the day unsafe or incompatible with the return deadline.

For every hotel recommendation, verify the exact address, relation to the next day's route, parking, breakfast, check-in/out, elevator, room occupancy, and cancellation policy from an official or reputable booking page. Never claim a room is available without a live availability check. Say “recommended area” when a specific property has not been confirmed.

### Hotel-location and map protocol

Treat lodging as a location decision, not a single-property shopping result. For each overnight city:

1. Choose a recommended **area** first and explain the trade-off: attraction access, food, parking, quietness, and next-day departure route.
2. Give at least **three concrete options or option types** when current room availability is not checked: one best-fit property, one reliable chain/value alternative, and one budget or scenic alternative. Include the property name, area/address, approximate positioning, and what must be confirmed. Do not invent prices or availability.
3. Provide a legible map for every requested hotel area. The map should mark the recommended hotel or area, the next day's departure direction, at least two nearby attractions or dining zones, and parking/transport hubs when relevant. Use an authoritative map source or a clearly labeled planning schematic; never imply that a schematic is to scale.
4. Put the map immediately beside or after the hotel comparison, with a short legend and a note that exact entrances, traffic, and hotel pins must be checked in the user's navigation app before booking.
5. For self-drive family trips, explicitly compare “stay near attractions” versus “stay near the next day's highway/route,” and state which one wins for this itinerary and why.

For food, use official/local tourism sources or several current reputable references. Recommend dishes and neighborhoods rather than inventing restaurant names, prices, ratings, or “must-order” claims. Mark price ranges as approximate and date them.

### Image provenance

When the user asks for real photos, use real images from official sites, Xinhua/other licensed news sources, Wikimedia Commons, or another source with clear reuse terms. For each image, retain:

- source page URL;
- direct image URL when available;
- photographer/agency and license or permission note;
- subject and date/context when known.

Do not generate a synthetic image and call it a real attraction photo. Do not scrape random social-media screenshots. Do not remove watermarks or attribution. Put a short human-readable source caption next to each image and a fuller source list in the guide. If reuse rights are unclear, use the image only as an in-chat reference or use a link instead of embedding it in a public artifact.

## 3. Route design rules

Build the route around the travelers, not around the maximum number of attractions.

- Group nearby attractions and avoid backtracking.
- For older adults or mixed-age groups, prefer one anchor attraction per half-day, seating, shade, elevators/cable cars, and a mid-day rest.
- Do not stack a long drive, a full museum, a mountain walk, and a late-night activity without an explicit warning.
- Put the hardest or most time-sensitive leg early enough to protect a hard return deadline.
- Use “core plan” and “optional if energy/weather allows” tiers.
- For self-drive, keep the car at the hotel when a dense historic center is easier by taxi or walking.
- Never promise a return deadline from an optimistic navigation time. Give a range and a departure cutoff.

For each day, provide a compact timeline with departure time, travel buffer, anchor activity, meal/rest window, optional activity, and a fallback for rain, heat, crowds, or fatigue.

## 4. Output structure

Write in the requested language and use a warm, group-facing voice such as “我们一家三口” when the guide is for a family. Do not address one organizer as if the guide were only for them.

Use this structure unless the user requests otherwise:

1. **Trip at a glance:** dates, group, transport, pace, hard constraints, and assumptions.
2. **Feasibility verdict:** what is realistic, what is tight, and the decision that makes it work.
3. **Route overview:** day-by-day table with drive time, overnight area, and return buffer.
4. **Daily plans:** timeline, anchor attractions, rest points, food, parking/transport, and bad-weather fallback.
5. **Hotels/areas:** recommended area first, then at least three concrete properties or option types when feasible, with address, parking, breakfast, room notes, cancellation/availability caveats, why it fits the next day, and a labeled map of the hotel area and nearby attractions.
6. **Food:** local dishes, practical ordering notes, spice/allergy cautions, and where in the route to eat.
7. **Booking checklist and budget:** reservations, official links, approximate cost with date, and what must be rechecked before departure.
8. **Sources and uncertainty:** human-readable URLs, image credits, access date, and explicit “confirm on the day” items.

When producing a phone PDF or WeChat long image, use short paragraphs, large type, high contrast, generous spacing, source captions, and one logical topic per page. Render the final PDF to images and inspect every page for clipping, overlap, tiny text, broken glyphs, and incorrect image crops before delivery.

## 5. Evidence and uncertainty language

Use precise labels:

- **Verified:** directly supported by an official/current source.
- **Route estimate:** calculated or reported by a map service; traffic can change it.
- **Recommendation:** a judgment based on geography, pace, and traveler needs.
- **Needs confirmation:** ticket price, seasonal show, weather, room availability, or any policy that may change.

Never invent a source, booking result, exact price, opening time, phone number, image credit, or accessibility feature. If a fact cannot be verified, omit it or say exactly what remains unknown.

## 6. Final quality gate

Before handing off, check:

- all dates and weekdays agree;
- the route is physically possible and respects the return deadline;
- every current factual claim has a source or is clearly labeled an estimate;
- every embedded real image has a visible credit and a source record;
- the plan fits the group's age, walking ability, weather, and driving tolerance;
- hotel details are recommendations, not fabricated availability;
- each requested hotel area has a location map with a legend, nearby attractions/food, and route direction;
- the guide gives more than one hotel choice and makes the area trade-off explicit;
- prices and schedules have a check date;
- the output opens correctly, is readable on a phone, and contains no personal paths, API keys, or private data;
- the user receives both the artifact and a short explanation of the key tradeoffs.
