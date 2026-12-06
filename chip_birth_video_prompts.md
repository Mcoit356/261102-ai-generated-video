# 《晶片的誕生》影片與運鏡提示詞（S01–S50）

## 使用說明

- 圖片檔：chip_birth_image_prompts.md，這裡的首幀、尾幀名稱和圖片標題一致。
- 生成模式：Flow 的 Frames to Video（首幀＋尾幀）。每支影片的首幀是該鏡的圖，尾幀是下一鏡的圖。
- 介面只有單張首幀時：只放首幀，提示詞最後的 Ends on 就是尾幀的描述。
- 聲音：每個提示詞都要求只留環境音，沒有人聲、旁白、音樂。音樂在剪映另外加。
- 長度：7 秒的鏡頭生成 8 秒，在剪映用變速約 1.14 倍壓成 7 秒，不要裁掉結尾，否則和下一鏡接不上。
- 拆成 a、b 兩段的鏡頭（S07、S12、S18、S24、S29），各生成 4 秒，中間共用標題幀，在剪映接起來。S24 成片只有 7 秒，兩段接好後變速約 1.14 倍。
- 參考圖只用在影片階段。建議用在手機、矽錠、晶圓、晶片這幾種要保持外觀的物件。若介面不能同時使用首尾幀與參考圖，優先用首尾幀。
- 標題字：含標題的段落已要求不要重畫字，字還是歪的就改在剪映疊字。

## 容易失敗的鏡頭與備案

- S06、S07a：沙聚成字、風吹散後變成沙丘，轉換很大。生硬時，S07a 只做風吹散，場景切換改用 S06 結尾放大。
- S04：手從沙裡拿起手機。失敗時把手移出畫面，只讓手機亮起。
- S22：原子排列是示意，模型常畫不準，失敗就改成純光點排列。
- S34：錫滴和電漿，結構容易錯。失敗時只保留紫色閃光，不拍錫滴。
- S46：倒飛回顧很難一次到位。備案是用剪映把前面做好的 S28、S23、S09 素材倒放、連接起來。

## 開場

**S01**｜S01 夜城 → S02 機房走廊

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：推近、下降，穿窗

```
Subject motion: None, the city itself is the subject.
Environmental motion: Light haze drifts, city lights twinkle softly, thin streaks of traffic light move along the streets.
Camera movement: Continuous slow push-in and descent toward one large windowed building, passing through its glass window into the interior.
Motion speed: Slow and smooth, gently accelerating as it reaches the window.
Ends on: The data center corridor with a steel door at the far end.
Audio: Ambient sound only, low city hum fading into a server hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S02**｜S02 機房走廊 → S03 門

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：直線推進到門前

```
Subject motion: None.
Environmental motion: Blue indicator lights blink gently, thin mist drifts near the floor.
Camera movement: Steady forward dolly down the center of the corridor, server racks sliding past on both sides, stopping close to the steel door.
Motion speed: Slow and steady.
Ends on: Close view of the slightly ajar steel door with golden light in the gap.
Audio: Ambient sound only, low server hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S03**｜S03 門 → S04 沙地與手機

成片 8 秒｜生成 8 秒｜運鏡：推開門、穿出、降到沙面

```
Subject motion: The steel door swings fully open and golden daylight floods in.
Environmental motion: Dust motes float in the light beam, warm wind pushes sand across the threshold.
Camera movement: Forward dolly through the doorway into the open air, then tilting down and lowering to sand level.
Motion speed: Slow, easing into the light.
Ends on: Low angle at the sand surface with a smartphone half-buried.
Audio: Ambient sound only, server hum fades out, wind rises. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S04**｜S04 沙地與手機 → S05 亮起的螢幕

成片 8 秒｜生成 8 秒｜運鏡：低角度環繞，再推向螢幕

```
Subject motion: A hand lifts the smartphone out of the sand, sand slides off the screen, the tablet and laptop nearby light up one after another.
Environmental motion: Wind blows fine sand across the surface.
Camera movement: Slow low-angle orbit around the hand and phone, then a gentle push-in toward the screen.
Motion speed: Slow.
Ends on: Close-up of the glowing smartphone screen.
Audio: Ambient sound only, soft wind with a faint electronic hum as the screens light up. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S05**｜S05 亮起的螢幕 → S06 晶片與光點

