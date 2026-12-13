# 📣 Introduction 📣

**Scene-aware Emotion Recognition in Comics with LLMs:** Comics are an artistic device that express evolving emotional narratives through both visual and textual media. Emotion recognition (ER) is essential for understanding the intricate emotional and character development arcs in comics. To further advance emotion recognition in comics, we introduce EmoComics35, a genre-diverse dataset consisting of 35 comic albums where utterances are annotated with character identity and fine-grained multi-class emotion labels. For rigorous evaluation of EmoComics35 dataset, we design extensive experiments based on three LLM generation techniques: zero-shot learning, in-context learning and scene-aware fine-tuning, where we reformulate emotion recognition from text classification to a text generation task. For all three techniques, we experiment with popular open-weight LLMs: LLaMA, Qwen, Gemma, Phi, Mistral and Falcon. To best capture the dynamic emotional narratives in comics, we operate on two contextual scales for emotion recognition: utterance-level and page-level. We integrate visual cues into emotion recognition in two ways: for in-context learning, we use image encoding similarity with CLIP vision model. Furthermore, in fine-tuning, we introduce `scene-awareness' by generating comic page scene descriptions using LLaMA-3.2-Vision. For comparative evaluation, we also experiment with EmoryNLP, MELD and DailyDialogue emotion recognition datasets for all three generation techniques. Our results indicate that our scene-aware fine-tuning approach outperforms other techniques for emotion recognition in EmoComics35. Moreover, comparison with other datasets shows that our approach performs better for the more challenging multi-label emotion recognition task. Our work will facilitate further research in emotion recognition in comics and other visual art, enhancing comics translation and advancing emotionally-aware comics accessibility.
<br>

**Authors:** Umer Mushtaq<sup>1</sup>, Jean-Christophe Burie<sup>1</sup>, Antoine Doucet<sup>1,2</sup>, Christophe Rigaud<sup>1,3</sup>

**Institutions:**
- <sup>1</sup> L3I Laboratory, SAIL Joint Laboratory, La Rochelle Université, 17042 La Rochelle CEDEX 1, France
- <sup>2</sup> Faculty of Computer and Information Science, Večna pot 113, University of Ljubljana, SI-1000 Ljubljana, Slovenia
- <sup>3</sup> Mangas.io, 14000 Caen, France

**Accepted at:** 28th International Conference on Pattern Recognition (ICPR), Lyon, France, 2026.

<br>

# 📂 Repository Structure

This repository is organized as follows:

1) **comics_FT:** this directory contains the implementation of LLM fine-tuning for the Comics dataset.
2) **comics_ICL:** this directory contains the implementation of in-context learning for the Comics dataset.
3) **comics_ZSL:** this directory contains the implementation of zero-shot classification for the Comics dataset.
4) **data:** this directory contains the datasets used for the experiments.
5) **ddialogue:** this directory contains the implementation for the DailyDialogue dataset.
6) **emory_nlp_FT:** this directory contains the implementation of LLM fine-tuning for the Emory NLP dataset.
7) **emory_nlp_ZSL:** this directory contains the implementation of zero-shot classification for the Emory NLP dataset.
8) **ft_native:** this directory contains the implementation of native fine-tuning.
9) **meld_FT:** this directory contains the implementation of LLM fine-tuning for the MELD dataset.
10) **meld_ZSL:** this directory contains the implementation of zero-shot classification for the MELD dataset.

<br>

```
.
├── comics_FT
│   ├── scripts
│   └── utils
├── comics_ICL
│   ├── scripts
│   └── utils
├── comics_ZSL
│   ├── scripts
│   └── utils
├── data
├── ddialogue
│   └── scripts
├── emory_nlp_FT
│   └── scripts
├── emory_nlp_ZSL
│   ├── scripts
│   └── utils
├── ft_native
├── meld_FT
│   └── scripts
└── meld_ZSL
    ├── scripts
    └── utils

