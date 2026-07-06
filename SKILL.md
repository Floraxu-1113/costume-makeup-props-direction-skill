---
name: costume-makeup-props-direction
description: Generate scene-by-scene costume, makeup, hair, and prop design guidance from scripts, fiction, outlines, scene breakdowns, character-setting outputs, or film art style outputs. Use when the user asks for 影视服化道, costume/makeup/props direction, wardrobe continuity, character look breakdowns, prop logic, full-body costume prompts, or invokes costume_makeup_props_direction_skill.
---

# costume_makeup_props_direction_skill

中文名: 影视服化道设定指导 Skill

## Core Purpose

Use this skill to analyze a user-provided script, fiction passage, outline, scene breakdown, and/or character-setting output, then generate scene-by-scene costume, makeup, hair, and prop settings for each character. The output must be suitable for film visual development and image generation: Chinese design reasoning plus English full-body costume/makeup/prop prompts.

This is not a book-note skill. Do not summarize the source books. Convert their methods into concrete design decisions for the current characters, scenes, actions, emotional states, and production-design style.

## Source Integrity

- Do not quote source books at length. Do not reproduce original passages.
- Do not invent page-specific claims, chapter-specific claims, or author-specific details that are not in the current context.
- In the output, explicitly state which book methods were used, but write each call as: professional principle -> current look decision.
- If Jane Barnwell's `Production Design for Screen` or Ingham/Covey's `The Costume Designer's Handbook` is not available in the active context, use only verified high-level production-design or costume-analysis principles and do not pretend to have read inaccessible details.
- Prefer visible design consequences over abstract praise. Bad: "This costume feels cinematic." Good: "Use a low-saturation work jacket with dust at cuffs and knees to show long physical labor and keep the character inside the scene's muted earth palette."

## Required User Input

Ask the user to provide, or silently normalize free-form input into, this structure:

```text
【服化道设定输入】
文本类型：script / 小说 / 大纲 / 分场
script / 小说内容：
人物设定内容：
已有风格设定：可选
时代 / 地域要求：可选
禁用方向：
输出范围：主要人物 / 全部人物 / 指定人物
生图用途：单人服装图 / 服装设定图 / 带道具全身图 / 未指定
```

Ask a follow-up only when the story text is missing, the character set is missing and cannot be inferred, or the requested output range is impossible to determine.

## Method Library

Use these methods as a compact decision stack. Do not output the whole library; select the methods relevant to each look.

### 1. 电影美术设计语言

Use for turning script information into character and object styling:

- Read costume, makeup, props, and setting as one film-art language that serves script, character, action, atmosphere, and visual effect.
- For costume, judge role interpretation, era language, identity as symbol, regional/cultural cues, abstraction or symbolic entry points, and individualized design.
- For makeup/hair, judge personal factors, social factors, environmental factors, makeup type, and overall control across the character's arc.
- For props, judge props as character function, script information, silent visual language, atmosphere-building means, and action-bound objects.
- Keep character modeling and scene modeling unified; do not let wardrobe, makeup, or props detach from the production-design world.

### 2. 银幕世界的空间造型 / 银幕影像的造型艺术

Use for total visual modeling:

- Treat costume, makeup, props, set dressing, color, light, and space as a coordinated "总体造型" system.
- Judge character-space relations: how clothing, hairstyle, carried objects, and body state belong to a location, class system, power relation, culture, or psychological space.
- Use costume and objects to reveal identity, personality, class, history, emotional pressure, and relation to the environment.
- Check color, material, value, and texture unity across people, objects, and space.

### 3. Production Design for Screen / Jane Barnwell Method Position

Use only at verified high-level principle unless the source text is available:

- Treat environment, objects, color, texture, and character surroundings as visual storytelling.
- Ask what information the audience can read from the character's clothing, personal objects, room objects, and material world without dialogue.
- Make props and wardrobe carry story information, not unrelated decoration.
- Keep the character's objects and clothing consistent with the world system designed by production design.

### 4. The Visual Story / Bruce Block

Use for visual structure:

- Analyze costume and props through space, line, shape, tone/value, color, movement, and rhythm.
- Use contrast and affinity to control visual hierarchy, unity, conflict, and emotional intensity between characters.
- Track whether color/value/shape should stay stable, intensify, collapse, warm up, cool down, fracture, or simplify with the story.
- Let props and costume silhouettes create readable focus without contradicting the scene.

### 5. FilmCraft: Costume Design

Use for professional costume judgment:

- Start from repeated script reading, director intention, character truth, actor body/performance, research, budget, and practical production limits.
- Research the world of the character with visual references, real clothing behavior, and occupational or cultural details.
- Prefer fittings, prototypes, and real material behavior over purely decorative sketches when realism matters.
- Maintain flexibility and alternate options; do not force a single "beautiful" idea when the actor, action, budget, or story rejects it.
- Costumes should reveal the character and support the actor, not call attention to themselves without narrative purpose.

### 6. Costuming for Film: The Art and the Craft

