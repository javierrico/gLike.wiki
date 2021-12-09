
`jointLklDM`

Compute limits to Dark Matter annihilation cross-section (<sv>) or decay lifetime (tau) using an arbitrarily complex joint likelihood function defined in a simple way in the input datacard (rc file)

You can specify two arguments:
 1. Name of the rc file (a TString)
 2. A random seed (a Int_t). If the seed is positive (>0) it is used 
    for the generator that simulates event energies according to the 
    background and signal pdf's, the observation time, signal 
    intensity, tau, dTau..., or to get the corresponding empty field
    of view from Fermi-LAT observations

The -2logLkl vs alpha (<sv> or 1/tau) curve is evaluated close to its minimum and the limits are obtained from the point where the curve crosses the minimum value plus deltaLogLkl (configurable).

The program produces (and saves) three different sets of plots:
 - For each Iact1dUnbinned sample, a canvas (hadcanvas[isample]) containing the
   IRFs, dN_signal/dE and dN_signal/dE' and data plots. To obtain
   these plots set showSamplePlots==kTRUE.
 - A canvas (lklcanvas) with one plot per considered
   mass value, where -2logLkl is plotted vs alpha near the minimum.
 - A canvas limcanvas with the limits on <sv> or tau vs mass for
   the considered DM channel, range of masses and data.