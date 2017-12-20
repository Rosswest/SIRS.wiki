The SIRS Model is a (typically) 2D Lattice model used to simulate the effects of disease transmission. Alternatively known as the SIR model.

S - Susceptible
I - Infected
R - Recovered
S - Susceptible (again)

The model cycles through the states as S -> I -> R -> S with each transition having its own associated probability. A Fourth State (Immune) can also be used in this model to represent an individual who is always in the R (Recovered) state.

Further information:
https://www.maa.org/press/periodicals/loci/joma/the-sir-model-for-spread-of-disease-the-differential-equation-model
https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology#The_SIR_model

----------------------------------------------------------------------------------------------------
Notes on the project itself:

The UI was written over the course of a few hours solely to see what I could do without any third party libraries. The Model is set to work at a static window size of 1600x900, but will resize in a vaguely correct way to the user screen. Having more than one monitor may cause odd behaviour.