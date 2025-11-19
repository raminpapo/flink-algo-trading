# Documentation: utils.py

## File Metadata
- **File Path**: `utils.py`
- **File Type**: Python Module
- **Lines of Code**: 9
- **Purpose**: Sentiment analysis utility using NLTK VADER
- **Dependencies**: nltk
- **Last Modified**: [Repository Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90]

## Original Source

```python
from nltk.sentiment.vader import SentimentIntensityAnalyzer as SIA

sia = SIA()


def get_sentiment(text):
    scores = sia.polarity_scores(text)
    return scores['compound']

```

## High-Level Overview

Provides a single utility function for sentiment analysis using VADER (Valence Aware Dictionary and sEntiment Reasoner), a lexicon and rule-based sentiment analysis tool specifically attuned to social media text.

### Key Responsibilities
1. **Sentiment Scoring**: Converts text to numerical sentiment score
2. **News Analysis**: Used to quantify positivity/negativity of financial news

## Detailed Walkthrough

### Module-Level Initialization
```python
sia = SIA()
```
Creates a global instance of `SentimentIntensityAnalyzer`. This is efficient as the VADER lexicon is loaded once.

### Function: get_sentiment()
```python
def get_sentiment(text):
    scores = sia.polarity_scores(text)
    return scores['compound']
```

**Parameters**:
- `text` (str): Text to analyze (news headline, article, tweet, etc.)

**Returns**:
- `float`: Compound sentiment score in range [-1.0, 1.0]
  - `-1.0`: Most negative
  - `0.0`: Neutral
  - `1.0`: Most positive

**How VADER Works**:
1. Tokenizes text into words
2. Looks up each word in sentiment lexicon
3. Applies grammatical rules (negations, intensifiers, etc.)
4. Computes composite score

## Usage Examples

### Basic Usage
```python
from utils import get_sentiment

# Positive news
score = get_sentiment("Apple announces record-breaking quarterly profits!")
print(score)  # 0.7 (positive)

# Negative news
score = get_sentiment("Company faces massive lawsuit and regulatory fines")
print(score)  # -0.6 (negative)

# Neutral news
score = get_sentiment("The meeting is scheduled for Tuesday")
print(score)  # 0.0 (neutral)
```

### In news-producer.py
```python
article['sentiment'] = get_sentiment(article['headline'])
```

### Signal Generation (from ddl.sql)
```sql
WHEN sentiment > 0 AND `close` < sma_20 THEN 'BUY'
WHEN sentiment < 0 AND `close` > sma_20 THEN 'SELL'
```

## Sentiment Score Interpretation

| Range | Interpretation | Trading Action |
|-------|----------------|----------------|
| 0.5 to 1.0 | Very positive | Strong buy signal |
| 0.1 to 0.5 | Positive | Moderate buy |
| -0.1 to 0.1 | Neutral | No action |
| -0.5 to -0.1 | Negative | Moderate sell |
| -1.0 to -0.5 | Very negative | Strong sell signal |

## Related Files

- **[news-producer.py](news-producer.py_docs.md)**: Uses get_sentiment() to score news headlines
- **[ddl.sql](ddl.sql_docs.md)**: Uses sentiment scores in trading signal logic

## Performance & Limitations

### Performance
- **Speed**: Very fast (~0.01ms per headline)
- **Memory**: ~10MB for loaded lexicon
- **Thread-Safe**: Yes (global sia instance is read-only)

### Limitations

1. **Domain Mismatch**: VADER was trained on social media, not financial news
2. **Context Ignorance**: Cannot understand sarcasm or domain-specific meanings
3. **No Learning**: Static lexicon (doesn't adapt to market language)
4. **Simplistic**: Doesn't consider entity (e.g., "bad for competitors" vs "bad for us")

### Improvement Recommendations

```python
# Alternative: FinBERT (finance-specific model)
from transformers import AutoTokenizer, AutoModelForSequenceClassification
import torch

tokenizer = AutoTokenizer.from_pretrained("ProsusAI/finbert")
model = AutoModelForSequenceClassification.from_pretrained("ProsusAI/finbert")

def get_sentiment_finbert(text):
    inputs = tokenizer(text, return_tensors="pt", truncation=True, max_length=512)
    outputs = model(**inputs)
    scores = torch.softmax(outputs.logits, dim=1)
    # Returns: [positive, negative, neutral] probabilities
    return scores[0][0].item() - scores[0][1].item()  # Positive - Negative
```

## Summary

Simple, effective sentiment analysis for news headlines. VADER is fast and requires no training, making it ideal for prototyping. Production systems should consider domain-specific models like FinBERT.

**Score**: 6/10 - Works but not optimized for financial news.
