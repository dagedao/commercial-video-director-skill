# 背景音乐（BGM）与音频提示词约束规范

本手册用于 Phase 7（以及 Phase 0/2 声画预规划），确保建筑与商业空间宣传片产出的背景音乐风格精准、纯净可用、无版权风险且便于后期剪辑合轨。

---

## 一、全片声音架构原则（分轨解耦）

1. **BGM 轨与环境音效轨严格分离**：
   - **背景音乐轨（AI 音乐模型生成）**：只输出纯净器乐演奏，绝不在音乐提示词里写入“脚步声、翻页声、车声、开门声、会议室人声底噪”等拟音，避免把杂音烧死进音乐里导致剪辑无法控制音量。
   - **环境音效与拟音轨（独立素材或视频原声/后期分轨）**：微风、石材脚步声、感应门气流、闸机轻刷滴声、精装本落桌声、纸页轻翻声、远距车流声作为独立音效层按时间轴精准叠加，并在剪辑阶段对 BGM 做柔和动态压低（Ducking）。
2. **默认纯器乐红线**：
   - 建筑与商业空间效果图宣传片默认**强制纯器乐**（如 API 参数 `make_instrumental: true`），提示词内明确声明 `instrumental only, no vocals, no humming, no choir, no speech`，杜绝意外人声破坏高端空间质感。
   - 仅当 Phase 0 立项明确需要旁白配音或歌曲人声时，才启用人声轨并单独设计词曲与口型/留白时长。

---

## 二、商业建筑宣传片 BGM 情绪曲线设计

根据成片总时长与空间叙事幕次，将全片音乐划分为清晰的情绪演进段，并在提示词中按时间逻辑顺序表达：

| 幕次阶段 | 典型画面场景 | 推荐配器与织体 | 情绪与动态控制 |
|---|---|---|---|
| **第一幕：晨光定场（前 20%）** | 建筑外观、门厅入场、晨光立面 | 独奏毛毡钢琴（`solo felt piano`）+ 温润大提琴长音（`warm sustained cello`） | 清透、克制、建立高端空间秩序感 |
| **第二幕：秩序推进（20%–55%）** | 大堂前行、智慧闸机、办公与会议互动 | 现代室内弦乐轻快顿弓脉冲（`crisp chamber strings spiccato pulse`）+ 细腻拨弦 | 稳健明快、有现代金融/科技推进力，但不急躁 |
| **第三幕：午后呼吸（55%–70%）** | 茶水区、解压角、材质微距特写 | 弦乐短暂退隐，回归清澈空灵的独奏钢琴或柔和大提琴呼吸段 | 松弛温润、形成张弛对比 |
| **第四幕：高潮收束（70%–100%）** | 挑高空间/高管办公/屋顶全景/品牌收口 | 弦乐群层层渐强（`soaring violins & rich orchestral strings`），尾声回落至单音共鸣钢琴和弦自然衰减 | 大气昂扬、温暖自豪，结尾干脆留有自然余韵 |

---

## 三、音频生成提示词强制约束清单

每次编写音乐生成参数（如 Suno / 平台音乐模型）前，逐条核对以下 6 项硬约束：

1. **精确速度（BPM）与调式**：
   - 商业建筑/金融/园区宣传片推荐 **`78–92 BPM`**（既显沉稳大气又有自然推进感），优先暖调大调（如 `warm D major` / `G major` / `A major`），避免过慢拖沓（`<65 BPM`）或电子舞曲化过快（`>120 BPM`）。
2. **严禁违和风格元素**：
   - 显式规避：重金属失真、轰鸣 EDM 低音炮（`heavy dubstep/trap drops`）、吵闹摇滚鼓组、悲伤哀婉小调、廉价电子合成器铃声。
3. **版权安全词清洗**：
   - **严禁出现**具体作曲家姓名（如 Hans Zimmer、Max Richter、久石让）、知名影视原声名称或客户具体商标名称；全部改用音乐学客观术语描述编制、技法与氛围。
4. **参数字段规范示例（可直接复用改编）**：
   - `make_instrumental`: `true`
   - `tags`（英文精炼风格标签，聚焦器乐与氛围）：
     `neoclassical cinematic, luxury architecture film score, solo felt piano, warm cello, modern chamber strings, subtle rhythmic spiccato, uplifting orchestral climax, refined, warm morning light, 84 bpm, instrumental only`
   - `gpt_description_prompt`（分段演进描述）：
     `Neoclassical cinematic architectural film score for a prestigious modern headquarters showcase, 84 BPM, warm D major, strictly instrumental with no vocals or humming. Opens with intimate solo felt piano and warm cello evoking morning clarity, builds into crisp modern chamber strings with a subtle rhythmic spiccato pulse, softens mid-way into a sunlit solo piano breathing interlude, then swells steadily with soaring violins and lush orchestral strings into an uplifting rooftop finale, ending gracefully on a single resonant piano chord with clean natural decay.`
5. **时长冗余与尾音约束**：
   - 产出音乐长度应比成片总时长多出 **10%–15%**（便于剪辑卡点与淡入淡出），且结尾必须有自然衰减和弦，避免音乐在最高潮处被硬截断。
6. **计费审批与技术质检闭环**：
   - **审批门禁**：提交音乐生成前，必须先向用户展示音乐模型、版本、纯器乐开关、`tags`、完整提示词、预估单价与当前余额，获批后单次提交。
   - **出片校验**：下载音频后使用 `ffprobe` 核验时长、采样率（建议 `>= 44.1kHz`）、立体声双声道与码率，检查是否出现意外人声泄漏、爆音削波或情绪突变；确认合格后，将音频文件与同名提示词 `.txt` 同步归档至项目输出目录、上传画布资源库并登记至 `制作台账.md`。
