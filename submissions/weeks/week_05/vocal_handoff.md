HANDOFF
turns: 8
learns by: definition and example
domain: point processes | level: 5 | milestone: 2 reached | anchor: none
point process | claim: no | prior: correct | end: deployed | "discrete event occurrences from a traditional evenly spaced time series"
event time | claim: no | prior: none | end: deployed | "placing high intensity at observed event times"
counting process | claim: no | prior: correct | end: deployed | "steep slope versus a flat horizontal plateau in N(s)"
inter-arrival time | claim: no | prior: correct | end: deployed | "roughly one-sixth of recorded inter-arrival times are exactly zero"
Poisson process | claim: no | prior: correct | end: deployed | "log-probability of observing zero events during all the quiet intervals"
independent increments | claim: no | prior: correct | end: deployed | "mask non-Poisson processes lacking independent increments"
memoryless | claim: no | prior: correct | end: deployed | "confirm emergence is memoryless because far-side emergences rotate into view"
Fano factor | claim: no | prior: correct | end: deployed | "finding F(27 d) approx 1 would not confirm"
overdispersion | claim: no | prior: correct | end: deployed | "excess dispersion occurs at the narrow 1-day timescale"
inhomogeneous Poisson process | claim: no | prior: correct | end: deployed | "moving from a constant-rate baseline to an inhomogeneous Poisson process"
intensity function | claim: no | prior: correct | end: deployed | "underlying rate is governed by a time-varying intensity function"
thinning | claim: no | prior: correct | end: deployed | "generating synthetic events from a known time-varying lambda(s) using thinning"
compensator | claim: no | prior: correct | end: deployed | "transforming event times s_i to Lambda(s_i) via the compensator"
time-rescaling theorem | claim: no | prior: correct | end: deployed | "evaluating the time-rescaling theorem on rescaled gaps"
emission function | claim: no | prior: correct | end: deployed | "mapping excess magnetic flux into observable event rates"
intensity surface | claim: no | prior: correct | end: deployed | "rate becomes an intensity surface with units of events per degree per year"
marginal intensity | claim: no | prior: correct | end: deployed | "leave the marginal KS statistic completely unchanged"
other deployed: none
other open: none

domain: statistical inference | level: 5 | milestone: 2 reached | anchor: none
negative log-likelihood | claim: no | prior: correct | end: deployed | "negative log-likelihood of continuous point processes carries physical units"
Earth Mover's Distance | claim: no | prior: correct | end: deployed | "measures physical transport distance across latitudes rather than pointwise density"
null model | claim: no | prior: correct | end: deployed | "1-year null model assumes that solar emergence intensity remains constant"
log-likelihood | claim: no | prior: correct | end: deployed | "total log-likelihood baseline non-comparable to a 1D temporal score"
quadrature | claim: no | prior: correct | end: deployed | "confirming that the computed integral changes by an amount far smaller"
maximum likelihood estimate | claim: no | prior: correct | end: deployed | "evaluating our maximum likelihood estimate using the time-rescaling theorem"
Kolmogorov-Smirnov statistic | claim: no | prior: correct | end: deployed | "departures from Exp(1) evaluated with the Kolmogorov-Smirnov statistic"
profile likelihood | claim: no | prior: correct | end: deployed | "degenerate ridge forms where the profile likelihood is nearly flat"
identifiability | claim: no | prior: correct | end: deployed | "leaving the mode location, total integral, and peak width well-identified"
latent variable | claim: no | prior: correct | end: deployed | "To make B an observable, we would need direct, resolved physical measurements"
gauge freedom | claim: no | prior: correct | end: deployed | "A gauge freedom produces an exact mathematical invariance"
partial pooling | claim: no | prior: correct | end: deployed | "sharing shape invariants across all 18 development units"
leave-one-cycle-out cross-validation | claim: no | prior: correct | end: deployed | "evaluate generalization using leave-one-cycle-out cross-validation"
held-out log-likelihood | claim: no | prior: correct | end: deployed | "marginal change in held-out log-likelihood attributable solely to that single component"
quadrature mesh | claim: no | prior: correct | end: deployed | "integrated over a 2D quadrature mesh"
ablation | claim: no | prior: correct | end: deployed | "controlled leave-one-out or factorial ablation across identical held-out splits"
leaderboard | claim: no | prior: correct | end: deployed | "Now examine the two metrics on our leaderboard"
overfitting | claim: no | prior: correct | end: deployed | "guarding against overfitting when forty students compete"
metric gaming | claim: no | prior: correct | end: deployed | "audit metric gaming by measuring three ways a reported score can be bought"
model selection | claim: no | prior: correct | end: deployed | "address model selection—assembling winning individual ablations into a joint candidate model"
generalization | claim: no | prior: correct | end: deployed | "that do not generalize to unseen cycles"
other deployed: none
other open: none

domain: solar cycle physics | level: 5 | milestone: 2 reached | anchor: none
emergence | claim: no | prior: correct | end: deployed | "sunspots virtually vanished while weak underlying cyclic activity may have persisted"
hemispheric cycle | claim: no | prior: correct | end: deployed | "massive scatter across hemicycles is driven by large differences"
alignment coordinate | claim: no | prior: correct | end: deployed | "emergence rate across the alignment coordinate s"
emergence rate | claim: no | prior: correct | end: deployed | "lambda(s) represents the emergence rate across the alignment coordinate s"
onset | claim: no | prior: correct | end: deployed | "onset ridge was an empirical flat direction"
buoyancy threshold | claim: no | prior: correct | end: deployed | "only constrain where and when B exceeds the buoyancy threshold"
drift track | claim: no | prior: correct | end: deployed | "depends strictly on the deterministic mean latitude of the belt"
belt width | claim: no | prior: correct | end: deployed | "constant belt width predicts a single, uniform latitude spread"
hemispheric asymmetry | claim: no | prior: correct | end: deployed | "Hemispheric asymmetry in wing shape reflects intrinsic physical differences"
Waldmeier effect | claim: no | prior: correct | end: deployed | "establishes that stronger cycles genuinely rise faster and peak earlier (the Waldmeier effect)"
other deployed: none
other open: none

domain: machine learning | level: 5 | milestone: 2 reached | anchor: automatic differentiation
neural field | claim: yes | prior: correct | end: deployed | "isolates the neural field as the sole experimental variable"
multilayer perceptron | claim: yes | prior: none | end: introduced | no quote
activation function | claim: yes | prior: none | end: introduced | no quote
tensor | claim: yes | prior: none | end: introduced | no quote
automatic differentiation | claim: yes | prior: none | end: introduced | no quote
gradient descent | claim: yes | prior: none | end: introduced | no quote
Adam optimizer | claim: yes | prior: none | end: introduced | no quote
learning rate | claim: yes | prior: correct | end: deployed | "choosing the learning rate is deferred to Section 4"
epoch | claim: yes | prior: correct | end: deployed | "Stopping training at the exact epoch that minimizes loss on the scored wing"
initialization | claim: yes | prior: none | end: introduced | no quote
conditioning | claim: yes | prior: correct | end: deployed | "conditioning parameters to overfit"
FiLM | claim: yes | prior: correct | end: deployed | "FiLM is expected to win on held-out cycles"
validation set | claim: yes | prior: correct | end: deployed | "before validation folds are evaluated"
other deployed: none
other open: none
