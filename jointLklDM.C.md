
`jointLklDM.C`

This macro computes limits to dark matter annihilation cross-section (<sv>) or
decay lifetime (tau) using the full-likelihood approach as described
in Aleksic, Rico & Martinez JCAP 10 (2012) 032 and implemented in gLike.

You can specify two arguments:
1. Name of the rc file (a TString)
2. A random seed (a Int_t, default=-1). If the seed is non-negative it is used 
for the generator that simulates event energies according to the 
background and signal pdf's, the observation time, signal 
intensity, tau, dTau... If the seed is a negative number, no simulation is performed and computation is done on the data.

The -2logLkl vs g curve is evaluated close to its minimum and the limits are obtained from the point where the
curve crosses the minimum value plus deltaLogLkl (configurable, default=2.71, corresponding to 1-sided, 95% CL limits).

The macro produces (and saves) three different sets of plots:
- For each sample, a canvas (hadcanvas[isample]) containing the
   IRFs, dN_signal/dE and dN_signal/dE' and data plots. To obtain
   these plots set `jointLklDM.showSamplePlots:   TRUE` in the rcfile.
 - A canvas (lklcanvas) with one plot per considered
   mass value, where -2logLkl is plotted vs <sv> near the minimum.
 - A canvas limcanvas with the limits on <sv> or tau vs mass for
   the considered DM channel, range of masses and data.

 You need to run the compiled version of the macro
 by typing ".x jointLklDM.C+" in the ROOT command interpreter.

