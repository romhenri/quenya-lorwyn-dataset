# Quenya-Lorwyn Language Dataset

This repository contains a curated dataset of Elvish text in the **Quenya-Lorwyn** dialect. This dialect blends the classical Quenya constructed language created by J.R.R. Tolkien with custom prefix and suffix rules (such as `el-` and `-en`) typical of Lorwyn-style Elvish linguistics.

The dataset consists of **100 rows** of categorized Elvish sentences and phrases, stored in the following file:

It is designed for natural language processing (NLP), text classification, sentiment/tone analysis, and linguistic research of constructed languages (conlangs).

---

## Schema

Below is the detailed schema for [elvish-text.csv]:

| Column Name | Data Type | Description | Example Values |
| :--- | :--- | :--- | :--- |
| `id` | Integer | A unique identifier for each phrase record. | `1`, `2`, `3` |
| `raw_mes` | String | The raw Elvish sentence/phrase in the Quenya-Lorwyn dialect. | `el-Áraen tyelca calima-en` |
| `dialect` | String | The specific dialect variant of Elvish. Always `Quenya-Lorwyn`. | `Quenya-Lorwyn` |
| `class` | String (Categorical) | The tone or sentiment class of the phrase. Values: `friendly`, `aggressive`, `indifferent`. | `friendly`, `aggressive` |
| `type` | String (Categorical) | The context/domain category of gen strategies.

---

## Usage Tips

The Elvish phrases frequently use systemic prefixes and suffixes such as `el-` (e.g., `el-Áraen`, `el-Qualmë`) and `-en` (e.g., `calima-en`, `lissë-en`). 
*   **Morphology Extraction:** You can use regular expressions to strip or separate these affixes to find the underlying Quenya word roots (e.g., `el-Áraen` $\rightarrow$ `Áraen` (Royal / Noble), `calima-en` $\rightarrow$ `calima` (Bright / Light)).
*   **Labels** (`friendly`, `aggressive`, `indifferent`), this dataset is ideal for training small classification models (such as Naive Bayes, SVMs, or fine-tuning transformer models) on conlangs:
*   **Aggressive Markers:** Look for terms associated with conflict, death, or fire (e.g., `Qualmë` (Death/Agony), `nárë` (Fire), `macil` (Sword), `gurth` (Death)).
*   **Friendly Markers:** Look for terms associated with light, blessing, or friendship (e.g., `calima` (Bright), `síla` (Shines), `hantalë` (Thanksgiving), `melme` (Love)).