成片 8 秒｜生成 8 秒｜運鏡：推進螢幕、穿過玻璃

```
Subject motion: The screen glows brighter and brighter.
Environmental motion: Sand grains slide off the edges of the phone.
Camera movement: Push-in toward the screen, passing through the glass into the device, arriving at a macro view of the chip.
Motion speed: Slow at first, smoothly accelerating through the glass.
Ends on: Macro of a tiny chip with golden light points rising from its surface.
Audio: Ambient sound only, wind fading into a rising electronic tone. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S06**｜S06 晶片與光點 → S07 標題幀（沙聚成標題）

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：拉遠並向下俯視

```
Subject motion: The golden light points rise, then turn into golden grains that fall like sand and settle into a circular wafer outline with the title formed beneath it.
Environmental motion: Faint light dust drifts.
Camera movement: Slow pull-back and tilt-down, ending in a top-down view of a dark glossy black mirror surface.
Motion speed: Slow and graceful.
Ends on: Top-down view of sand forming a wafer outline and the Chinese title.
Audio: Ambient sound only, soft sand pouring sound. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

## 第一章 原料

**S07a**｜S07 標題幀（沙聚成標題） → S07 章節幀（沙地刻字）

生成 4 秒（與下一段合成 8 秒）｜運鏡：上升拉遠，風吹散

```
Subject motion: A gust of wind sweeps across the surface and scatters the sand title.
Environmental motion: Sand grains blow away across the frame.
Camera movement: Fast crane-up and pull-back as the dark surface opens into a wide field of golden dunes.
Motion speed: Moderate, accelerating with the wind.
Ends on: Wide aerial view of dunes with giant carved letters in the sand.
Audio: Ambient sound only, gust of wind. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S07b**｜S07 章節幀（沙地刻字） → S08 兩種沙

生成 4 秒（與下一段合成 8 秒）｜運鏡：向下俯衝

```
Subject motion: None.
Environmental motion: Wind softens the edges of the carved letters, sand streams across the dunes.
Camera movement: Camera pitches downward and dives toward the sand surface, ending in a close top-down view.
Motion speed: Fast at first, then decelerating.
Ends on: Top-down view of sand split into a muddy half and a pure white half.
Audio: Ambient sound only, wind. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S08**｜S08 兩種沙 → S09 石英礦區

成片 8 秒｜生成 8 秒｜運鏡：沿白砂橫移

```
Subject motion: None.
Environmental motion: A gentle breeze moves fine grains, tiny dust drifts.
Camera movement: Slow lateral tracking shot gliding from the muddy half over the dividing line toward the white sand, lifting slightly to reveal the white dune.
Motion speed: Slow.
Ends on: A white sand dune rising into a pale quartz outcrop and quarry wall.
Audio: Ambient sound only, soft wind. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S09**｜S09 石英礦區 → S10 石英原石

成片 8 秒｜生成 8 秒｜運鏡：沿岩壁上掠，再推近原石

```
Subject motion: Distant machinery moves slowly.
Environmental motion: Dust drifts in the morning light.
Camera movement: Low sweeping crane-up along the white quartz wall, then a push-in toward a single raw quartz crystal chunk.
Motion speed: Slow.
Ends on: Close-up of a translucent raw quartz crystal chunk.
Audio: Ambient sound only, distant machinery rumble and wind. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S10**｜S10 石英原石 → S11 矽氧晶格

成片 8 秒｜生成 8 秒｜運鏡：推進穿過晶面

