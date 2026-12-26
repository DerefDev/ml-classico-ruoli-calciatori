# Classificazione del ruolo dei calciatori con k-Nearest Neighbors

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DerefDev/ml-classico-ruoli-calciatori/blob/main/FedericiLorenzo_5AM__Progetto_IA_ML_Classico.ipynb)

Progetto "Machine Learning Classico" per il corso di Intelligenza Artificiale, di Lorenzo Federici (5AM).

Il notebook prevede il ruolo di un calciatore (`GK` portiere, `DF` difensore, `MF` centrocampista, `FW` attaccante) a partire dalle sue sole statistiche stagionali, usando un **kNN pesato per distanza** (scikit-learn).

## Contenuto

- caricamento del dataset direttamente da GitHub, senza file da caricare a mano;
- analisi esplorativa delle feature per ruolo;
- divisione stratificata 80% training / 20% test;
- standardizzazione e `Pipeline` per evitare il data leakage;
- scelta di k con validazione incrociata, analisi di overfitting e underfitting, confronto con la regola k ≈ √N;
- **slider per k** (solo valori dispari, predefinito 19), per vedere l'effetto di k su tutto il notebook;
- metriche (accuratezza, precisione, richiamo, F1) e matrice di confusione;
- mappa 2D con PCA e regioni di decisione del kNN.

**Risultato:** circa il 92% di accuratezza sul test set (F1 macro 0.94), con k = 19.

## Dataset

- **Dataset usato:** [DerefDev/top5-football-dataset → `data/processed`](https://github.com/DerefDev/top5-football-dataset/tree/master/data/processed), il mio fork con la versione pulita per la classificazione dei ruoli: 1.041 giocatori della stagione 2025/26, 20 feature e l'etichetta `pos`. README e rapporto di preprocessing sono nella stessa cartella.
- **Dataset originale:** [m-mahadi/top5-football-dataset](https://github.com/m-mahadi/top5-football-dataset), che unisce le statistiche FBref, Understat e SofaScore dei cinque principali campionati europei.

## Link utili

| Risorsa | Link |
|---|---|
| Il mio fork del dataset, cartella con la versione pulita (`data/processed`) | https://github.com/DerefDev/top5-football-dataset/tree/master/data/processed |
| Dataset originale | https://github.com/m-mahadi/top5-football-dataset |
| Questa repository (notebook `.ipynb`) | https://github.com/DerefDev/ml-classico-ruoli-calciatori |

## Come eseguirlo

Clicca sul badge **Open in Colab** e poi *Runtime → Esegui tutto*. Le librerie necessarie (pandas, numpy, matplotlib, seaborn, scikit-learn) sono già presenti in Colab.
