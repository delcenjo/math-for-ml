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

- [ ] 01 Linear algebra
- [ ] 02 Analytic geometry
- [ ] 03 Matrix decompositions
- [ ] 04 Vector calculus
- [ ] 05 Probability and distributions
- [ ] 06 Continuous optimization
- [ ] 07 Machine learning applications (regression, PCA, density estimation, SVM)

## Layout

Each chapter folder has a `notes.md` with the write-up and an
`implementations.ipynb` for the code. Copy `template.ipynb` to start a new one.

## Run the notebooks

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
