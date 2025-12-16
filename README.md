🧬 Predicting Income Using Genetic Programming

A full Genetic Programming (GP) pipeline built with DEAP to classify income levels using the Adult Income dataset. The goal was to evolve interpretable symbolic expressions capable of predicting whether an individual earns more than \$50K annually.

✅ Key Features

•  Genetic Programming with DEAP
  ⁠◦  Tree‑based individuals
  ⁠◦  Protected operators (division, log, sqrt) for numerical stability
  ⁠◦  Rich primitive set: arithmetic, nonlinear functions, trigonometric ops, tanh, clip, max/min
  ⁠◦  Ephemeral constants for adaptive coefficients
•  Preprocessing Pipeline
  ⁠◦  One‑hot encoding for categorical variables
  ⁠◦  Z‑score scaling for numerical features
  ⁠◦  Train/validation split with reproducible seeds
•  Evolutionary Configuration
  ⁠◦  Population: 150
  ⁠◦  Generations: 60
  ⁠◦  Crossover: 0.9
  ⁠◦  Mutation: 0.02
  ⁠◦  Tournament selection (size 5)
  ⁠◦  Depth limits to prevent bloat
  ⁠◦  Hall of Fame to preserve top individuals
•  Fitness Function: F1‑score (to address class imbalance)
•  Evaluation: Kaggle accuracy on hidden test split

✅ Results

•  Best evolved individual achieved 77.66% accuracy on the Kaggle public leaderboard
•  Produced a fully interpretable symbolic expression
•  Demonstrated GP as a viable, transparent alternative to black‑box models

✅ Why This Matters

This project highlights the power of evolutionary computation for interpretable machine learning, especially in socio‑economic prediction tasks where transparency is essential.
