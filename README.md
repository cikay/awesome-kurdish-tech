# Awesome Kurdish Tech

A curated list of Kurdish language AI models, datasets and packages

## Corpora & Datasets

### Text datasets

- [muzaffercky/kurdish-ins](https://huggingface.co/datasets/muzaffercky/kurdish-ins) — Kurmanji (`kmr_Latn`) instruction-tuning dataset: ~31k Gemini-written questions with verbatim answers extracted from FineWeb-2 web pages and YÖK theses (`instruction`, `output`, `context`, `source` columns); used to tune Sorjin2.1-12B-Instruct.
- [HuggingFaceFW/fineweb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) — Multilingual Common Crawl pretraining corpus with Kurdish subsets: Central Kurdish (`ckb_Arab`), Kurmanji (`kmr_Latn`, `kmr_Cyrl`), Zazaki (`diq_Latn`), Kirmanjki (`kiu_Latn`), Southern Kurdish (`sdh_Arab`), and Laki (`lki_Arab`).
- [HuggingFaceFW/finepdfs](https://huggingface.co/datasets/HuggingFaceFW/finepdfs) — Large PDF-extracted text corpus from Common Crawl with Kurdish subsets: Central Kurdish (`ckb_Arab`, ~12.7k rows), Kurmanji (`kmr_Latn`, ~4.7k rows; `kmr_Cyrl`, 54 rows), Southern Kurdish (`sdh_Arab`, ~4.7k rows), Laki (`lki_Arab`, 198 rows), and Zazaki (`diq_Latn`, 4 rows).
- [muzaffercky/kurdish-web](https://huggingface.co/datasets/muzaffercky/kurdish-web) — Deduplicated Kurdish web corpus scraped from Kurdish-language sites (GlotLID-filtered): Kurmanji (`kmr_Latn`, ~517k rows), Sorani (`ckb_Arab`, ~158k rows), and Zazaki (`diq_Latn`, 319 rows).
- [muzaffercky/kurdish-theses-yok](https://huggingface.co/datasets/muzaffercky/kurdish-theses-yok) — 447 Kurdish academic theses from the Turkish national thesis repository (YÖK): 408 Kurmanji (`kmr_Latn`), 29 Zazaki (`zza_Latn`), 4 Sorani (`ckb_Arab`), extracted via MinerU and language-labeled with GlotLID v3; each row has `tez_id`, `title`, `url`, `word_count`, full `text`, and multilingual `summaries` (abstracts); 71.3 MB, CC BY 4.0.
- [muzaffercky/kurdish-kurmanji-news](https://huggingface.co/datasets/muzaffercky/kurdish-kurmanji-news) — ~271k Kurdish (Kurmanji, Latin script) news articles with `title`, `url`, and `content` columns (train/test splits).
- [kurdish-twitter-data](https://github.com/ftkurt/kurdish-twitter-data) — Kurdish Twitter data for Kurmanji and Sorani.


## Text Preprocessing

### Language Identification

- [cis-lmu/glotlid](https://huggingface.co/cis-lmu/glotlid) — GlotLID language identification model that distinguishes Kurdish varieties including Zaza language and Kurmanji more correctly.
- [facebook/fasttext-language-identification](https://huggingface.co/facebook/fasttext-language-identification) — fastText language identification model (`lid218e`) for 217 languages; useful for broad filtering, but it does not reliably distinguish Zaza language and Kurmanji.

### Segmentation

- [wtpsplit](https://github.com/segment-any-text/wtpsplit) — Robust sentence/text segmentation using Segment Any Text (SaT) models across 85+ languages including Kurdish (`ku`); works without relying on punctuation or casing. Useful for sentence-splitting raw corpora when building voice (TTS/ASR) datasets and sentence-aligned parallel data.

### General Toolkit

- [Kurdish Language Processing Toolkit (KLPT)](https://github.com/sinaahmadi/klpt) — Kurdish NLP toolkit in Python.

### Standardization

- [kmr_standardizer](https://github.com/cikay/kmr_standardizer) — Regex-based Kurmanji (Kurmancî) text standardizer that applies orthographic rules from *Rêbara Rastnivîsînê* (Weqfa Mezopotamya).

## Speech

### Text To Speech(TTS)

- [facebook/mms-tts-kmr-script_latin](https://huggingface.co/facebook/mms-tts-kmr-script_latin) — Meta MMS text-to-speech model for Kurmanji (`kmr`, Latin script).

### Forced Alignment

- [MahmoudAshraf/mms-300m-1130-forced-aligner](https://huggingface.co/MahmoudAshraf/mms-300m-1130-forced-aligner) — Forced aligner based on Meta MMS that gives word level timestamps and helps split long audio when preparing TTS and ASR datasets. It supports Kurdish through MMS language codes like Central Kurdish Sorani ckb and Kurmanji kmr-script_latin kmr-script_arabic kmr-script_cyrillic.

## Dataset Pipelines

- [kurdish_scrapy](https://github.com/cikay/kurdish_scrapy) — Scrapy-based crawler that collects Kurdish text from websites, extracts article content (Trafilatura), and filters by language (FastText) including `kmr_Latn`, `ckb_Arab`, and `diq_Latn` or any other language.
- [kurdish-kurmanji-thesis](https://github.com/cikay/kurdish-kurmanji-thesis) — Pipeline that scrapes Kurmanji theses from YÖK Ulusal Tez Merkezi, extracts and normalizes text via PyMuPDF, filters to Kurmanji-only content using GlotLID v3, and publishes to Hugging Face.

## Contributing

PRs are welcome. If you add a link, please include a short, concrete description and keep the format:

`- [name](link) — one-line description`