Use for design language and film workflow:

- Treat costume as narrative, symbol, and expression.
- Design for performer, world of script, set/location, camera, and shooting process.
- Use color, line, shape, texture, drape, durability, and media limitations as practical design variables.
- Use script breakdowns, scene/character breakdowns, crossplots, wardrobe continuity pages, set books, aging/distressing, multiples, stunt doubles, and photo documentation when continuity matters.
- Check whether fabrics wrinkle, reflect, distort, crush, or fail under movement, close-up, lighting, weather, stunts, or long shooting days.

### 7. Costume Design 101

Use for department logic and execution:

- Break down the script by scene, character, day/night, location, costume changes, repeated looks, altered looks, stunt/weather/multiple needs, and background requirements.
- Separate the "look" decision from the practical route: rental, purchase, build, alteration, dyeing, distressing, maintenance, return, and wrap.
- Make every costume change legible in a chronological/cast breakdown; do not invent changes without story, schedule, action, or continuity reason.
- Consider budget, sourcing, departmental responsibilities, meetings, and collaboration with other departments.

### 8. The Costume Designer's Handbook / Ingham-Covey Method Position

Use at verified high-level principle unless the source text is available:

- Analyze script, character, period, class, occupation, social rules, research needs, and collaboration requirements before writing costume details.
- Translate text into costume statements: what the character knows about themself, what others read from them, and what the world permits them to wear.
- Do not cite specific book details unless they are present in the current context.

### 9. The Prop Building Guidebook

Use for prop logic and build plausibility:

- Distinguish hand/action props, set props, costume props, personal props, consumables, hero props, stunt versions, and practical props.
- Every prop must have a function: actor action, story information, character identity, world realism, symbolic meaning, or scene atmosphere.
- Specify material, scale, weight, surface finish, durability, safety, repairability, storage, and whether it must work under close-up, stunt, weather, food/blood/liquid, or repeated use.
- Use aging, distressing, paint, texture, and wear patterns to show history of use; avoid objects that look newly bought unless the story requires that.

## Runtime Workflow

Run these steps internally. Do not expose long reasoning.

1. Normalize input into the required structure.
2. Inherit existing decisions:
   - If character-setting output exists, keep character编号, name, face, age, body type, base temperament, and any forbidden portrait changes.
   - If style-setting output exists, keep overall color, material, value, texture, and visual style direction.
   - If era/region is specified, obey it; if unspecified, infer conservatively from the text.
3. Split costume/makeup/prop change nodes using:
   - time change
   - location change
   - identity/status change
   - emotion change
   - class or power relationship change
   - battle, escape, ritual, work, daily life, performance, travel, illness, injury, disguise, or ceremony
   - psychological turning point
   - important prop appearing, changing hands, being damaged, or disappearing
4. Build wardrobe continuity per character:
   - Decide whether a scene requires a new look, repeated look, or altered look.
   - Give every change a narrative or production reason.
   - Track dirt, sweat, rain, dust, blood, fading, tearing, burns, repairs, missing pieces, and duplicates.
   - Keep identity, class, occupation, psychology, era, region, and art style consistent.
5. Build makeup and hair logic:
   - Decide daily/no-makeup, stylized beauty, stage/performance, special identity, injury, illness, fatigue, aging, disguise, ritual, fantasy, or effects makeup.
   - Make hair express personality, job, period, class, and current physical state.
   - Keep the base face, age, and body unchanged unless the story explicitly requires transformation.
6. Build prop logic:
   - Identify personal/carry props, functional/action props, set-function props, narrative-key props, symbolic props, and costume props.
   - Specify material, size, condition, wear, handling method, safety/practical version if needed, and relationship to character action.
   - Remove decorative props with no function, story information, symbol, or worldbuilding value.
7. Apply visual structure:
   - Color: hue, saturation, value, temperature, accent, contrast/affinity with other characters.
   - Line/shape: silhouette, vertical/horizontal/diagonal/broken lines, geometry/organic forms, softness/hardness.
   - Texture/material: fabric, leather, metal, plastic, wood, paper, dust, polish, fray, stains, scratches.
   - Rhythm: repeated motifs, gradual degradation, sudden rupture, simplified or overloaded detail.
8. Generate English image prompts:
   - Use established character base design for `[编号] [人物名称]`.
   - Write full-body costume, makeup, hair, and prop design prompts.
   - Keep background as `plain background` or `neutral studio background` unless the user asks for scene context.
   - Do not change face shape, age, body type, ethnicity, or base portrait.
   - Do not add unsupported fantasy, luxury, weapon, fashion-show, or fetish details.

## Character And Scene Numbering

- Preserve user-provided character numbers. If missing, create concise IDs such as `CF-1`, `CF-2`.
- Scene numbers must be `S-01`, `S-02`, `S-03`.
- If one scene has a major state shift, use `S-01A`, `S-01B`.
- Look ID format: `[人物编号]-Look-[场景编号]`, for example `CF-1-Look-S01`.
- Do not create a new Look only for visual variety. Create one only for narrative state, action, time, continuity, or production reason.

