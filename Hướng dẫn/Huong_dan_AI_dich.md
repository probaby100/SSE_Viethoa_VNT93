# The Elder Scrolls V: Skyrim Special Edition — AI Translation Guide & Localization Bible (Locked Official Canon v2)

> **Status:** **Locked Official Canon `v2`** finalized via Bước 3 (`/grill-me`) from [Quy_trinh.md](file:///c:/Users/tuyen/OneDrive/Desktop/13%20The%20Elder%20Scrolls%20V%20Skyrim%20Special%20Edition/Quy_trinh.md) (Supreme Blueprint), [Bao_cao_khao_sat_ky_thuat_Buoc2.md](file:///c:/Users/tuyen/OneDrive/Desktop/13%20The%20Elder%20Scrolls%20V%20Skyrim%20Special%20Edition/Bao_cao_khao_sat_ky_thuat_Buoc2.md), UESP / Creation Kit Wiki / Skyrim Fandom, and `/learn` cross-project standards.  
> **Mandatory for Bước 4 (`/goal` + `/swarm`):** Every Worker (`Neon High`) MUST strictly obey every rule below without deviation. **ONLY the Queen (`Neon Extra High`)** may modify `Thu_vien_thuat_ngu_AI.json` or re-sync `Thu_vien_thuat_ngu.xlsx`.

---

## 1. Architecture, Scope & `/swarm` Governance (Technical Core — EN)

- **Target Title & Binary:** *The Elder Scrolls V: Skyrim Special Edition / Anniversary Edition* (`SkyrimSE.exe` **v1.7.104.0**, Creation Engine x64, DX11 + Scaleform GFx).
- **Base Game (STRICTLY 100% READ-ONLY):** `d:/The Elder Scrolls V Skyrim Special Edition` (`352` files guarded by `verify_readonly.py --check`).
- **Active Workspace:** `c:/Users/tuyen/OneDrive/Desktop/13 The Elder Scrolls V Skyrim Special Edition`
- **Locked Full Corpus Scope (Bước 4):** **100% of all 80 localized plugins + Scaleform UI = `99,622` unique lookup keys**:
  - **5 Core ESMs** (`Skyrim.esm`, `Update.esm`, `Dawnguard.esm`, `HearthFires.esm`, `Dragonborn.esm` = `89,897` bindings)
  - **75 Anniversary Edition Creation Club plugins** (`_ResourcePack.esl` + `74` `cc*.esm`/`cc*.esl`, including *Survival Mode*, *Fishing*, *Backpacks*, *Camping*, *Saints & Seducers*, *Rare Curios* = `8,864` bindings)
  - **Scaleform UI** (`Interface/translate_english.txt` = `861` `$Key` strings)
  - **Runtime USSEP & Modular Support:** Load-Order override priority automatically honors `Unofficial Skyrim Special Edition Patch.esp` and any user-added packs in `Modules/`.
- **Runtime RAM Delivery (`Quy_trinh.md` Phần 2 & 3):**
  - Core plugin: `Data/SKSE/Plugins/SkyrimViLocalizer.dll` (dual-mode: SKSE64 Plugin + optional standalone zero-SKSE `winhttp.dll` proxy) + 4 LZ4-compressed `SVH1` dictionaries (`dict_dialogue.bin`, `dict_items_skills.bin`, `dict_books_quests.bin`, `dict_ui_gmst.bin`).
  - **2 Locked Scaleform Vector Font Presets (2K/4K `DefineFont3`, preserving all 9 rune/icon fonts byte-for-byte):**
    1. **Preset 1 (`Original_VN`):** Authentic Skyrim `Futura Condensed` (Light/Medium/Bold) + `SkyrimBooks_Gaelic` + `SkyrimBooks_Handwritten_Bold` + `Eurostile` extended with all `134/134` Vietnamese NFC vector glyphs.
    2. **Preset 2 (`BeVietnamPro`):** Unified crisp `Be Vietnam Pro` across UI, Subtitles, and Printed Books (`$SkyrimBooks` = `BeVietnamPro-Regular`), with `BeVietnamPro-Italic` for handwritten notes/journals (`$HandwrittenFont`).
  - **Unique Lookup Key Format:** `PluginName|0xLocalFormID|SubrecordIndex` (e.g., `Skyrim.esm|0x101AEA|RESP_1`, `Skyrim.esm|0x012EB7|FULL`, `Skyrim.esm|0x0D4F45|GMST_sPronounMale`) or `Scaleform|$Key`.
  - **Mandatory 6-Branch Output Schema (per entry):**
    ```json
    {
      "Skyrim.esm|0x00013BB9|RESP_1": {
        "m_100": "Này anh bạn, trông anh không giống người ở Whiterun hay quanh Mộ Thác Hoang này.",
        "f_100": "Này cô bạn, trông cô không giống người ở Whiterun hay quanh Mộ Thác Hoang này.",
        "nb_100": "Này lữ khách, trông bạn không giống người ở Whiterun hay quanh Mộ Thác Hoang này.",
        "m_50": "Này anh bạn, trông anh không giống người ở Whiterun hay quanh Bleak Falls Barrow này.",
        "f_50": "Này cô bạn, trông cô không giống người ở Whiterun hay quanh Bleak Falls Barrow này.",
        "nb_50": "Này lữ khách, trông bạn không giống người ở Whiterun hay quanh Bleak Falls Barrow này."
      }
    }
    ```
    *(For pure UI / items / spells / `TARGET_NPC_SCENE` entries with zero player-gender variation, `m_100 == f_100 == nb_100` and `m_50 == f_50 == nb_50`; `pack_skyrim_dict.py` automatically deduplicates identical strings in the UTF-8 pool.)*
- **`/swarm` Governance (Step 4):**
  - **Queen (Coordinator / Master QA):** Locked strictly to **Neon Extra High** (`gemini-4-neon-xhigh`). **ONLY the Queen** may modify `Thu_vien_thuat_ngu_AI.json` and run `sync_glossary_xlsx.py`.
  - **Workers (Translators / Verifiers):** Locked strictly to **Neon High**. Workers MUST NEVER edit `Thu_vien_thuat_ngu_AI.json`; if a glossary definition conflicts with real dialogue context, submit a `GLOSSARY_ESCALATION` note (`term_en`, `lookup_key`, `observed_context`, `proposed_change`) to the Queen.
- **Two-Layer Style Architecture (Inherited via `/learn`):**
  - **Layer 1 (Universal Core):** Crisp spoken Vietnamese cadence (`~1.05–1.13×` EN character length in dialogue), UTF-8 NFC, modern Vietnamese tone placement (`hóa`, `thủy`, `tòa`, `khóa`), straight double quotes `"..."` (never `« »`), logical punctuation outside single quotes (`'.` / `',`), zero self-censorship of source profanity/grit, zero Gen-Z/Facebook memes, hard-ban universal MT clichés (`chết tiệt`, `quái gì`, `cái quái`, `quái nào`, `"một cách + adj"` calques, repetitive `"của bạn"`), pure System UI always addresses the player as **`bạn`**.
  - **Layer 2 (Universe Style Profile — `tamriel_elder_scrolls`):** Nordic-Imperial High/Dark Mythic Fantasy. Strictly isolated from secular/noir profiles (*Disco Elysium*, *Shadowrun*): eliminates bureaucratic MT `viên` (*viên lính gác* → *lính gác*), while **permitting context-sensitive epic/reverent `vị` / `Ngài` / `Lãnh chúa` / `Đức`** for Jarls, High Kings, Nine Divines, Daedric Princes, Greybeards, and Dragonborn — never wuxia, xianxia, Đông-y, or Chinese-court clichés (`tại hạ, các hạ, đạo hữu, bằng hữu, bổn tọa, tiểu nhân, đa tạ, phàm trần, nhân thế, thiên hạ, trẫm, hoàng thượng, thánh chỉ, phu quân, quả phụ, tiểu thư, cô nương, tỷ muội, đồng môn, đồng đạo, đệ tử, môn đồ, tu luyện, linh lực, nội lực, kết giới, thang thuốc, linh dược, dược dịch, bảo trọng, cáo từ, yết kiến, diện kiến, đắc tội, thất lễ, mạo muội, khả dĩ, thiết nghĩ, vô phương, chư thần, Đệ Nhất/Nhị/Tam/Tứ`).

---

## 2. Golden Context Rules: Dialogue Chains, `Target != Player` & 3-Way Gender (EN + VI)

### 2.1. Sequential Graph Translation & `HOSTILITY_FLIP` Lock
1. Always read the entire linked block (`QUST` → `DIAL` → ordered `INFO` via `PNAM` → linked `TCLT` topics) BEFORE translating line 1.
2. Inspect all metadata fields provided in the extraction payload: `speaker`, `speaker_sex`, `voice_types`, `races`, `factions`, `locations`, `quest_edid`, `target_type`, `emotion`, `emotion_value`, `hostility_flip`, and `pc_sex_cond`.
3. **Strict Pronoun Lock:** If turn 1 uses a friendly/civil pair (`tôi – anh/cô/bạn`), turn 2 MUST NOT abruptly flip to `tao – mày` UNLESS `hostility_flip == true` (Combat/Detection/Taunt/Crime subtype, `IsInCombat`/`GetCrimeGold`, or explicit betrayal/confrontation in the script).
4. **Missing Listener Context:** For isolated barks/rumors lacking listener info, use a neutral register matching the speaker's persona (e.g., Hold Guard: `tôi – anh/cô/bạn`; Bandit: `tao – mày` or `ta – ngươi`).

### 2.2. `Target != Player` (`TARGET_NPC_SCENE` — `4,156` verified `INFO` records)
- **GOLDEN RULE (`Quy_trinh.md` Phần 4.1.2):** Whenever `target_type == "NPC_SCENE"` (two NPCs talking to each other in a `SCEN`), **NEVER** split 2nd-person pronouns (`anh / cô / bạn`) according to the Player's gender!
  - Translate strictly according to the relationship between the two speaking NPCs (`Ralof` ↔ `Lokir`, `Delphine` ↔ `Esbern`, `Balgruuf` ↔ `Irileth`), keeping `m_100 == f_100 == nb_100` (and `m_50 == f_50 == nb_50`).
  - **Exception:** If two NPCs talk *about* the Player in the **3rd person** (`"He's the Dragonborn"` / `"She escaped Helgen"`), branch the 3rd-person reference across `m_` (`anh ta / gã / hắn`), `f_` (`cô ta / ả`), and `nb_` (`người đó / lữ khách ấy / vị Long Nhân ấy`).

### 2.3. Locked Three-Way Player Gender Branching (`m_` / `f_` / `nb_`)
- Over **99.49%** of Skyrim's `42,180` `INFO` lines do NOT branch by `GetIsSex(Player)` (`only 217` do). Our RAM engine resolves `PlayerCharacter::GetActorBase()->GetSex()` or `PronounOverride = Auto | Male | Female | NonBinary` live:
  - **Player Choices (`DIAL:FULL` / `INFO:PROMPT`):** Default to crisp, grounded **`tôi`** across civil conversation (`tôi – anh/chị/cô/ông/bà/bạn` with peers; `tôi – ngài / Lãnh chúa` with superiors). Escalate to **`ta – ngươi`** ONLY on `[Intimidate]` threats, confronting Dragons/Daedra/mortal enemies, or **`tao – mày`** when trading insults with bandits.
  - **Subordinates & Military Escorts (`Lydia`, `Irileth`, `Hold Guards` once Thane, faction subordinates):** Address Male (`m_`), Female (`f_`), and Non-Binary (`nb_`) Dragonborn uniformly with dignified **`ngài` / `Thane`** (NEVER archaic/sappy *"phu nhân"* for Female warriors!).
  - **`m_` (Male Dragonborn — Peer / Civilian):** `anh`, `cậu`, `anh bạn`, `ông bạn`, `thưa ngài`, `chàng trai`, 3rd-person `anh ấy / gã / hắn`.
  - **`f_` (Female Dragonborn — Peer / Civilian):** `cô`, `chị`, `cô bạn`, `cô gái`, `thưa ngài`, 3rd-person `cô ấy / cô ta / ả`.
  - **`nb_` (Non-Binary / Gender-Neutral Dragonborn):** `bạn`, `lữ khách`, `người bạn đường`, `chiến binh`, `ngài / Thane`, `Long Nhân`, 3rd-person `người đó / lữ khách ấy / vị Long Nhân ấy`.
  - **Dragons & Daedric Princes:** Always **`ta – ngươi / Dovahkiin`** across all 3 branches (`m == f == nb` unless explicit gendered noun appears).
  - **System UI Rule (Zero Exception):** Menus, loading screens (`LSCR`), tutorials, HUD prompts (`GMST`), item/spell/perk descriptions, quest objectives (`OBJ_*`), and `Scaleform|$Key` strings MUST ALWAYS address the player as **`bạn`**.

---

## 3. Locked Dual-Edition Boundary Matrix (`Dịch 100%` vs `Dịch 50%`)

| Category | `Dịch 100%` (`*_100` — Locked v2) | `Dịch 50%` (`*_50` — Locked v2) | Vietnamese Example (`100%` vs `50%`) |
| :--- | :--- | :--- | :--- |
| **Personal Names & Nord Clan Surnames** | **Keep 100% original English** for ALL personal names AND compound Nord/clan surnames (`Ulfric Stormcloak`, `Galmar Stone-Fist`, `Eorlund Gray-Mane`, `Olfrid Battle-Born`, `Maven Black-Briar`, `Kodlak Whitemane`, `Farengar Secret-Fire`, `Balgruuf`, `Lydia`, `Serana`, `Paarthurnax`, `Miraak`) | Keep 100% English | `100%`: *"Galmar Stone-Fist đang đứng cạnh Ulfric Stormcloak."*<br>`50%`: *"Galmar Stone-Fist đang đứng cạnh Ulfric Stormcloak."* |
| **Descriptive Epithets (`the ...`)** | **Translate descriptive epithets** (`Jarl Balgruuf the Greater` → `Lãnh Chúa Balgruuf Vĩ Đại`, `Aela the Huntress` → `Nữ Thợ Săn Aela`, `Elisif the Fair` → `Elisif Kiều Diễm`, `M'aiq the Liar` → `M'aiq Kẻ Nói Dối`, `World-Eater` → `Kẻ Nuốt Thế Giới`) | Keep 100% English (`Jarl Balgruuf the Greater`, `Aela the Huntress`, `Alduin the World-Eater`) | `100%`: *"Alduin, Kẻ Nuốt Thế Giới, đã trở lại."*<br>`50%`: *"Alduin, the World-Eater, đã trở lại."* |
| **9 Hold Capitals, Proper Towns & Realms** | **Keep 100% original English** (`Whiterun`, `Solitude`, `Windhelm`, `Riften`, `Markarth`, `Winterhold`, `Falkreath`, `Morthal`, `Dawnstar`, `Riverwood`, `Helgen`, `Ivarstead`, `Rorikstead`, `Sovngarde`, `Solstheim`, `Haafingar`, `Hjaalmarch`, `Jorrvaskr`, `Skuldafn`) — compound Hold names use `Lãnh Địa Whiterun` | Keep 100% English (`Whiterun`, `Whiterun Hold`, `Riverwood`, `Solitude`, `Sovngarde`) | `100%`: *"Tôi vừa rời Helgen để tới Riverwood và Whiterun."*<br>`50%`: *"Tôi vừa rời Helgen để tới Riverwood và Whiterun."* |
| **Descriptive Landmarks, Palaces, Barrows & Inns** | **Translate cleanly into natural, modern head-initial Vietnamese** (`Bleak Falls Barrow` → `Mộ Thác Hoang`, `Throat of the World` → `Yết Hầu Thế Giới`, `High Hrothgar` → `Đỉnh Cao Hrothgar`, `Dragonsreach` → `Điện Bẫy Rồng`, `Blue Palace` → `Cung Điện Xanh`, `Palace of the Kings` → `Cung Điện Các Vị Vua`, `Eastmarch` → `Vùng Biên Đông`, `Labyrinthian` → `Thành Mê Cung`, `Sky Haven Temple` → `Đền Bến Trời`, `Northwatch Keep` → `Pháo Đài Canh Bắc`, `The Bannered Mare` → `Quán Trọ Ngựa Đeo Cờ`, `The Ratway` → `Đường Cống Chuột`, `Soul Cairn` → `Nghĩa Địa Linh Hồn`, `Skyforge` → `Lò Rèn Bầu Trời`) | Keep 100% English with **ZERO bilingual tautologies** (`Bleak Falls Barrow`, `Throat of the World`, `Dragonsreach`, `Blue Palace`, `The Ratway`) | `100%`: *"Đường lên Mộ Thác Hoang tuyết phủ dày đặc."*<br>`50%`: *"Đường lên Bleak Falls Barrow tuyết phủ dày đặc."* |
| **Core Titles & Factions** | Locked canonical translations: `Dragonborn` → `Long Nhân` (`Dovahkiin` stays `Dovahkiin`), `Jarl` → `Lãnh chúa`, `High King` → `Đại Vương`, `Housecarl` → `Cận Vệ`, `Thane` → **`Thane`** (kept!), `Stormcloaks` → **`Quân Stormcloak`** (or `Nghĩa Quân Stormcloak`), `Imperial Legion` → `Quân Đoàn Đế Chế`, `The Companions` → `Hội Chiến Hữu`, `Greybeards` → `Các Bậc Râu Xám`, `The Blades` → `Hội Lưỡi Kiếm`, `Dark Brotherhood` → `Hội Anh Em Bóng Tối`, `Thieves Guild` → `Hội Đạo Chích`, `East Empire Company` → `Công Ty Đông Đế Chế` | Keep English titles & factions (`Dragonborn`, `Jarl`, `Thane`, `Housecarl`, `Stormcloaks`, `Imperial Legion`, `Companions`, `Greybeards`, `Dark Brotherhood`, `Thieves Guild`) | `100%`: *"Quân Stormcloak phục kích ở hẻm núi."*<br>`50%`: *"Stormcloaks phục kích ở hẻm núi."* |
| **Races, Divines & Daedric Princes** | Keep proper deity/Daedra names (`Akatosh`, `Talos`, `Mara`, `Azura`, `Hermaeus Mora`, `Molag Bal`, `Khajiit`, `Argonian`); translate generic descriptors cleanly (`Nine Divines` → `Cửu Thần`, `Daedric Prince` → `Hoàng Tử Daedra`, `High Elf` → `Tiên Thượng Đẳng`, `Dark Elf` → `Tiên Bóng Tối`, `Wood Elf` → `Tiên Rừng`) | Keep English canon race/deity terms (`Nord`, `Altmer`, `Dunmer`, `Khajiit`, `Argonian`, `Nine Divines`, `Daedric Prince`) | `100%`: *"Cầu Cửu Thần phù hộ bạn."*<br>`50%`: *"Cầu Nine Divines phù hộ bạn."* |
| **Thu'um Shouts & Dovahzul** | **ALWAYS keep Dovahzul spoken words verbatim** (`Fus Ro Dah`, `Wuld Nah Kest`, `Yol Toor Shul`, `Joor Zah Frul`, `Dovahkiin`, `Thu'um`); translate English Shout titles crisply (`Unrelenting Force` → `Cuồng Lực Bất Khuất`, `Whirlwind Sprint` → `Lướt Gió Lốc`, `Fire Breath` → `Hơi Thở Lửa`, `Dragonrend` → `Xé Rồng`, `Become Ethereal` → `Hóa Hư Ảo`, `Aura Whisper` → `Thì Thầm Sinh Mệnh`, `Dragon Aspect` → `Hiện Thân Rồng`, `Soul Tear` → `Xé Toạc Linh Hồn`) | Keep both Dovahzul words AND English Shout titles (`Fus Ro Dah`, `Unrelenting Force`, `Whirlwind Sprint`) | `100%`: *"Học được Cuồng Lực Bất Khuất."*<br>`50%`: *"Học được Unrelenting Force."* |
| **Skills, Perks, Spells, Items, Potions** | Translate 100% (`One-Handed` → `Vũ Khí Một Tay`, `Destruction` → `Hủy Diệt`, `Speech` → `Tài Ăn Nói`, `Iron Sword` → `Kiếm Sắt`, `Daedric Sword` → `Kiếm Daedra`, `Dwarven` → `Dwemer`, `Glass` → `Pha Lê Malachite`, `Ebony` → `Đá Đen`, `Health / Magicka / Stamina` → `Máu / Pháp Lực / Thể Lực`; 4 bậc thuốc: `Potion` → `Thuốc`, `Draught` → `Thuốc Cô Đặc`, `Philter` → `Thuốc Tinh Chế`, `Elixir` → `Thuốc Thượng Hạng`) | Keep English gameplay/item/skill/perk/spell names (`One-Handed`, `Destruction`, `Iron Sword`, `Daedric Sword`, `Health`, `Magicka`, `Stamina`) | `100%`: *"Kiếm Sắt gây thêm 20% sát thương."*<br>`50%`: *"Iron Sword gây thêm 20% sát thương."* |
| **Ordinary Lowercase Spoken Words** | Translate naturally | **MUST ALSO translate naturally into Vietnamese!** Never leave everyday words (`sword`, `shield`, `guard`, `king`, `dragon`, `magic`, `gold`, `blood`, `war`, `tavern`, `mountain`) untranslated inside spoken sentences unless referencing an exact item/skill name! | `50%` ✅: *"Hắn là một chiến binh cừ khôi."*<br>`50%` ❌: *"Hắn là một warrior cừ khôi."* |
| **Hygiene (Zero Leaks)** | **0** `(EnglishTerm)` parentheticals in prose | **0** bilingual tautologies (`Thành Whiterun City` ❌ → `Whiterun` ✅; `Kiếm Daedric Sword` ❌ → `Daedric Sword` ✅; `Hội Thieves Guild` ❌ → `Thieves Guild` ✅) | Hard QA failure if violated. |

---

## 4. Technical Tag Safety, Vietnamese SVO Transposition & Book Drop-Caps (100% Strict — EN + VI)

### 4.1. Immutable Creation Engine Tags (NEVER translate, rename, reorder attribute syntax, or drop)
1. **Quest & Dynamic Text Replacement Tags (`ck.uesp.net`):**
   - `<Alias=Name>` and lowercase `<alias=name>` (`1,015` uses)
   - `<Alias.ShortName=Name>` (`170` uses), `<Alias.Race=Name>` (e.g., `<Alias.Race=Player>`)
   - `<Alias.Pronoun=Name>`, `<Alias.PronounCap=Name>`, `<Alias.PronounObj=Name>`, `<Alias=Name.PronounObj>`, `<Alias.PronounPos=Name>`, `<Alias.PronounPosObj=Name>`, `<Alias.PronounRef=Name>`, `<Alias.PronounInt=Name>`
   - `<Global=VarName>` (`370` uses), `<BaseName>` (`12` uses), `<BribeCost>` & `<bribecost>` (`55` uses)
2. **Spell / Magic Effect / Perk Numeric Highlight Tags:**
   - `<mag>` (`583` uses — dynamic magnitude), `<dur>` (`397` uses — dynamic duration), `<area>`
   - **Fixed Numeric Highlight Tags (`<5>`, `<8>`, `<10>`, `<15>`, `<20>`, `<25>`, `<30>`, `<50>`, `<60>`, `<75>`, `<100>`, etc.):** Creation Engine renders numbers inside `<N>` in bold bright white in Perk/Effect cards. **NEVER remove the angle brackets!**
     - EN: `There is a <25>% chance of creating a duplicate potion when using your alchemy skill.`
     - VI (`100%`): `Có <25>% tỷ lệ tạo ra thêm một bình thuốc khi bạn pha chế bằng kỹ năng Giả Kim.`
     - VI (`50%`): `Có <25>% tỷ lệ tạo ra thêm một bình thuốc khi bạn pha chế bằng kỹ năng Alchemy.`
3. **Scaleform Book HTML & Pagination:**
   - `[pagebreak]` (`1,657` uses) and `<pagebreak>` (`11` uses)
   - `<p align='center'>`, `<p align='left'>`, `<p align='right'>`, `</p>`, `<div align=...>`, `</div>`
   - `<font face='$HandwrittenFont'>`, `<font face='$SkyrimBooks'>`, `<font size='20'>`, `</font>` *(Preserve Bethesda's vanilla typo `<font face'$HandwrittenFont'>` verbatim whenever present in source so strict tag-parity checks pass cleanly.)*
   - `<b>`, `</b>`, `<i>`, `</i>`, `<u>`, `</u>`, `<br>`, `<BR>`, `<br/>`, `\r\n`, `\n`
4. **`printf` & Scaleform UI Format Tokens:**
   - `%s`, `%d`, `%.0f`, `%.1f`, `%i` — keep exact count, type specifiers, and vararg order.

### 4.2. Locked `GMST sPronoun*` Table & Mandatory Vietnamese SVO Transposition
Because Creation Engine shares ONE global `GMST sPronoun*` table across both allied NPCs (`Jarl`, `Victim`, `Steward`) and hostile Radiant targets (`Brute`, `Bandit`), **`GMST sPronoun*` is locked to versatile neutral-polite values**:
- `sPronounMale` = **`"anh ấy"`**, `sPronounFemale` = **`"cô ấy"`**
- `sPronounObjMale` = **`"anh ấy"`**, `sPronounObjFemale` = **`"cô ấy"`**
- `sPronounPosMale` / `sPronounPosObjMale` = **`"của anh ấy"`**, `sPronounPosFemale` / `sPronounPosObjFemale` = **`"của cô ấy"`**
- `sPronounRefMale` / `sPronounIntMale` = **`"chính anh ấy"`**, `sPronounRefFemale` / `sPronounIntFemale` = **`"chính cô ấy"`**

When English places `<Alias.Pronoun*>` before a noun or in a double-object verb phrase, **you MUST restructure the Vietnamese clause**:

| English Pattern (Source) | Broken Calque (❌ FORBIDDEN) | Restructured Natural Vietnamese (✅ MANDATORY) |
| :--- | :--- | :--- |
| `remind <Alias.PronounObj=Brute> of <Alias.PronounPosObj=Brute> obligations.` | `nhắc <Alias.PronounObj=Brute> về <Alias.PronounPosObj=Brute> nghĩa vụ.` ❌ | `nhắc <Alias.PronounObj=Brute> nhớ đến nghĩa vụ <Alias.PronounPosObj=Brute>.` (*"nghĩa vụ của anh ấy / cô ấy"* ✅) |
| `As I look into <Alias.PronounPosObj=Player> eyes` | `Khi tôi nhìn vào <Alias.PronounPosObj=Player> đôi mắt` ❌ | `Khi tôi nhìn vào đôi mắt <Alias.PronounPosObj=Player>` (*"đôi mắt của anh ấy / cô ấy / người đó"* ✅) |
| `Show <Alias.PronounObj=Steward> <Alias=Evidence>` | `Cho xem <Alias.PronounObj=Steward> <Alias=Evidence>` ❌ | `Đưa <Alias=Evidence> cho <Alias.PronounObj=Steward> xem` ✅ |
| `the <Alias.Race=Player> called <Alias=Player>` | `tên <Alias.Race=Player> gọi là <Alias=Player>` | `kẻ thuộc tộc <Alias.Race=Player> mang tên <Alias=Player>` ✅ |
| `before <Alias.Pronoun=Player> reaches Solstheim` (`nb_` runtime) | Binary male/female forced by engine `GetSex()` | Keep `<Alias.Pronoun*=Player>` intact in JSON; `SkyrimViLocalizer.dll` automatically rewrites `<Alias.Pronoun*=Player>` → `người đó / của người đó / chính người đó` whenever `PronounOverride = NonBinary`! |

### 4.3. Locked Illuminated Book Drop-Cap Rule (`474` uses of `Illuminated_Letters/X_letter.png`)
- `Skyrim - Textures5.bsa` ships all 26 ASCII drop-cap PNGs `a_letter.png` .. `z_letter.png` (NO Vietnamese diacritics!).
- **Mandatory Rules:**
  1. Non-letter illustrations (`DBHand.png`, maps, Shadowmarks, arcane scribblings): keep `<img ...>` 100% verbatim.
  2. For `Illuminated_Letters/<X>_letter.png` followed immediately by a word tail: begin the Vietnamese opening sentence with a natural word whose **first letter is an unaccented ASCII letter `A–Z`** (NEVER split `Đ`, `Ă`, `Â`, `Ê`, `Ô`, `Ơ`, `Ư`, or accented vowels like `Á/Ấ/Ở`!) and set `<X>_letter.png` to that exact ASCII letter (e.g., `M_letter.png` → `<img src='img://Textures/Interface/Books/Illuminated_Letters/N_letter.png'>hiều người từng nghe...` renders cleanly as **[N]hiều người từng nghe...**).

---

## 5. Phong Cách Ngôn Ngữ Tamriel & Ma Trận Xưng Hô Chính Thức (Locked v2)

### 5.1. Nguyên tắc Văn phong & 4 Tầng Giọng nói (T1 – T4)
- **Tự nhiên, dễ hiểu cho người Việt 20 tuổi (Cấm triệt để Hán-Việt cổ & kiếm hiệp — v1.2.0):** Mạch văn gãy gọn, sống động, bỏ sạch cấu trúc dịch word-by-word. Tuyệt đối tránh:
  - *Kiếm hiệp / tu tiên / Đông y:* `tại hạ, các hạ, đạo hữu, bằng hữu, bổn tọa, tiểu nhân, đa tạ, tỷ muội, đồng môn, đồng đạo, đệ tử, môn đồ, tiền bối, môn phái, giang hồ, nữ hiệp, đại hiệp, lãng khách, tu luyện, nội lực, linh lực, kết giới, đoạt phách, thang thuốc, linh dược, dược dịch, huyết long tẩm bổ`.
  - *Cung đình Á Đông / gia quyến cổ trang:* `trẫm, hoàng thượng, thánh chỉ, bẩm báo, lĩnh mệnh, lão gia, đại nhân, tỳ nữ, cô nương, tiểu thư, phu quân, quả phụ, thê thiếp, hiền thê, phụ thân, trưởng tử`.
  - *Xã giao & hư từ Hán-Việt cổ:* `bảo trọng, cáo từ, yết kiến, diện kiến, thỉnh giáo, đắc tội, thất lễ, mạo muội, hành thích, tửu quán, lộ phí, thương nghị, bố cáo, khả dĩ, thiết nghĩ, vô phương, vãng lai, tương trợ, dương thế, trần gian, phàm trần, nhân thế, thiên hạ, vạn vật, chư thần`, đại từ ngôi 3 cổ `y`, và số thứ tự `Đệ Nhất / Đệ Nhị / Đệ Tam / Đệ Tứ...` (dùng `Đế Chế Thứ Nhất`, chữ số La Mã `III`, hoặc `Thợ Săn Trưởng`).
  - *Tên ghép Hán-Việt tối nghĩa / ngược trật tự:* Luôn ưu tiên trật tự **Danh từ chính + Định ngữ thuần Việt** (`Rồng Máu / Rồng Băng / Rồng Cổ Đại / Rồng Thượng Cổ / Rồng Tôn Kính / Rồng Huyền Thoại`, `Tiên Thượng Đẳng / Tiên Bóng Tối / Tiên Rừng`, `Pháp Sư Lửa / Băng / Sét`, `Chúa Tể Tử Vong Draugr`, `Tư Tế Tử Thần Cổ Đại`, `Kẻ Săn Tri Thức`, `Điện Bẫy Rồng`, `Cung Điện Xanh`, `Đại Sảnh Trăng Cao`, `Lò Rèn Bầu Trời`, `Vùng Biên Đông`, `Đá Đen`, `Dwemer`).
  - *Calque dịch máy:* `chết tiệt, quái gì, cái quái, quái nào, một cách [tính từ]`.
- **T1 — Hoang dã / Thô ráp / Cướp bóc:** Cướp đường (Bandits), Forsworn, tù nhân, lính say rượu. Ngắn gọn, sỗ sàng, giữ nguyên độ gắt và chửi thề của nguyên tác (`khốn kiếp`, `chết bầm`, `mẹ kiếp`, `đồ rác rưởi`).
- **T2 — Đời thường / Hài hước / Thực dụng:** Dân làng Riverwood, chủ quán trọ, thương nhân, lính gác các thành (Hold Guards), Thieves Guild. Đời thực, có duyên, giữ trọn nét châm biếm khô khốc kiểu Nord (*"Hồi trước tôi cũng là nhà mạo hiểm như anh, cho đến khi ăn một mũi tên vào đầu gối."*).
- **T3 — Trang trọng / Quân kỷ / Học thuật / Đặc thù Chủng tộc:**
  - *Quân đoàn Đế Chế (Tullius, Rikke)*: Kỷ luật, gọn ghẽ kiểu La Mã – quân sự.
  - *Các Lãnh chúa (Jarl) & Quý tộc (Balgruuf, Elisif, Ulfric)*: Đĩnh đạc, mang âm hưởng sử thi Bắc Âu.
  - *Học viện Winterhold (Tolfdir, Savos Aren, Neloth)*: Học thuật mạch lạc (Neloth kiêu ngạo, khinh khỉnh).
  - ***Chủng tộc Khajiit (J'zargo, Ri'saad, Kharjo, M'aiq):*** **Bắt buộc giữ lối xưng ngôi thứ 3 đặc trưng** (*"Khajiit này có hàng nếu bạn có vàng"*, *"J'zargo chỉ mang được chừng này thôi"*).
- **T4 — Cổ xưa / Thần thoại / Cổ ngữ Rồng & Daedra:** Paarthurnax, Alduin, Arngeir (Các Bậc Râu Xám), các Hoàng Tử Daedra (Hermaeus Mora, Meridia, Molag Bal, Sheogorath), kinh văn Cuộn Thư Cổ Đại & Sovngarde. Hùng tráng, trầm cổ, xen từ *Dovahzul* nguyên gốc (`Dovahkiin`, `Thu'um`, `Yol`, `Pah`) sáng nghĩa.

### 5.2. Ma trận Xưng hô Chính thức (Locked v2)

| Nhân vật / Nhóm (Speaker) | Vai trò & Tính cách | Xưng hô với Dragonborn (Thân thiện / Trung lập — `m` / `f` / `nb`) | Khi `HOSTILITY_FLIP` | Ghi chú bắt buộc |
| :--- | :--- | :--- | :--- | :--- |
| **Dragonborn (Player)** | Nhân vật chính (Nam / Nữ / Phi nhị nguyên) | **Mặc định xưng `tôi`**: Với dân thường/đồng đội `tôi – anh/chị/cô/ông/bà/bạn`; với Jarl/Tướng/Bề trên `tôi – ngài / Lãnh chúa`. | `ta – ngươi` (khi `[Intimidate]` / đối đầu Rồng, Daedra, kẻ thù sống còn) hoặc `tao – mày` (với cướp cỏ) | Tuyệt đối không dùng `ta` sáo rỗng khi nói chuyện bình thường với dân làng hay đồng đội. |
| **Ralof** (Nam, Nord) | Chiến binh Quân Stormcloak ở Riverwood, bộc trực, ấm áp | `tôi – anh bạn / anh` (`m`) · `tôi – cô bạn / cô` (`f`) · `tôi – bạn / lữ khách` (`nb`) | `tao – mày` / `ta – ngươi` | Khi nói với **Lokir** trên xe ngựa (`Target != Player`): giữ đồng nhất 3 nhánh (`tôi – cậu / tên trộm`). |
| **Hadvar** (Nam, Nord) | Lính Đế Chế lương thiện, điềm đạm | `tôi – anh` (`m`) · `tôi – cô` (`f`) · `tôi – bạn` (`nb`) | `ta – ngươi` | Xưng hô chuẩn mực, có chút áy náy ở Helgen. |
| **Lãnh Chúa Balgruuf Vĩ Đại** (Nam) | Jarl xứ Whiterun — khôn ngoan, phóng khoáng, uy nghiêm | `ta – anh / bạn` (`m`) · `ta – cô / bạn` (`f`) · `ta – bạn / lữ khách` (`nb`); sau khi phong Thane gọi `Thane` | `ta – ngươi` | Gần gũi kiểu thủ lĩnh Bắc Âu, không sến kiểu vua chúa cung đình Á Đông. |
| **Lydia & Các Cận Vệ (Housecarls)** | Cận Vệ trung thành do Jarl ban cho Thane | **Đồng nhất cả 3 nhánh (`m` / `f` / `nb`):** `tôi – ngài / thưa Thane` (tuyệt đối KHÔNG dùng `phu nhân`!) | `ta – ngươi` | Giữ sắc thái hơi khô khan đặc trưng của Lydia: *"Tôi thề sẽ gánh vác gánh nặng của ngài..."* |
| **Ulfric Stormcloak** (Nam) | Jarl Windhelm, thủ lĩnh Quân Stormcloak — hùng biện, kiêu hãnh | `ta – anh / chiến hữu` (`m`) · `ta – cô / chiến hữu` (`f`) · `ta – bạn / chiến hữu` (`nb`) | `ta – ngươi` | Giọng hiệu triệu sử thi, hào sảng, không chợ búa. |
| **Tướng Tullius** (Nam, Imperial) | Thống tướng Quân Đoàn Đế Chế — thực dụng, kỷ luật | `tôi / ta – anh / binh sĩ` (`m`) · `tôi / ta – cô / binh sĩ` (`f`) · `tôi / ta – bạn / binh sĩ` (`nb`) | `ta – ngươi` | Ngắn gọn, sắc lạnh kiểu tướng La Mã. |
| **Arngeir & Các Bậc Râu Xám** | Các tu sĩ Đạo Tiếng Nói tại Đỉnh Cao Hrothgar | `ta / chúng ta – Long Nhân / ngươi` (trang nghiêm) hoặc `ta – con` khi truyền đạo (đồng nhất cả 3 nhánh) | `ta – ngươi` | Trầm cổ, trang nghiêm, không dùng từ tu tiên kiếm hiệp. |
| **Paarthurnax / Alduin / Rồng & Daedra** | Rồng cổ đại & Hoàng Tử Daedra | **Đồng nhất cả 3 nhánh:** `ta – ngươi / Dovahkiin` | `ta – ngươi` | Giữ nguyên từ *Dovahzul* nối nghĩa mượt đúng nguyên tác. |
| **Delphine & Esbern** | Thành viên cuối cùng của Hội Lưỡi Kiếm | Delphine: `tôi – anh/cô/bạn` (thẳng thắn, đa nghi). Esbern (già): `tôi – anh/cô/bạn` hoặc `ta – cậu/cô/bạn`. | `tôi – kẻ phản bội` / `ta – ngươi` | Phân biệt rõ sự cứng rắn của Delphine và nét học giả già của Esbern. |
| **Serana** (Nữ, Ma Cà Rồng cổ) | Con gái Lãnh Chúa Harkon (Dawnguard) — thông minh, dí dỏm | `tôi – anh` (`m`) · `tôi – chị / cô / bạn` (`f`) · `tôi – bạn` (`nb`) | `tôi – anh/cô/bạn` lạnh nhạt / `ta – ngươi` | Nhịp đồng hành gần gũi, tin cậy dần theo tuyến truyện. |
| **Lãnh Chúa Harkon / Miraak** | Phản diện chính Dawnguard / Dragonborn | `ta – ngươi` (ngạo mạn, bề trên) | `ta – ngươi` | Tuyệt đối không dùng `mày/tao` chợ búa. |
| **Neloth** (Nam, Dunmer) | Đại pháp sư Nhà Telvanni — lập dị, kiêu ngạo | `ta – ngươi / anh bạn` (`m`) · `ta – ngươi / cô gái` (`f`) · `ta – ngươi / trợ lý` (`nb`) | `ta – ngươi` | Coi Long Nhân như trợ lý tập sự; giữ trọn nét hài châm biếm. |
| **Kodlak Whitemane** (Nam, lão tướng) | Harbinger của Hội Chiến Hữu — hiền minh, nhân hậu | `ta – cậu / chàng trai` (`m`) · `ta – cô / cô gái` (`f`) · `ta – bạn trẻ / chiến binh` (`nb`) | `ta – ngươi` | Giọng bậc cha chú đáng kính. |
| **Brynjolf** (Nam, Nord) | Thủ lĩnh thực tế của Hội Đạo Chích — lanh lợi, thân thiện | `tôi – cậu em / anh bạn` (`m` — *"lad"*) · `tôi – cô em / cô bạn` (`f` — *"lass"*) · `tôi – bạn / đồng đội` (`nb`) | `tao – mày` | Giữ đúng sắc thái thân mật kiểu *"lad/lass"* của Brynjolf. |
| **Astrid / Cicero** (Hội Anh Em Bóng Tối) | Thủ lĩnh lạnh lùng / Gã hề điên trung thành với Mẹ Đêm | Astrid: `tôi – anh/cô/bạn` (mềm mà sắc). Cicero: **luôn tự xưng `Cicero`** (ngôi 3 điên rồ!), gọi Player `Người Lắng Nghe / bạn thân`. | `ta – ngươi` / `tao – mày` | Không bao giờ làm mất lối nói tự xưng `Cicero` đầy kịch tính. |
| **Khajiit (J'zargo, Kharjo, Ri'saad)** | Chủng tộc người mèo du mục | Tự xưng `Khajiit này` hoặc tên riêng (`J'zargo`, `Kharjo`), gọi Player `anh bạn / cô bạn / bạn` | `Khajiit này – ngươi` | Bắt buộc giữ lối nói ngôi thứ 3 đặc trưng của Khajiit. |
| **Lính Gác Thành (Hold Guards)** | Lính tuần tra 9 Lãnh địa | `tôi – anh/cô/bạn` (dân thường) · `tôi – ngài / Thane` (sau khi phong Thane, đồng nhất cả 3 nhánh!) | `tao – mày` / `đứng lại, tên tội phạm!` | Giữ nét đời thường, châm biếm kiểu Bắc Âu. |
| **Cướp Đường / Forsworn** | Kẻ địch ngoài đường | `tao – mày` | `tao – mày` | Thô ráp, dứt khoát, không hoa mỹ. |

---

## 6. Bước 4 (`/goal` + `/swarm`) — Quy Trình Thực Thi, Checkpoint & Kiểm Định Bắt Buộc (EN)

### 6.1. Sharded Translation Wave Order (`99,622` Locked Keys)
1. **Wave 1 — Core UI, `GMST` & `Scaleform|$Key` (`3,972` keys):** Lock all menus, HUD prompts, system tooltips (`bạn`), and the neutral-polite `GMST sPronoun*` table first.
2. **Wave 2 — Items, Weapons, Armor, Spells, Magic Effects, Perks, Shouts, NPCs & Locations (`31,016` keys):** Enforce `Thu_vien_thuat_ngu_AI.json` 100% and feed new canon names back via Queen-only glossary updates.
3. **Wave 3 — Main Quest, Civil War, Guilds, Holds & Side Quests Dialogue (`54,291` keys):** Partition strictly by **Quest (`QUST`) / Hold / `DIAL` chains** (NEVER split a `DIAL -> PNAM -> TCLT` conversation chain across different workers!).
4. **Wave 4 — Quests Journals/Objectives, Loading Screens & Books (`10,350` keys):** Enforce `Illuminated_Letters` ASCII initial rule, `[pagebreak]` parity, and `<Alias.Pronoun*>` SVO transposition.
5. **Wave 5 — 75 Anniversary Edition Creation Club Plugins (`8,864` keys embedded across Waves 1–4 or dedicated AE batch):** Guarantee 100% zero untranslated English popups (*Survival Mode*, *Fishing*, *Backpacks*, *Saints & Seducers*, *The Cause*, *Ghosts of the Tribunal*).

### 6.2. Worker Batch Checklist & Checkpoint Discipline (Mandatory After EVERY Batch)
1. **Checkpoint File:** Track every completed batch in `C:/Users/tuyen/.gemini/antigravity/scratch/skyrim_se_ram_mod/build/swarm_checkpoint.json` (`batch_id`, `status`, `entry_count`, `qa_passed`, `sha256`, `timestamp`) so interrupted runs resume cleanly with zero duplicate or lost work.
2. **Glossary Authority:** Workers (`Neon High`) MUST read `Thu_vien_thuat_ngu_AI.json` read-only. On any context mismatch, post `GLOSSARY_ESCALATION` to the Queen (`Neon Extra High`), who alone updates `Thu_vien_thuat_ngu_AI.json` and runs `sync_glossary_xlsx.py`.
3. **Mandatory Post-Batch QA Gate:** Immediately after EVERY batch finishes, run automated JSON/UTF-8 NFC/tag-parity/cliché/tautology/`TARGET_NPC_SCENE` validation (`qa_smoke_validator.py` / batch QA validator) before marking the batch `done` in `swarm_checkpoint.json`.
4. **Final Assembly Gates:** Before shipping final `Khung_RAM_Release\` / `Thư mục Việt Hóa\`, pack all 4 `dict_*.bin` via `pack_skyrim_dict.py`, sync `Thu_vien_thuat_ngu.xlsx`, and require `100% PASS` on all 5 gates (`test_harness.exe`, `test_imgui_check.exe`, `verify_swf_fonts.py`, full corpus QA validator, and `verify_readonly.py --check`).
