# WeChat Travel Guide

An evidence-based travel-planning skill for family trips, road trips, city breaks, and phone-friendly WeChat guide artifacts.

## What it does

- Collects the minimum traveler and trip details needed for a safe plan.
- Searches current official and reputable sources for schedules, reservations, route times, hotels, food, and image provenance.
- Optimizes the route for age, walking tolerance, weather, driving time, and hard return deadlines.
- Produces a practical itinerary with hotels, meals, booking checklists, uncertainty labels, and source credits.
- Chooses hotel areas before individual properties, compares multiple lodging options, and adds a labeled map showing hotels, nearby attractions/food, parking, and the next-day route.
- Can deliver a mobile PDF and a WeChat long image when the runtime supports document and image generation.

## Install and use

After the repository is public, the easiest route for Codex is to copy this command into a terminal:

### GitHub CLI (official)

Install for Codex at user scope:

```bash
gh skill install litiancheng538-design/wechat-travel-guide SKILL.md --agent codex --scope user
```

Then restart Codex. In a new chat, say for example: “帮我们一家三口做一份适合发微信的江西自驾攻略，要查真实资料、比较多个酒店区域并画酒店周边地图。” The skill should trigger automatically; you do not need to paste `SKILL.md` into the chat.

### How to call the skill

You do not normally type a special command. After installation and restart, describe the travel task in natural language. These phrases are good triggers:

```text
帮我做一份适合发微信群的三天旅游攻略，要查真实的开放时间、交通和酒店信息。

我们一家三口自驾去南昌和婺源，请先判断路线是否赶，再给每天的行程、住宿区域和酒店周边地图。

请用 wechat-travel-guide skill，帮我做一份手机上容易看的旅游 PDF 和微信长图。

我要去长沙玩两天，请先问我还缺哪些信息，再搜索景点、酒店、餐厅和真实图片。
```

如果它没有自动调用，可以明确补一句：

```text
请使用 wechat-travel-guide skill 完成这份攻略，并严格执行真实资料、酒店区域比较和地图标注要求。
```

调用后，最好一次说清楚出发地、日期、同行人年龄、交通方式、返程时间、预算、步行接受度和希望的输出格式。信息不全时，skill 会先问关键问题；信息足够时会直接开始搜索和制作。

### What a successful result should contain

- 可执行的逐日时间线和路线可行性判断；
- 当前官方开放时间、预约规则、交通估算和来源；
- 每个住宿城市先选区域，再比较多个酒店或酒店类型；
- 用户要求酒店时，附带标注景点、餐饮、停车和第二天出发方向的地图；
- 真实图片的来源、版权/使用说明；
- 适合手机阅读的 PDF、微信长图或清晰的纯文字版本；
- 明确标出“已核实”“路线估算”“建议”“出发前确认”。

Install for Claude Code instead:

```bash
gh skill install litiancheng538-design/wechat-travel-guide SKILL.md --agent claude-code --scope user
```

The `gh skill` command requires a recent GitHub CLI. After installation, restart the agent so it reloads the skill.

### Cross-agent installer

The `npx skills` installer supports Codex, Claude Code, Cursor, and other agents:

```bash
npx skills add https://raw.githubusercontent.com/litiancheng538-design/wechat-travel-guide/main/SKILL.md --global --agent codex --yes
```

If the repository stores the file inside a subfolder, use that folder's raw URL instead:

```bash
npx skills add https://raw.githubusercontent.com/litiancheng538-design/wechat-travel-guide/main/skills/wechat-travel-guide/SKILL.md --global --agent codex --yes
```

For Claude Code:

```bash
npx skills add https://raw.githubusercontent.com/litiancheng538-design/wechat-travel-guide/main/SKILL.md --global --agent claude-code --yes
```

### Manual installation

If neither command is available, create a folder named `wechat-travel-guide` inside the agent's user skills directory and copy `SKILL.md` into it. For Codex this is usually `~/.codex/skills/wechat-travel-guide/SKILL.md`; for Claude Code it is usually `~/.claude/skills/wechat-travel-guide/SKILL.md`. Restart the agent after copying.

Only install skills you have inspected. A skill is executable guidance for an agent and can include scripts or external-tool instructions.

### Manual check after installation

Ask the agent to make a short test plan and check that it asks for missing dates, travelers, transport, walking tolerance, hotel budget, and delivery format. For hotel-heavy trips, the output should choose an area first, compare multiple lodging options, and include labeled maps. If it only names one hotel or gives no map, update the repository version and reinstall/restart the agent.

## Repository description

> Create evidence-based, family-friendly travel plans and WeChat-ready guide artifacts with verified sources, real image credits, route optimization, hotel and food recommendations, and mobile-friendly layouts.

## Suggested GitHub topics

`travel-planning` `family-travel` `road-trip` `wechat` `itinerary` `travel-research` `pdf-generation` `trip-planner`

## Design principles

The skill treats current travel facts as research claims, not background knowledge. It prefers primary sources, labels route times as estimates, never fabricates availability or prices, chooses lodging by geographic fit rather than by a single default hotel, and keeps the final guide readable on a phone.

## Privacy and publishing checklist

Before making a public repository, remove personal names, phone numbers, exact home addresses, private booking details, API keys, local Windows paths, and downloaded images whose reuse rights are unclear. Keep source URLs and credits for public example images. The example trip should use fictional or already-public traveler details.

## License

MIT. See `LICENSE`.