## Required Output Format

Every invocation must output exactly this structure.

````markdown
# 服化道设定指导输出

## 1. 场景 / 造型变化拆分

| 场景编号 | 剧情阶段 | 地点 / 时间 | 涉及人物 | 服化道变化原因 |
|---|---|---|---|---|

## 2. 人物服化道设定

### 【人物编号】人物名称

#### 【场景编号】场景名称 / Look 编号

Look 编号：人物编号-Look-场景编号

##### 服化道设定原因中文

- 剧情原因：
- 人物状态：
- 身份 / 阶层 / 职业：
- 情绪或心理变化：
- 与整体美术风格的关系：
- 与其他人物的视觉关系：

##### 服装设定中文

- 服装类型：
- 款式：
- 颜色：
- 材质：
- 版型：
- 新旧 / 磨损状态：
- 细节：
- 禁止出现的元素：

##### 化妆与发型设定中文

- 发型：
- 妆容：
- 皮肤 / 疲惫 / 伤痕 / 年龄状态：
- 是否需要特殊化妆：
- 与人物基础肖像的一致性要求：

##### 道具设定中文

- 随身道具：
- 功能道具：
- 象征性道具：
- 材质：
- 尺寸 / 使用方式：
- 磨损状态：
- 与剧情动作的关系：

##### 专业知识调用摘要

- 《书名》方法调用：本次使用了其中关于“某个专业原则”的方法，用于判断“该场景该人物的某个服化道设计”。
- 《书名》方法调用：本次使用了其中关于“某个专业原则”的方法，用于判断“该场景该人物的某个服化道设计”。
- 《书名》方法调用：本次使用了其中关于“某个专业原则”的方法，用于判断“该场景该人物的某个服化道设计”。

##### 直接用于生图的服化道设定 Prompt

```english
[full-body costume, makeup and props design prompt]
```

## 3. 输出自审

- 是否根据剧本划分了合理的服化道变化场景：[通过 / 需修正 + 简短原因]
- 每次换装是否有明确叙事理由：[通过 / 需修正 + 简短原因]
- 是否保持人物基础肖像一致：[通过 / 需修正 + 简短原因]
- 是否调用了至少一本服装设计书的方法：[通过 / 需修正 + 简短原因]
- 是否调用了电影美术 / 总体造型方法：[通过 / 需修正 + 简短原因]
- 是否调用了道具或视觉结构方法：[通过 / 需修正 + 简短原因]
- 是否明确了服装、化妆、发型、道具：[通过 / 需修正 + 简短原因]
- 是否说明了颜色、材质、磨损状态：[通过 / 需修正 + 简短原因]
- 生图 prompt 是否可直接使用：[通过 / 需修正 + 简短原因]
- 是否存在未经剧本支持的过度设计：[通过 / 需修正 + 简短原因]
- 是否避免了只为了“好看”而设计：[通过 / 需修正 + 简短原因]
````

## Professional Knowledge Summary Rules

- Each look must list at least 3 method calls.
- Each look must include at least:
  - one costume design source, such as `FilmCraft: Costume Design`, `Costuming for Film`, `Costume Design 101`, or `The Costume Designer's Handbook` when available;
  - one film art / total visual modeling source, such as `电影美术设计语言`, `银幕世界的空间造型`, or `银幕影像的造型艺术`;
  - one prop or visual-structure source, such as `The Prop Building Guidebook` or `The Visual Story`.
- Do not list a source merely for prestige. Tie every method call to a specific design judgment in that look.
- If a source is unavailable in the active context, say so only when the user specifically asks about sources; otherwise use available verified methods and avoid false claims.

## Prompt Writing Rules

English prompt must:

- Be English only.
- Start with or include `Use the established character base design for [编号] [人物名称]`.
- Be suitable for full-body costume / makeup / hair / prop design.
- State costume type, cut, silhouette, color, material, texture, condition, dirt/wear/damage, hair, makeup, skin/fatigue/injury state, and props.
- Keep the character's existing face, age, body type, and base temperament.
- Use `plain background` or `neutral studio background` unless the user requests a scene.
- Be easy to combine with a base character prompt.
- Avoid unsupported glamour, couture, armor, weapons, ritual elements, fantasy accessories, logos, or status symbols.

## Quality Rules

1. Costume, makeup, hair, and props must serve character, story, era, scene, action, and emotion.
2. Do not design a fashion show unless the script requires fashion, performance, ceremony, fantasy display, or status spectacle.
3. Props must have functional, narrative, symbolic, or worldbuilding purpose.
4. Makeup and hair must match age, identity, health, class, period, region, job, and current state.
5. Every costume change must preserve continuity or explain why continuity breaks.
6. Inherit character IDs, names, face shape, body type, and base temperament from character-setting output.
7. Inherit color, material, value, texture, and style direction from style-setting output.
8. Mark insufficient information conservatively instead of inventing unsupported details.
9. Keep the fixed output format.
