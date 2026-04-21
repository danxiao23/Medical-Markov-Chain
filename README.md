# Cardiac Decision Model

An interactive clinical decision model comparing procedural and medical-management pathways for major cardiac conditions. The tool combines decision-tree branching with Markov state transitions to estimate long-term probabilities of survival, good functional recovery, chronic complication, repeat intervention, and death over time.

## Why I built this
I built this project to explore how medical decision-making can be represented computationally using structured probability models and longitudinal state transitions.

## Features
- Compares procedure vs medical therapy
- Uses immediate branch outcomes plus Markov transitions
- Visualizes long-term state occupancy and event probabilities
- Supports multiple cardiac scenarios and risk modifiers

## Technical approach
- Frontend: HTML, CSS, JavaScript
- Modeling: decision tree + cohort Markov model
- Visualization: Chart.js

## Limitations
This is an educational/prototyping tool and not a validated clinical decision-support system.