```
Subject motion: Light shifts inside the crystal, tiny inclusions glitter.
Environmental motion: None.
Camera movement: Slow push-in to the crystal surface, passing through it into the interior where an atomic lattice appears.
Motion speed: Slow and steady.
Ends on: Schematic lattice of blue silicon atoms and red oxygen atoms.
Audio: Ambient sound only, soft low tone. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S11**｜S11 矽氧晶格 → S12 傳送帶入爐

成片 8 秒｜生成 8 秒｜運鏡：後退，原子變砂粒

```
Subject motion: The atom spheres gently rotate and settle, then turn into sand grains riding a conveyor belt.
Environmental motion: Soft glow fades into industrial light.
Camera movement: Slow pull-back out of the lattice into an industrial plant, ending as the conveyor reaches a furnace mouth.
Motion speed: Slow.
Ends on: Sand pouring from the end of the conveyor into a huge arc furnace mouth.
Audio: Ambient sound only, low tone turning into a conveyor hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

## 第二章 還原＆提純

**S12a**｜S12 傳送帶入爐 → S12 標題幀（熔液刻字）

生成 4 秒（與下一段合成 8 秒）｜運鏡：跟著落下入爐

```
Subject motion: Sand and carbon pour into the arc furnace.
Environmental motion: Orange glow intensifies, dust swirls.
Camera movement: Camera follows the falling material down into the furnace.
Motion speed: Moderate.
Ends on: Orange molten silicon surface with light streaks forming the Chinese title.
Audio: Ambient sound only, deep furnace roar. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S12b**｜S12 標題幀（熔液刻字） → S13 熔液傾瀉

生成 4 秒（與下一段合成 8 秒）｜運鏡：下移，跟熔液流出

```
Subject motion: The light-streak title melts back into the molten flow, which begins to pour out of the tap hole.
Environmental motion: Sparks fly, heat haze ripples.
Camera movement: Tilt-down and pull-back following the stream out of the furnace.
Motion speed: Moderate.
Ends on: Side view of a bright orange molten stream with sparks.
Audio: Ambient sound only, furnace roar, liquid pouring. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S13**｜S13 熔液傾瀉 → S14 凝固

成片 8 秒｜生成 8 秒｜運鏡：順流滑行

```
Subject motion: The molten stream pours into a mold.
Environmental motion: Sparks fly, heat distortion, slow-motion feel.
Camera movement: Slow tracking along the stream, ending low over the mold surface.
Motion speed: Slow motion.
Ends on: Orange surface cooling and darkening to metallic gray.
Audio: Ambient sound only, sizzling and low rumble. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S14**｜S14 凝固 → S15 管線與蒸餾塔

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：沿表面滑行

```
Subject motion: The surface cools from orange to gray, cracks, and breaks into small granules that start to flow.
Environmental motion: Red glow fades.
Camera movement: Slow low-angle slide over the surface, then following the granules into stainless steel piping.
Motion speed: Slow.
Ends on: Gray granules flowing into piping, distillation columns beyond.
Audio: Ambient sound only, crackling cooling metal turning into a cool mechanical hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S15**｜S15 管線與蒸餾塔 → S16 反應爐內矽棒

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：沿管線上升再下降到窗口

```
Subject motion: Granules travel along sealed piping.
Environmental motion: Cold mist drifts.
Camera movement: Camera follows the piping upward along tall distillation columns, then descends to a small reactor window.
Motion speed: Smooth and steady.
Ends on: View through the window of glowing silicon rods.
Audio: Ambient sound only, cold electronic hum and soft gas hiss. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S16**｜S16 反應爐內矽棒 → S17 高純多晶矽

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：推近，矽棒變成矽塊

```
Subject motion: Thin silicon rods slowly thicken as if in time-lapse, then merge into a bright polysilicon chunk in a gloved hand.
Environmental motion: Soft light halo pulses.
Camera movement: Slow push-in toward the glowing rods.
Motion speed: Slow.
Ends on: Gloved hand holding a chunk of polysilicon.
Audio: Ambient sound only, low reactor hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S17**｜S17 高純多晶矽 → S18 放入坩堝

成片 8 秒｜生成 8 秒｜運鏡：環繞，再跟著手向前

