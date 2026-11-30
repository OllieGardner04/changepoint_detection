# Changepoint detection 

Various methods of changepoint detection. 

## Overview

Data is generated from an underlying function $f_{k}(x; \gamma, \theta)$, where $k = 1, 2, \dots, n_{\theta}+1$ is the segment, $\gamma$ are parameters of the function, and $\theta$ are the location of changepoints. If at least one changepoint is present, this function is piecewise. The number of changepoints is denoted $n_{\theta}$.

This repository will contain multiple algorithms for estimating different pieces of information based on what is known

| Algorithm   | Known                    | Estimated                                    |
| ----------- | ------------------------ | -------------------------------------------- |
| `thetaLoc`  | $n_{\theta}$, $f_{k}(x)$ | $\gamma$, $\theta$                           |
