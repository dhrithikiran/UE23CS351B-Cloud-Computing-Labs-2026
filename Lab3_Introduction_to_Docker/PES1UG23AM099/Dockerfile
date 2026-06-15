FROM python:3.10-slim

WORKDIR /app

COPY app.py ./
COPY spam_classifier_model.pkl ./
COPY tfidf_vectorizer.pkl ./
COPY templates templates

RUN pip install --no-cache-dir --default-timeout=100 flask scikit-learn

EXPOSE 5000

CMD ["python","app.py"]
