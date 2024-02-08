# Resources

This page lists other online resources related to ideas in deep declarative networks, implicit differentiation and differentiable optimization problems. Email us if you know of other resources that should be listed here.

## Code:
* [OptNet](https://github.com/locuslab/optnet) ([Brandon Amos](http://bamos.github.io/) and [J. Zico Kolter](http://zicokolter.com/)): enables the use of quadratic programs as layers of an end-to-end deep network [[pdf](http://arxiv.org/abs/1703.00443)]
* [Kornia](https://arraiyopensource.github.io/) (Riba et al.): open source differentiable computer vision library for PyTorch [[github](https://github.com/arraiyopensource/kornia)]
* [CVXPyLayers](https://github.com/cvxgrp/cvxpylayers) (Agrawal, Amos, Barrett, Boyd, Diamond and Kotler): differentiable convex optimization layers
* [Differentiation of Blackbox Combinatorial Solvers](https://github.com/martius-lab/blackbox-backprop) (Vlastelica, Paulus, et al.): torch modules that wrap blackbox combinatorial solvers [[pdf](https://arxiv.org/pdf/1912.02175.pdf)]
* [Deep Equilibrium Models](https://github.com/locuslab/deq): code for the deep equilibrium (DEQ) model, an implicit-depth architecture proposed in the paper Deep Equilibrium Models by Shaojie Bai, J. Zico Kolter and Vladlen Koltun
* [pytorCH OPtimize](https://github.com/openopt/chop) (Negiar and Pedregosa): a library for continuous and constrained optimization built on PyTorch
* [BPnPNet](https://github.com/dylan-campbell/bpnpnet) (Campbell et al.): codebase for solving the blind perspective-n-point problem end-to-end with robust differentiable geometric optimization [pdf](https://arxiv.org/abs/2007.14628)
* [jaxOpt](https://github.com/google/jaxopt) (Blondel et al.): Hardware accelerated (GPU/TPU), batchable and differentiable optimizers in JAX.
* [Betty](https://github.com/leopard-ai/betty) (Choe et al.): An automatic differentiation library for generalized meta-learning and multilevel optimization.
* [Theseus](https://sites.google.com/view/theseus-ai) (Pineda et al.): A library for differentiable nonlinear optimization.
* [DiffSort](https://github.com/Felix-Petersen/diffsort) (Petersen et al.): Differentiable sorting networks.
* [Difftopk](https://github.com/Felix-Petersen/difftopk) (Petersen et al.): Differentiable top-k classification learning.

## Online Tutorials and Lectures:
* [DDN Tutorials](https://nbviewer.jupyter.org/github/anucvml/ddn/tree/master/tutorials/): tutorials from the deep declarative networks github repository.
* [ISAAC Lecture Notes (Stephen Gould)](https://users.cecs.anu.edu.au/~sgould/papers/isaac22-lecture-notes.pdf): lecture [notes](https://users.cecs.anu.edu.au/~sgould/papers/isaac22-lecture-notes.pdf) and [slides](https://users.cecs.anu.edu.au/~sgould/papers/isaac22-slides.pdf) on differentiable optimisation and deep learning from the [ISAAC 2022](https://www.monash.edu/it/events/2022/isaac) summer school.
* [Implicit Functions in PyTorch](https://github.com/t-vi/pytorch-tvmisc/blob/master/misc/Implicit_Functions_Pytorch.ipynb) ([Thomas Viehmann](https://lernapparat.de/tv)): a tutorial on implementing implicit functions as a PyTorch layer.
* [CvxPyLayers](https://locuslab.github.io/2019-10-28-cvxpylayers/): differentiable convex optimization layers.

## Workshops and Tutorials:
* [CVPR 2020 Workshop on Deep Declarative Networks](http://cvpr2020.deepdeclarativenetworks.com) held June 2020 in Seattle, Washington.
  * talks from the workshop are available on this [YouTube playlist](https://www.youtube.com/playlist?list=PLD-7XrNHCcFJCxYrZQRYsTvv3mTogWiiI).
* [ECCV 2020 Tutorial on DDNs and Differentiable Optimization](http://eccv2020.deepdeclarativenetworks.com) held August 2020 in Glasgow, Scotland.
  * talks from the tutorial are available on this [YouTube playlist](https://www.youtube.com/playlist?list=PLD-7XrNHCcFITANECta7DscRTC0gL2208).
* [NeurIPS 2020 Tutorial: There and Back Again: A Tale of Slopes and Expectations](https://nips.cc/virtual/2020/public/tutorial_880c6de112a048b0fc4ddb0a8b513e17.html) by Marc Deisenroth and Cheng Soon Ong held December 2020, held virtually.
* [NeurIPS 2020 Tutorial: Deep Implicit Layers](https://implicit-layers-tutorial.org/) by Zico Kolter, David Duvenaud and Matt Johnson held December 2020, held virtually.

## Books:
* A. L. Dontchev and R. T. Rockafellar. [Implicit Functions and Solution Mappings: A View from Variational Analysis](https://www.springer.com/gp/book/9781493910366). Springer-Verlag, 2014.
* S. G. Krantz and H. R. Parks. [The Implicit Function Theorem: History, Theory, and Applications](https://www.springer.com/gp/book/9781461459804). Springer, 2013.
* D. P. Bertsekas. [Nonlinear Programming](http://www.athenasc.com/nonlinbook.html). Athena Scientific, 2004.
* S. P. Boyd and L. Vandenberghe. [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/). Cambridge, 2004.