```
Subject motion: The gloved hand turns the chunk under the light, then moves forward to place chunks into a crucible.
Environmental motion: Cool clean light glints off the crystal surface.
Camera movement: Slow orbit around the hand, then a forward track following the hand.
Motion speed: Slow.
Ends on: Hand lowering polysilicon chunks into a quartz crucible.
Audio: Ambient sound only, quiet cleanroom ambience. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

## 第三章 生長

**S18a**｜S18 放入坩堝 → S18 標題幀（水氣刻字）

生成 4 秒（與下一段合成 8 秒）｜運鏡：橫移到觀察窗

```
Subject motion: The hand withdraws, the furnace closes, fog forms on the observation window, a finger wipes it to reveal the Chinese title.
Environmental motion: Orange glow behind the glass.
Camera movement: Slow lateral track to the window, then a gentle push-in.
Motion speed: Slow.
Ends on: Fogged window with the wiped Chinese title.
Audio: Ambient sound only, furnace hum and a soft squeak of a finger on glass. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S18b**｜S18 標題幀（水氣刻字） → S19 液面與籽晶

生成 4 秒（與下一段合成 8 秒）｜運鏡：穿過窗上的字推進

```
Subject motion: Behind the glass the silicon chunks melt into a silvery liquid surface.
Environmental motion: Orange glow intensifies.
Camera movement: Push-in through the window glass and the wiped text to the molten surface.
Motion speed: Slow.
Ends on: Silvery molten surface with a seed crystal rod above.
Audio: Ambient sound only, rising furnace hum. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S19**｜S19 液面與籽晶 → S20 籽晶觸液

成片 8 秒｜生成 8 秒｜運鏡：同機位緩降

```
Subject motion: The seed crystal rod descends slowly toward the surface.
Environmental motion: Soft ripples spread across the melt.
Camera movement: Almost static camera with a very slow push-in matching the first frame.
Motion speed: Very slow.
Ends on: Seed crystal touching the molten surface.
Audio: Ambient sound only, low hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S20**｜S20 籽晶觸液 → S21 矽錠成形

成片 8 秒｜生成 8 秒｜運鏡：隨拉晶緩緩上升

```
Subject motion: The seed crystal begins to rotate and rise, pulling up a thin neck of crystal.
Environmental motion: Steam drifts, orange glow below.
Camera movement: Camera tracks upward with the crystal in a slow crane-up.
Motion speed: Very slow.
Ends on: The crystal neck widening into the shoulder of an ingot.
Audio: Ambient sound only, soft mechanical rotation hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S21**｜S21 矽錠成形 → S22 多晶與單晶

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：環繞上升，再推進表面

```
Subject motion: The ingot grows thicker into a large silver-gray cylinder.
Environmental motion: Steam fades, light softens.
Camera movement: Slow upward orbit around the ingot, then a push-in on its surface texture, which resolves into a schematic.
Motion speed: Slow.
Ends on: Split macro frame, chaotic grains on the left and an ordered atomic lattice on the right.
Audio: Ambient sound only, quiet industrial hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S22**｜S22 多晶與單晶 → S23 矽錠升出

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：微距推進，再拉出

```
Subject motion: The chaotic grains slowly reorganize into the ordered lattice and the divider fades.
Environmental motion: Faint glow pulses.
Camera movement: Slow macro push-in, then a pull-back out of the lattice onto the ingot surface.
Motion speed: Slow.
Ends on: A finished ingot rising out of a furnace with steam.
Audio: Ambient sound only, soft electronic tone. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S23**｜S23 矽錠升出 → S24 研磨矽錠

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：拉遠、下降

```
Subject motion: The ingot rises out of the furnace.
Environmental motion: Steam drifts around it.
Camera movement: Slow pull-back and crane-down.
Motion speed: Slow.
Ends on: The ingot rotating on a grinding machine.
Audio: Ambient sound only, steam hiss and low hum. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

## 第四章 分割＆打磨

**S24a**｜S24 研磨矽錠 → S24 標題幀（雷射刻字）

生成 4 秒（與下一段合成 8 秒）｜運鏡：沿矽錠側面橫移

