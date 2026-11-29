# Likelihood changepoint detection 

Various methods of changepoint detection. 

## Overview

Data is generated from an underlying function $f(x; \boldsymbol{\gamma}, \boldsymbol{\theta})$, where $\boldsymbol{\gamma}$ are parameters of the function, and $\boldsymbol{\theta}$ are the location of changepoints. If at least one changepoint is present, this function is piecewise. The number of changepoints is denoted $n_{\theta}$.

This repository contains algorithms for estimating different pieces of information based on what is known

| Algorithm   | Known                | Estimated                                    |
| ----------- | -------------------- | -------------------------------------------- |
| `thetaLoc`  | $n_{\theta}$, $f(x)$ | $\boldsymbol{\gamma}$, $\boldsymbol{\theta}$ |
