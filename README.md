# Procesamiento de Lenguaje Natural I — Desafíos

| Desafío | Tema | Notebook |
|---|---|---|
| 1 | Vectorización de texto y clasificación con Naïve Bayes (20 Newsgroups) | [Desafio_1.ipynb](Desafio_1.ipynb) |
| 2 | Embeddings propios con Gensim (Word2Vec sobre el Quijote) | [Desafio_2.ipynb](Desafio_2.ipynb) |
| 3 | Modelo de lenguaje por caracteres con RNN, LSTM y GRU | [Desafio_3.ipynb](Desafio_3.ipynb) |
| 4 | Traductor inglés-español con seq2seq | [Desafio_4.ipynb](Desafio_4.ipynb) |

## Resultados principales

- **Desafío 1:** el mejor modelo fue ComplementNB con TF-IDF, con F1 macro de 0.699 en test.
- **Desafío 2:** Skip-gram con ventana 5 y 100 dimensiones. Se analizan los grupos de palabras con t-SNE.
- **Desafío 3:** GRU obtuvo la mejor perplejidad en validación (4.06). Se compara greedy y beam search con distintas temperaturas.
- **Desafío 4:** con el dataset completo y 512 unidades se llega a BLEU 17.5 (20.0 con beam search).

## Cómo correrlos

Los notebooks se pueden abrir en Google Colab o en Jupyter. Los datasets se descargan dentro de cada notebook.

Librerías principales: `scikit-learn`, `gensim`, `keras`, `torch`/`tensorflow`, `sacrebleu`, `matplotlib`.
