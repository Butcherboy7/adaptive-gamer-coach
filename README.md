# Adaptive Gamer Coach

[![Adaptive Gamer Coach report page: anger risk, addiction level and the habits behind them](docs/cover.jpg)](https://adaptive-gamer-coach.vercel.app)

Estimates how likely a gamer is to rage-quit and how addicted they are, shows which habits cause it, and writes a plan to fix it.

**[Try the live demo](https://adaptive-gamer-coach.vercel.app)** · [Setup guide](docs/SETUP.md) · [Project explanation](PROJECT_EXPLANATION.md)

> A team college project. It is not a medical tool, the training data is synthetic, and the player profiles are not real people.

## What it does

- **Two scores.** Anger risk as a percentage, and addiction level as Low, Medium or High.
- **Reasons, not just numbers.** Shapley values show how much each habit adds to the score.
- **A plan.** What to do today, in weeks 1 to 2 and in weeks 3 to 6, with the score you would reach.
- **Live sliders.** Change a habit and the whole report updates.

## Run it locally

You need Python 3.10 to 3.13 and Node.js.

```bash
git clone https://github.com/Butcherboy7/adaptive-gamer-coach.git
cd adaptive-gamer-coach
pip install -r requirements.txt
python backend/main.py
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. New to this? The [setup guide](docs/SETUP.md) goes click by click on Windows, with fixes for common errors.

## How it works

```mermaid
flowchart LR
    W["Website (React)"] -->|POST /predict| A["FastAPI"]
    A --> N["Two neural networks (NumPy)"]
    N --> C["Coaching engine"]
    C -->|scores, causes, plan| W
```

### The models
Both are trained by `ml/train_deep_learning.py` on 22,000 synthetic, population-shaped player profiles (80/20 train/test split).

- **Anger (rage-quit) model**: 9 inputs (stress, anxiety, anger after losses, daily hours, toxic lobbies, late-night play, sessions, sleep, loneliness) leading to a probability. Test accuracy 79.7%, ROC-AUC 0.86. The labels are noisy by design, which caps any model at about 79%.
- **Addiction model**: 10 inputs (daily hours, sessions, late-night play, sleep, loneliness, offline social life, spending, years playing, happiness, low mood) leading to Low, Medium or High. Test accuracy 92.6%, macro-F1 0.91.
- **Factor impacts**: sampled Shapley values against a healthy baseline profile (`backend/coaching.py`). Each factor's points are its average effect on the model output across random orderings of the factors.
- **Coaching engine**: `backend/coaching.py` writes the headline, per-factor advice, phased plan, step-down schedule and the projected outcome from the player's own numbers.
- **Player database**: `backend/players.py` generates each player from a behavioural archetype, so the stats, match history and wellbeing answers stay consistent.

### About the "Estimated" inputs
In the quick form, some inputs are estimated from related answers (for example sleep from late-night play, anxiety from stress). These shortcuts are assumptions made by the app. The models were trained on data where every input varies independently, so they did not learn these links. This is why those values are always labelled **Estimated** and can be edited.

### API
| Endpoint | Purpose |
| :--- | :--- |
| `GET /health` | Model status |
| `GET /players/search?q=` | Search players by Riot ID |
| `GET /players/lookup?riot_id=` | Full player profile |
| `POST /predict` | Predictions, factor impacts, plan and projection |

### Retraining the models (optional)
The models run from `ml/mlp_weights.json` using plain NumPy (`backend/mlp.py`), so the server does not need scikit-learn. To retrain, open a terminal in the project folder, activate `.venv`, then:
```
pip install -r ml/requirements.txt
cd ml
python train_deep_learning.py
```
This re-exports `mlp_weights.json` automatically.


## Project layout

| Folder | What is in it |
| :--- | :--- |
| `backend/` | FastAPI server, coaching engine, player database, NumPy model runner |
| `frontend/` | The React website (Vite) |
| `ml/` | Model training scripts and the trained weights |
| `api/` | Entry point for deploying the backend on Vercel |
| `vercel.json` | Vercel build and routing settings (do not delete) |
| `docs/` | Extra project notes |


## License
MIT. See [LICENSE](LICENSE).

## Academic attribution
- **Course**: Mallareddy University, Department of CSE, Review 3
- **Research**: Predicting Gamer Burnout via Behavioral Modeling
- **Lead developer**: Abdullah
