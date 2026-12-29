# The Price of Noisy Previews in Bounded Online Convex Optimization

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/noisy-previews-online-convex-optimization.html) | [DOI](https://doi.org/10.5281/zenodo.25760235)

How much can a learner reduce regret by occasionally comparing two decisions before committing to one?

For bounded convex losses without gradient bounds, the effective preview rate a is the available fraction of rounds multiplied by twice the comparison advantage over guessing. In dimension d ≥ 2 over T rounds, worst-case regret stays of order √(dT) up to the horizon cap until a reaches √(d/T). Above this threshold it has order (d/a)(1 + log(a²T/d)) when a stays bounded away from one. A hierarchy of convex combinations uses comparisons only at coarse resolution. On any fixed polytope, a fixed positive effective preview rate instead gives a doubly logarithmic upper bound.

Keywords: online convex optimization, noisy comparisons, regret bounds, online learning, convex geometry
