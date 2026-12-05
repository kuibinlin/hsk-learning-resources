# HSK Learning Resources

The complete HSK vocabulary list as plain CSV files: 11,000 entries across levels 1 to 9, following the official syllabus published in November 2025.

Each entry has the word in simplified and traditional characters, pinyin, part of speech, English meaning, radical, frequency, four other transcription systems and measure words.

**On this page:** [Files](#files) · [A quick look](#a-quick-look) · [Columns](#columns) · [Reading the data](#reading-the-data) · [Where the data comes from](#where-the-data-comes-from) · [Good to know](#good-to-know) · [Licence and credits](#licence-and-credits)

## Files

Everything is in the [`vocabulary/`](vocabulary) folder.

| File | Level | Entries |
|---|---|---|
| [`hsk1.csv`](vocabulary/hsk1.csv) | 1 | 300 |
| [`hsk2.csv`](vocabulary/hsk2.csv) | 2 | 200 |
| [`hsk3.csv`](vocabulary/hsk3.csv) | 3 | 500 |
| [`hsk4.csv`](vocabulary/hsk4.csv) | 4 | 1,000 |
| [`hsk5.csv`](vocabulary/hsk5.csv) | 5 | 1,600 |
| [`hsk6.csv`](vocabulary/hsk6.csv) | 6 | 1,800 |
| [`hsk7-9.csv`](vocabulary/hsk7-9.csv) | 7–9 | 5,600 |
| [`hsk1-9.csv`](vocabulary/hsk1-9.csv) | all levels | 11,000 |

- Pick one level file, or use `hsk1-9.csv` to get everything in one file. It is the seven level files joined together, with the same columns.
- Levels 7 to 9 are one band in the syllabus, so they share one file.
- The files are UTF-8, comma-separated, with one header row. They open directly in Excel, Numbers and Google Sheets.

The [`reference/`](reference) folder holds a copy of the official syllabus PDF the data was built from.

## A quick look

A few columns from three entries:

| `index` | `level` | `simplified` | `pinyin` | `pos_en` | `meaning` | `frequency_zipf` | `classifiers_noun` | `classifiers_verb` |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 爱 | ài | verb | to love; to be fond of; to like; … | 5.86 | | |
| 357 | 2 | 花 | huā | verb | to spend (money, time) | 5.16 | | 次 |
| 358 | 2(6) | 花 | huā | noun/(adjective) | flower; blossom; … | 5.16 | 朵/束/盆 | |

## Columns

| Column | What it holds | Example |
|---|---|---|
| `index` | The entry's number in the syllabus, from 1 to 11,000. | `358` |
| `index_level` | The entry's number within its own level, starting at 1. | `58` |
| `level` | The HSK level. See [Levels in brackets](#levels-in-brackets). | `2(6)` |
| `simplified` | The word in simplified characters. | `花` |
| `traditional` | The word in traditional characters. | `花` |
| `pinyin` | Pinyin with tone marks, one syllable per character. | `huā` |
| `pos_en` | Part of speech in English. | `noun/(adjective)` |
| `pos_zh` | Part of speech as the syllabus prints it. | `名、（形）` |
| `meaning` | English meanings, separated by `; `. | `flower; blossom; …` |
| `radical` | The radical of the word's first character. | `艹` |
| `frequency_zipf` | How common the word is. Higher means more common. See [Frequency](#frequency). | `5.16` |
| `pinyin_numeric` | Pinyin with tone numbers (5 is the neutral tone). | `hua1` |
| `wade_giles` | Wade–Giles romanisation. | `hua¹` |
| `bopomofo` | Zhuyin (注音符號). | `ㄏㄨㄚ` |
| `gwoyeu_romatzyh` | Gwoyeu Romatzyh romanisation. | `hua` |
| `classifiers_noun` | Measure words for counting the noun, separated by `/`. | `朵/束/盆` |
| `classifiers_verb` | Measure words for counting the action, as in 去一**次**. | `次` |

## Reading the data

### Levels in brackets

Some words gain a new part of speech at a higher level. The syllabus marks this with brackets, and the brackets in `level` and in the part of speech match up in order.

| Word | `level` | `pos_en` | Read it as |
|---|---|---|---|
| 半 | `1(4)` | `numeral/(adverb)` | a numeral at level 1, and also an adverb from level 4 |
| 好 | `1(2)(4)` | `adjective/(adverb)/(verb)` | an adjective at level 1, an adverb from level 2, a verb from level 4 |

102 entries have a level in brackets. `7-9` means the 7–9 band.

### Parts of speech

`pos_en` is a direct translation of `pos_zh`. Both are empty for 496 entries where the syllabus gives no part of speech, mostly phrases and idioms.

| `pos_zh` | `pos_en` | | `pos_zh` | `pos_en` |
|---|---|---|---|---|
| 名 | noun | | 介 | preposition |
| 动 | verb | | 连 | conjunction |
| 形 | adjective | | 助 | particle |
| 副 | adverb | | 叹 | interjection |
| 代 | pronoun | | 拟声 | onomatopoeia |
| 数 | numeral | | 前缀 | prefix |
| 量 | measure word | | 后缀 | suffix |
| 数量 | numeral-measure word | | | |

### The same word on more than one row

The syllabus lists 99 words more than once, because they have different readings or different parts of speech. Examples are 花 "to spend" and 花 "flower", or 长 `cháng` and 长 `zhǎng`.

Each row has its own `index`, and carries the meaning and measure words for its own sense. So the list has 11,000 entries but 10,896 different written words.

### Frequency

`frequency_zipf` tells you how common a word is in everyday Chinese text. It uses the Zipf scale, where **a higher number means a more common word**.

| Value | Read it as | Example |
|---|---|---|
| 7 and above | among the most common words | 的 7.79 |
| 5–6 | very common | 爱 5.86 |
| 3–4 | ordinary vocabulary (most of the list) | 台风 4.33 |
| 1–2 | rare | 鹏程万里 1.32 |
| empty | no data for this word | 26 entries |

Technically, the value is the base-10 logarithm of how often the word appears per billion words.

### Measure words

- `classifiers_noun` lists the measure words used to count a noun, most typical first: 一**本**书, 一**朵**花.
- `classifiers_verb` lists the measure words used to count an action: 去一**次**, 看一**遍**.
- An empty cell is deliberate. Some words are not normally counted, such as names and time words (北京, 今天) and verbs of state or feeling (是, 喜欢).

3,575 entries have noun measure words and 3,016 have verb measure words.

## Where the data comes from

### The base: the official syllabus

The word list, its order and numbering, the levels, the pinyin and the parts of speech come from the vocabulary table (pages 80–354) of:

> 《HSK 考试大纲》 *Syllabus for the Chinese Proficiency Test*
> 中外语言交流合作中心 (Center for Language Education and Cooperation)
> Published November 2025, in effect from July 2026
> [Official PDF](https://hsk.cn-bj.ufileos.com/3.0/%E6%96%B0%E7%89%88HSK%E8%80%83%E8%AF%95%E5%A4%A7%E7%BA%B21219.pdf) · [copy in this repository](reference/hsk-syllabus-2025-11.pdf) (downloaded 5 December 2026)

The columns `index`, `index_level`, `level`, `simplified`, `pinyin` and `pos_zh` were checked cell by cell against that PDF.

### What was changed

- **Pinyin is split into syllables.** The syllabus writes `báitiān`; here it is `bái tiān`, one syllable per character. Hyphens and apostrophes are removed.
- **One reading is kept where the syllabus prints two.** 谁 is `shéi` (the syllabus prints shéi/shuí) and 熟 is `shú` (shú/shóu).
- **Numbers on repeated words are dropped.** The syllabus writes 花1 and 花2; here both are 花, told apart by `index`.
- **Brackets in the level are plain brackets.** `1（4）` becomes `1(4)`.
- **One file per level**, with `index_level` added.

### What was added

| Columns | Source |
|---|---|
| `pos_en` | Translated from the syllabus's `pos_zh`. |
| `traditional`, `meaning` | [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict), with corrections. |
| `radical`, `pinyin_numeric`, `wade_giles`, `bopomofo`, `gwoyeu_romatzyh` | Started from [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary), then matched to the syllabus pinyin and corrected against the rules of each system. |
| `frequency_zipf` | [wordfreq](https://github.com/rspeer/wordfreq) 3.1.1, which combines subtitles, Wikipedia, news, books and web text. |
| `classifiers_noun`, `classifiers_verb` | About a quarter of the noun measure words come from CC-CEDICT, with [Wiktionary](https://en.wiktionary.org) as a second reference. The rest, and all verb measure words, are the editor's judgement. |

## Good to know

- **Measure words are a learning aid.** Most were chosen by judgement, not taken from a published reference. Please report any you disagree with.
- **Meanings can be broader than the syllabus intends.** They come from a general dictionary, so a row may list several senses. Only the 99 repeated words have been narrowed to one sense per row, and the syllabus prints no meanings, so that choice is inferred from the part of speech and level.
- **Only the syllabus's readings are included.** Other readings of a character, such as 和 read `hè`, or surnames such as 马 `Mǎ`, are not in the list.
- **Frequency has gaps.** Rows of the same written word share one value. Words ending in 儿 (男孩儿) are counted together with the form without it. A few words are underestimated or empty because the source splits them into two words (将就, 上进).
- **Radicals follow a modern assignment**, which differs from the Kangxi radical for some characters.
- **嗯 `ǹg`** has no established Gwoyeu Romatzyh spelling, so it is written `ng4`.

## Licence and credits

- **Vocabulary files** (`vocabulary/`): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). They include material from CC-CEDICT and wordfreq, which use that licence.
- **This repository's own text and code**: [MIT](LICENSE).
- **The syllabus PDF** (`reference/`): the publisher's document, included unchanged for reference. It is not covered by the licences above; all rights remain with its publisher.

Credits:

- 《HSK 考试大纲》, 中外语言交流合作中心, 2025. The word list, levels, pinyin and parts of speech are the syllabus's.
- [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict), © MDBG and contributors, CC BY-SA 4.0.
- [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary), © drkameleon, MIT.
- wordfreq: Robyn Speer (2022). *rspeer/wordfreq: v3.0*. Zenodo. <https://doi.org/10.5281/zenodo.7199437>
- SUBTLEX-CH, part of wordfreq: Cai, Q., & Brysbaert, M. (2010). SUBTLEX-CH: Chinese Word and Character Frequencies Based on Film Subtitles. *PLoS ONE*, 5(6), e10729.
- Wiktionary contributors, CC BY-SA 4.0.

This project is independent. It is not affiliated with or endorsed by the Center for Language Education and Cooperation or Chinese Testing International.