```
<br>

# ⛓️ Models

We experiment with the following models:

- **BERT** -- [**Google BERT**](https://huggingface.co/google-bert)

- **LLaMA** -- LLaMA-3-8B-Instruct, LLaMA-3-70B-Instruct, LLaMA-3.1-8B-Instruct, LLaMA-3.1-70B-Instruct, LLaMA-3.2-1B-Instruct, LLaMA-3.2-3B-Instruct -- [**Meta AI**](https://huggingface.co/meta-llama)

- **Gemma** -- Gemma-2-2B-it, Gemma-2-9B-it -- [**Google**](https://huggingface.co/google)

- **Qwen** -- Qwen-2-7B-Instruct, Qwen-2.5-0.5B-Instruct, Qwen-2.5-1.5B-Instruct, Qwen-2.5-7B-Instruct -- [**Qwen**](https://huggingface.co/Qwen)

- **Mistral-7B-Instruct** -- [**Mistral AI**](mistralai/Mistral-7B-Instruct-v0.3)
- **Phi-3-mini-instruct** -- [**Microsoft**](microsoft/Phi-3-mini-4k-instruct)
- **Falcon-7b-instruct** -- [**TII Falcon**](tiiuae/falcon-7b-instruct)

<br>

# 🧮 Data

We experiment with three datasets:

1) **EmoComics35:** Comics dataset consists of 35 annotated Comics titles. We use the Eckman emotions model which consists of six bases emotions: *Anger (AN)*, *Disgust (DI)*, *Fear (FE)*, *Sadness (SA)*, *Surprise (SU)*, *Joy (JO)* and *Neutral*. The 35 titles consist of 7,129 annotated utterances. Of these, the train set comprises of 5803 utterances and the test set of 1326 utterances.
2) **EmoryNLP:** EmoryNLP dataset consists of 97 episodes, 897 scenes, and 12,606 utterances based on the popular TV show called Friends, where each utterance is annotated with one of the seven emotions borrowed from the six primary emotions in the Willcox (1982)’s feeling wheel, sad, mad, scared, powerful, peaceful, joyful, and a default emotion of neutral.
3) **MELD:** Multimodal EmotionLines Dataset (MELD) consists of more than 1400 dialogues and 13000 utterances from Friends TV series.
4) **DailyDialogue:** DailyDialogue consists of human-written daily conversation dialogues that cover a wide range of topics. DailyDialogue includes 13,118 dialogues and 102,979 utterances, also labeled according to the Ekman model (happiness is used instead of joy).

<br>

# 📚 Context Configurations

We finetune LLMs for the Comics dataset on three context levels: 

1) **Utterance level classification:** Every raw utterance in the comics titles is classified into one or more of the emotion classes, with no additiona context given.
2) **Page level classification:** Every raw utterance in the comics titles is classified into one or more of the emotion classes, with additional context on the page level provided as input to the LLM.

<br>

# 🎛️ Modalities

We use LLMs for three classification tasks:

1) **Zero-Shot Classification (ZSC):** Zero-shot classification is a Deep Learning technique where the pre-trained model is used *off the shelf* (i.e. witout any further training) for inference on completely unseen data samples.
2) **In-Context Learning (ICL):** In-Context Learning is a Deep Learning technique where a model is *guided* for accurate inference with the help of a few solved demonstrations added in the model's input prompt.
3) **Fine-Tuning (FT):** Fine-tuning involves further training of a pre-trained model on a downstream dataset. This helps general-purpose model training to be complemented with task specific supervised training.

<br>

# ⌨️ Prompts

For all three modalities, we experiment with different prompting techniques. Here is an example:

1) **Zero-Shot Classification (ZSC):** The prompt used for **LLaMA** and **Qwen** models is given below:

```
[{'role': 'system',
  'content': '### Task description: You are an expert sentiment analysis assistant that takes an utterance from a comic book and must classify the utterance into appropriate emotion class(s): anger, surprise, fear, disgust, sadness, joy, neutral. You must absolutely not generate any text or explanation other than the following JSON format {"utterance_emotion": <predicted emotion classes for the utterance (str)>}\n\n'},
{'role': 'user',
  'content': '# Utterance:\n {utterance} \n\n# Result:\n'}]
```

2) **Fine-Tuning (FT):** For fine-tuning, we used the template default for the respective model. In general, the prompt is in the {"instruction", "input", "output"} format given below:

```
{'instruction': '### Emotion Analysis Expert Role\n\nYou are an advanced emotion analysis expert specializing in comic book dialogue interpretation. Your task is to analyze utterances and identify their emotional content.\n\nINPUT:\n- You will receive a single utterance from a comic book\n- The utterance may express one or multiple emotions\n\nTASK:\n1. Carefully analyze the emotional context and tone of the utterance\n2. Identify applicable emotions from the following classes:\n   "Anger", "Disgust", "Fear", "Sadness", "Surprise", "Joy", "Neutral"\n\nOUTPUT REQUIREMENTS:\n- Format: JSON object with a single key "list_emotion_classes"\n- Value: Array of one or more emotion classes as strings\n- Example: {"list_emotion_classes": ["Anger", "Fear"]}\n\nIMPORTANT NOTES:\n- Do not include any explanations in the output, only the JSON object\n\n', 'input': '### Here is the utterance from a comic book: {utterance}', 'output': '{"list_emotion_classes": ["Fear", "Surprise"]}'}
```

3) **In-Context Learning (ICL):** For ICL, an instance of the prompt with 3 examples (k = 3) is given below:

```
### Task description: You are an expert sentiment analysis assistant that takes an utterance from a comic book and must classify the utterance into appropriate emotion class(s): anger, surprise, fear, disgust, sadness, joy, neutral. You are given one utterance to classify and 3 example utterances to help you. You must absolutely not generate any text or explanation other than the following JSON format: {"utterance_emotion": "<predicted emotion classes for the utterance (str)>}"

