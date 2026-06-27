# Mathematics for Machine Learning

Notes and from-scratch implementations as I work through the book
[Mathematics for Machine Learning](https://mml-book.github.io/) (Deisenroth,
Faisal, Ong). Learning in public: each chapter has notes in my own words and the
key ideas implemented from scratch in NumPy, so the maths connects to real code.

## How I study each chapter

1. Read the section once for the big picture.
2. Re-read slowly with pen and paper, re-deriving the key steps.
3. Do a few exercises.
4. Write a short note in my own words: the idea, the intuition, and where it
   shows up in machine learning.
5. Implement the important parts from scratch in a notebook.

For the linear-algebra chapters I watch the matching
[3Blue1Brown "Essence of Linear Algebra"](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
video first, then read.

## Progress

Part I: Mathematical foundations
- [ ] 01 Introduction and motivation
- [ ] 02 Linear algebra
- [ ] 03 Analytic geometry
- [ ] 04 Matrix decompositions
- [ ] 05 Vector calculus
- [ ] 06 Probability and distributions
- [ ] 07 Continuous optimization

Part II: Central machine learning problems
- [ ] 08 When models meet data
- [ ] 09 Linear regression
- [ ] 10 Dimensionality reduction with PCA
- [ ] 11 Density estimation with Gaussian mixture models
- [ ] 12 Classification with support vector machines

## Layout

Each chapter folder has a `notes.md` with the write-up and an
`implementations.ipynb` for the code. Copy `template.ipynb` to start a new one.

## Run the notebooks

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
