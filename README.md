# Human and Automated Evaluation of DeepL Turkish-English Translations: A Comparative Analysis Using BLEU and Linguistic Error Assessment
Conducted by: Tutku Beril Demiray

## Research Aim

This project aims to evaluate how DeepL translate Turkish cultural idioms and proverbs into English, focusing on literal translation, pragmatic meaning, cultural transfer and idiomatic naturalness. In addition, it compares automated BLEU scores with manual human evaluation scores in order to test whether automatic evaluation metrics can replace human linguistic judgment and whether BLEU can adequately assess translations containing cultural and pragmatic elements.

## Research Questions

- To what extent does DeepL preserve the pragmatic and cultural meaning of Turkish idioms and proverbs when translating them into English? 
- How effectively do BLEU scores reflect the quality of machine translations when compared with manual human linguistic evaluation?

## Dataset

The dataset contains 20 Turkish source sentences containing idioms or proverbs.

Each item includes:
- Turkish source sentence
- idiom or cultural expression
- linguistic phenomenon
- human reference translation
- success criterion

## Methodology

1. Translate each Turkish sentence into English using DeepL.
2. Calculate the BLEU score for each MT output.
3. Manually evaluate each MT output, using the rubric.
3. Define linguistic error type for each failure.
5. Compare the manual scores and BLEU scores.

## Manual Evaluation Rubric

- 0 = incorrect or major semantic/pragmatic loss
- 1 = partially correct
- 2 = fully correct and natural English rendering

## Main Error Categories

- Literal translation
- Idiom loss
- Pragmatic meaning loss
- Cultural transfer failure
- Register/naturalness issue

## Tools

- DeepL
- ChatGPT
- Excel / Google Sheets
- Optional Python for later analysis

## Author Statement

This project was independently designed and conducted for academic, research and portfolio purposes.

## Disclaimer

DeepL and ChatGPT are used only as evaluated systems in a non-commercial academic analysis. All trademarks and system names belong to their respective owners.