### Examples:

## Example 1
Utterance 1={uterrance_1}

# Result:
{"utterance_emotions": "{result_1}"}

## Example 2
Utterance 2={uterrance_2}

# Result:
{"utterance_emotions": "{result_1}"}

## Example 3
Utterance 3={uterrance_3}

# Result:
{"utterance_emotions": "{result_1}"}

# Utterance:
{utterance}

# Result:
```

<br>

# 📦 Requirements

We use the following versions of the packages:

```
torch==2.4.0
gradio==4.43.0
pydantic==2.9.0
LLaMA-Factory==0.9.0
transformers==4.44.2
bitsandbytes==0.43.1
```

For fine-tuning, you need to install LLaMA-Factory. Run the following command to install LLaMA-Factory and all the necessary dependencies and updates:

```
bash setup.sh
```

<br>

# 🚀 Getting Started

### 1. Set up the environment

```bash
git clone https://github.com/mohammadoumar/er_icpr_2026.git
cd er_icpr_2026

# Installs LLaMA-Factory into ./LLaMA-Factory together with the pinned dependencies
bash setup.sh
```

### 2. Data

`data/` holds the EmoComics35 annotations (`emocomics35.csv`), the comic page scene descriptions and the summaries. The prepared experiment files are not tracked in git; the scripts read them from:

| Experiments | Expected location |
|---|---|
| Comics zero-shot | `dataset_files/comics_dataset.csv` (utterance level), `dataset_files/comics_dataset_pg.csv` (page level) |
| Comics in-context learning | `comics_ICL/datasets/comics_data_processed.csv` |
| Comics fine-tuning | `comics_FT/datasets/comics35_utterance_*.json` (LLaMA-Factory format) |
| MELD, EmoryNLP zero-shot | `meld_ZSL/data_files/`, `emory_nlp_ZSL/data_files/` |
| MELD, EmoryNLP, DailyDialogue fine-tuning | `<folder>/datasets/` |

### 3. Run the experiments

The scripts resolve their paths from the folder they are run in, so run each one from its `scripts/` folder.

**Zero-shot classification** takes the model as argument:

```bash
cd comics_ZSL/scripts
python zeroshot_classification.py unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit            # utterance level
python zeroshot_classification_pg.py unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit         # page level
python zeroshot_classification_pg_scenedesc.py unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit  # page level + scene descriptions
```

`meld_ZSL/scripts/zeroshot_classification.py` and `emory_nlp_ZSL/scripts/zeroshot_classification_cp.py` work the same way for MELD and EmoryNLP.

**In-context learning** takes the model and the number of examples `k`:

```bash
cd comics_ICL/scripts
python icl.py unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit 3
```

**Fine-tuning** uses LLaMA-Factory. Set `BASE_MODEL` (and the dataset file names) at the top of the script, then run it:

```bash
cd comics_FT/scripts
python finetune.py       # utterance level
python finetune_pg.py    # page level with scene descriptions
```

`meld_FT/scripts/finetune.py`, `emory_nlp_FT/scripts/finetune.py` and `ddialogue/scripts/fine_tune.py` fine-tune on MELD, EmoryNLP and DailyDialogue.

**Scene descriptions** for comic pages are generated with LLaMA-3.2-Vision by `comics_ZSL/scripts/scene_description_llamavision.py`.

A few scripts (`comics_ZSL/scripts/scene_description_llamavision.py`, `comics_ZSL/scripts/zeroshot_classification_pg_scenedesc.py`, `ft_native/ft_unsloth.py`) read their input from absolute paths on our cluster: update those paths before running them.

Predictions and classification reports are written to each folder's `results/` or `saved_models/` folder. `utils/parse_results.py` in each folder collects the reports of all runs into one JSON file.

<br>

# 💻 Platform and Compute

- For fine-tuning LLMs, we use [**LLaMA-Factory.**](https://github.com/hiyouga/LLaMA-Factory)
- For model checkpoints, we use [**Unsloth.**](https://unsloth.ai/)
- We also use [**Hugging Face.**](https://huggingface.co/)

All experiments have been performed on the High Performance Cluster at [**La Rochelle Université.**](https://www.univ-larochelle.fr/)