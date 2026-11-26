# Automatic Text Summarization Using BART

## 1. Project Overview

This project focuses on automatic text summarization using a pretrained BART model. The objective is to generate concise summaries of news articles while retaining the important information from the original text.

The project includes dataset exploration, data preprocessing, summary generation, quantitative evaluation, and qualitative analysis.

## 2. Dataset

- **Dataset:** CNN/DailyMail 3.0.0
- **Source:** Hugging Face Datasets
- **Dataset ID:** `abisee/cnn_dailymail`
- **Features:** Article, Highlights (reference summary), and ID
- **Dataset Link:** https://huggingface.co/datasets/abisee/cnn_dailymail

The dataset contains news articles and human-written summaries. It was used for exploratory data analysis and evaluating the generated summaries.

## 3. Pretrained Model

- **Model:** `facebook/bart-large-cnn`
- **Model Type:** Encoder–Decoder Transformer
- **Parameters:** Approximately 406 million
- **Architecture:** 12 encoder layers, 12 decoder layers, and 16 attention heads
- **Model Link:** https://huggingface.co/facebook/bart-large-cnn

The pretrained model was used without additional training or fine-tuning.

## 4. Methodology

The project followed these steps:

1. Loaded the CNN/DailyMail dataset.
2. Explored the dataset and performed preprocessing.
3. Created visualizations to understand article and summary lengths and word frequency.
4. Loaded the pretrained BART model and tokenizer.
5. Generated summaries for 50 selected test articles.
6. Evaluated generated summaries using ROUGE-1, ROUGE-2, and ROUGE-3.
7. Manually compared representative articles, reference summaries, and generated summaries.

### Summary Generation Parameters

- Maximum input length: 1,024 tokens
- Maximum summary length: 128 tokens
- Minimum summary length: 30 tokens
- Beam search: 4 beams
- No-repeat n-gram size: 3
- Early stopping: Enabled

## 5. Exploratory Data Analysis

The notebook includes the following visualizations:

- Article word-count distribution
- Reference-summary word-count distribution
- Top 15 frequent words
- Article length versus summary length

These visualizations help understand the dataset's characteristics and summarization patterns.

## 6. Evaluation Results

The model was evaluated on 50 test articles using ROUGE metrics.

| Metric | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| ROUGE-1 | 0.4174 | 0.4965 | 0.4436 |
| ROUGE-2 | 0.2242 | 0.2685 | 0.2371 |
| ROUGE-3 | 0.1511 | 0.1779 | 0.1601 |

ROUGE-1 achieved the highest F1-score, indicating greater overlap in individual words between generated and reference summaries. ROUGE-2 and ROUGE-3 showed lower overlap for longer word sequences.

## 7. Qualitative Analysis

Five representative examples were examined by comparing:

- Original article
- Human-written reference summary
- BART-generated summary

This comparison was used to assess the model's summarization quality, information retention, and possible errors.

## 8. Strengths and Limitations

### Strengths
- Generates concise summaries automatically.
- Uses a pretrained model without requiring additional training.
- Produces summaries using a relatively simple generation pipeline.

### Limitations
- Long articles may be truncated due to the input token limit.
- ROUGE measures text overlap and does not fully evaluate factual accuracy or semantic meaning.
- Generated summaries may omit details or contain inaccurate information.
- The model was previously fine-tuned on CNN/DailyMail, so some test examples may not be completely unseen during its prior training.

## 9. Possible Improvements

- Evaluate summaries using a larger sample of articles.
- Perform more detailed human evaluation.
- Improve handling of long articles.
- Explore additional evaluation methods for factual consistency and semantic quality.
- Adjust generation parameters to improve summary quality.

## 10. Conclusion

The project demonstrated automatic text summarization using the pretrained `facebook/bart-large-cnn` model. The model generated summaries for news articles and was evaluated using ROUGE metrics and qualitative comparison.

The results showed stronger word-level overlap than overlap for longer word sequences. Overall, the project achieved its summarization objective while highlighting the limitations of automatic text generation and text-overlap evaluation.

## 11. Reproducibility

### Requirements

The project uses Python and the following libraries:

- Datasets
- Transformers
- PyTorch
- SentencePiece
- Pandas
- NumPy
- Matplotlib
- Seaborn
- ROUGE Score

### Installation

Install the required libraries using:

```bash
pip install datasets transformers torch sentencepiece pandas numpy matplotlib seaborn rouge_score
```

### How to Run

1. Open the project notebook in Google Colab.
2. Install the required libraries.
3. Load the CNN/DailyMail dataset.
4. Run the exploratory data analysis and preprocessing cells.
5. Load the pretrained BART model.
6. Generate summaries.
7. Run the ROUGE evaluation.
8. Review the representative examples and results.

A GPU runtime is recommended to speed up summary generation.

## 12. Project Files

- `notebook/project.ipynb` – Complete source code and project workflow
- `results/evaluation.csv` – ROUGE evaluation results
- `results/figures/` – Exploratory data analysis visualizations
- `presentation.pdf` – Project summary and results
  
## 13. Use of AI Assistance
AI tools were used as a support tool during the development of this project. They helped me with the following tasks:

- Understanding code and libraries: AI helped me understand Python code, libraries, and functions used in the project, especially for loading the dataset, preprocessing text, and using the BART model.

- Coding assistance: AI helped me write and organize parts of the Python code, including dataset processing, tokenization, generating summaries, and calculating evaluation metrics. I reviewed and ran the code in my notebook.
  
- Debugging: When I encountered coding errors, I used AI to understand the error messages, identify possible causes, and find solutions to fix them.

## References

- CNN/DailyMail Dataset: https://huggingface.co/datasets/abisee/cnn_dailymail
- BART Model: https://huggingface.co/facebook/bart-large-cnn
- Hugging Face Transformers: https://huggingface.co/docs/transformers
