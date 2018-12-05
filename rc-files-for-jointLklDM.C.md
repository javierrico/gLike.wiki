You can find an example at

`rcfile/jointLklDM.rc`

The different keywords and their meaning are documented directly in the rc file. 
Here we explain in more detail how to configure the joint likelihood

You must include one line per likelihood function term, with the following general sintaxis:

`jointLklDM.lklTerm<XXX>: <termType> <parentTerm> [<options>]`

where:

`<XXX>`        is an unique index identifying the lkl term (appearing <XXX> indexes must be consecutive)

`<termType>`   is the name of the class describing the lkl term (JointLkl, Iact1dUnbinnedLkl, Iact1dBinnedLkl, FermiTables2016Lkl)

`<parentTerm>` is the `<XXX>` index of a `JointLkl` term (with lower index) to which the lkl term is associated (or "-" for the main `JointLkl` term)

`<options>`    is a list of different options, with format <opt1_name>=<opt1_value> ... <optN_name>=<optN_value>
              All options are optional (there are default values defined in the class), and can be provided in an arbitrary order
              The available options differ from class to class, a full description can be found in the documentation of the
              class constructor, below we provide some examples.
              Invalid options will be simply ignored, no error or warning message will be issued!

- Joint Likelihood:

    `jointLklDM.lklTerm<XXX>: JointLkl      <parentTerm> DlogJ=<DlogJ_value>``

-  Unbinned Full Likelihood:

    `jointLklDM.lklTerm<XXX>: Iact1dUnbinnedLkl       <parentTerm> logJ=<logJ_value> DlogJ=<DlogJ_value> inputFileName=<inputFileName> obsTime=<obsTime> tau=<tau> DtauStat=<DtauStat> DtauSyst=<DtauSyst>`

-  Binned Full Likelihood:

    `jointLklDM.lklTerm<XXX>: Iact1dBinnedLkl <parentTerm> logJ=<logJ_value> DlogJ=<DlogJ_value> inputFileName=<inputFileName> nbins=<nbins> minbincontent=<minbincontent> obsTime=<obsTime> tau=<tau> DtauStat=<DtauStat>  DtauSyst=<DtauSyst> tauEDepFluct=<tauEDepFluct>`
 
-  Binned Flux Likelihood (Fermi-LAT format):

    `jointLklDM.lklTerm<XXX>: FermiTables2016Lkl <parentTerm> logJ=<logJ_value> DlogJ=<DlogJ_value> inputFileName=<inputFileName>`

`<logJ>`             and `<DlogJ>` are, respectively, the mean value and uncertainty of the log10 of the J factor, in units of GeV^2 cm^-5 (annihilation) or GeV cm^-2 (decay)

`<inputFileName>'   is the name of the input file, which contain the IRFs and data 

`<obsTime>`         [hour] overrides the observation time provided as part of the input file for sensitivity/limit computation. For simulations, in addition, it is used to compute how many events need to be simulated

`<nbins>`           and

`<minbincontent>`   are the number of bins and minimum number of events in each bin, in Iact1dBinnedLkl objects

`<tau>`             overrides the tau value provided at the data file. For simulations, in addition, it is used to compute how many events need to be simulated

`<DtauStat>`        overrides statistical uncertainty in tau provided at the data file. For simulations, in addition, it is used to compute how many events need to be simulated

`<DtauSyst>`        is the relative systematic uncertainty in tau (the Off/On normalization factor), e.g. if DtauSyst=0.015 an uncertaintyof 0.015*tau will be added in quadrature to the statistical uncertainty (from data file or rc file).
                   For simulations, in addition, it is used to compute how many events need to be simulated

`<tauEDepFluct>`    can be TRUE or FALSE (default). If true, tau will be allowed to fluctuate independently from energy bin to energy bin

`<dndepbkgfromoff>` can be TRUE or FALSE (default). If true, the background distribution (fHdNdEpBkg, for simulations) will be constructed from Off data distribution
 <knownBackground> can be TRUE or FALSE (default). If true, b_i (i=1,...,Nbins) are fixed parameters (as opposed to nuisance). This option is for tests mainly

`<isoffason>`       can be TRUE or FALSE (default). If true,  use the Off sample (data or simulations) as if it was the On (for tests). This option is for tests mainly

 NOTES:

- The object for which the minimization is called is lklTerm000, all the other terms should be directly or indirectly associated to lklTerm000 by the relations described by the <parentTerm> values, in an arbitrarily complex tree structure
- When several terms share the same logJ and dLogJ, the corresponding value of logJ must be specified for each of them, whereas the value of dLogJ only once for their common parent term. This is so because logJ is used to transform excess events into <sv> units whereas a non-zero DlogJ indicates that the uncertainty in the units of a particular lkl term is an **independent** random variable.