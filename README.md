# Sentiment Analysis of Product Reviews (NLP)

## Setup on Windows (VS Code)
1. Install Python 3.10+ (tick "Add Python to PATH"). Open the folder in VS Code: File > Open Folder > `sentiment-analysis-nlp`.
2. Open the terminal (Ctrl + `) and run:
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```
If PowerShell blocks activation: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
3. (Optional, better stop words) `python -m nltk.downloader stopwords`
4. Create dataset, train, launch:
```
python make_dataset.py
python train_model.py
streamlit run app.py
```
The site opens at http://localhost:8501. Training runs once; the app just loads the saved model.

## Try these
| Review | Expected |
|---|---|
| Absolutely love this phone, works perfectly! | Positive |
| Terrible quality, broke after two days. | Negative |
| It is okay, nothing special. | Neutral |

## Real dataset (e.g. Amazon reviews)
Download a CSV from Kaggle, keep the text and rating columns, rename them and map stars:
```python
df["sentiment"] = df["rating"].map(lambda r: "negative" if r <= 2 else "neutral" if r == 3 else "positive")
df[["review","sentiment"]].to_csv("data/reviews.csv", index=False)
```
Then run `python train_model.py` again.

## Troubleshooting
- `streamlit is not recognized` -> activate venv, or run `python -m streamlit run app.py`
- `No trained model found` -> run `python train_model.py`
- `ModuleNotFoundError` -> `pip install -r requirements.txt` inside the venv
- `CSV needs columns review and sentiment` -> rename your columns
- Port busy -> `streamlit run app.py --server.port 8502`
