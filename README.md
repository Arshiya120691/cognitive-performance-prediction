# Can sleep and daily habits predict cognitive performance?

My first machine learning project. I used linear regression to predict a cognitive performance score (0 to 100) from sleep, daily habits and stress.

**This is a practice project and the data is synthetic (computer-generated), so the results are not real findings about people.**

## Results

| Model | What it uses | Average error (points) | R² |
|---|---|---|---|
| Baseline | Guess the average for everyone | 18.1 | 0 |
| Model 1 | Sleep | 13.9 | 0.38 |
| Model 2 | + caffeine, exercise, alcohol, screen time | 12.3 | 0.51 |
| Model 3 | + stress, wake-ups | **10.6** | **0.64** |

![Real scores vs guesses for the three models](model-comparison.png)

Each dot is one person. The closer the dots are to the red line, the better the guesses.

## What I found

- Sleep and stress have the strongest links to the score. Screen time makes almost no difference.
- When I added stress, the effect of one hour of sleep dropped from 10.8 to 7.4 points. Stressed people also sleep less in this data, so sleep had been getting some of the credit that belonged to stress.
- These are links, not causes.

## How to run it

1. Download the [Sleep Health & Daily Performance Dataset](https://www.kaggle.com/datasets/mohankrishnathalla/sleep-health-and-daily-performance-dataset) from Kaggle.
2. Put `sleep_health_dataset.csv` in the same folder as the notebook.
3. Install the libraries: `pip install pandas numpy matplotlib scikit-learn jupyter`
4. Open `sleep-regression.ipynb` and click **Run All**.

## Tools

Python, pandas, NumPy, matplotlib and scikit-learn. I used AI as a tutor while learning, and for help with the chart code.