```
Subject motion: The ingot rotates on the grinder while a thin laser beam etches glowing Chinese text onto its side.
Environmental motion: Fine sparks and metal dust.
Camera movement: Slow lateral slide along the side of the ingot.
Motion speed: Slow.
Ends on: Glowing laser-etched title on the ingot.
Audio: Ambient sound only, grinding sound and laser buzz. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S24b**｜S24 標題幀（雷射刻字） → S25 金剛線鋸

生成 4 秒（與下一段合成 8 秒）｜運鏡：滑向端面，再推進

```
Subject motion: The glowing text fades, thin diamond wires descend toward the ingot end face.
Environmental motion: Fine sparks settle.
Camera movement: Smooth slide to the end face, then a push-in.
Motion speed: Moderate.
Ends on: End face with a grid of diamond wires about to cut.
Audio: Ambient sound only, whirring wire hum. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S25**｜S25 金剛線鋸 → S26 薄片滑落

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：微距推進，跟薄片落下

```
Subject motion: The diamond wires cut in, the first thin slice detaches and falls.
Environmental motion: Coolant sprays.
Camera movement: Macro push-in, then a tilt-down following the slice.
Motion speed: Moderate.
Ends on: Slices sliding down in a neat stack.
Audio: Ambient sound only, high-pitched wire hum and coolant spray. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S26**｜S26 薄片滑落 → S27 拋光

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：跟落下，轉為俯拍

```
Subject motion: Slices slide one after another onto a rotating polishing pad.
Environmental motion: Edges glint.
Camera movement: Tracks downward, then tilts to a top-down view.
Motion speed: Moderate.
Ends on: Top-down view of a polishing disk with flowing slurry.
Audio: Ambient sound only, soft sliding sounds. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S27**｜S27 拋光 → S28 鏡面晶圓

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：盤面慢下、上升

```
Subject motion: The pad slows and stops, slurry stills, a robotic arm descends and lifts a mirror wafer.
Environmental motion: Light reflections shift.
Camera movement: Slow crane-up from top-down to a side angle.
Motion speed: Slow.
Ends on: A robotic arm lifting a mirror-finish wafer with rainbow reflections.
Audio: Ambient sound only, mechanical whir slowing down. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

**S28**｜S28 鏡面晶圓 → S29 晶圓鏡面

成片 7 秒｜生成 8 秒，剪映變速約 1.14 倍壓成 7 秒｜運鏡：推進鏡面

```
Subject motion: The wafer slowly rotates, rainbow reflections shift.
Environmental motion: Light flickers across the surface.
Camera movement: Push-in until the mirror surface fills the frame.
Motion speed: Slow.
Ends on: Close-up of the wafer surface as a line of light begins to sweep.
Audio: Ambient sound only, clear soft tone. No speech, no narration, no dialogue, no music. No text, captions or logos.
```

## 第五章 光刻

**S29a**｜S29 晶圓鏡面 → S29 標題幀（光描出標題）

生成 4 秒（與下一段合成 8 秒）｜運鏡：橫移跟著光

```
Subject motion: A bright line of light sweeps across the wafer, leaving glowing lines that trace the Chinese title.
Environmental motion: Violet and amber reflections.
Camera movement: Slow lateral track following the light.
Motion speed: Moderate.
Ends on: Glowing title traced across the wafer.
Audio: Ambient sound only, rising electronic hum. No speech, no narration, no dialogue, no music. Keep the Chinese characters exactly as in the first and last frames, do not redraw or alter them. No other text, captions or logos.
```

**S29b**｜S29 標題幀（光描出標題） → S30 旋塗光阻

生成 4 秒（與下一段合成 8 秒）｜運鏡：拉遠上升，進黃光室

```
Subject motion: The glowing title fades, the wafer moves along a track and arrives at a spin coater.
Environmental motion: Yellow cleanroom light.
Camera movement: Slow pull-back and crane-up revealing a yellow-lit cleanroom.
Motion speed: Moderate.
Ends on
