# gLike branch/release structure

* gLike master branch will be used for developing new features
* Whenever a stable version is ready for release, a new **_release branch_** will be created, with nomenclature:

  v _nn_._mm_

  where _nn_ and _mm_ are the 2-digit major and minor release branch indexes, respectively. Within a given release branch, only minor changes and bug fixes will be allowed, and for each of them a new **_release_** will be created, with nomenclature: 

  v _nn_._mm_._ll_

  where we have added to the release branch indexes, a new 2-digit release index _ll_. 
  The first release (i.e. _ll_=00) of a given release branch will coincide with the separation point between the master and the release branches

* The first release branch will be named v00.05, because indexes up to v00.04 were used in the now deprecated cvs mdm repository that used to contain gLike.

* Here follows a historical log of the different releases, including the pre-git ones for completeness purposes:

```
MDM_V00: branch with the code prior to the new rc input mode

  MDM_V00_00: first release in MDM_V00, containing the code as it was before the major changes in the input format 

  MDM_V00_01: contains the fix to the treatment of tau as nuisance parameter for the unbinned full likelihood

## Change of nomenclature, three indexes will be used from now on, first for release, second for major revision, third for minor ##

  MDM_V00_02 (~April 2017): is now a branch, it contains the version prior to the change of rc file syntax to accommodate multiple options per lklTerm, also prior to the revision of the simulations`

  MDM_V00_03 (June 22, 2017): branch including new rc syntax to accommodate multiple options per lklTerm; all MLkl constructors are now string constructors; simulations have been corrected; possibility to allow for E'-dependent tau uncertainty; remove mentions to Segue; dNdEpFrg contains rates (instead of absolute number of events as before)

    MDM_V00_03_00 (June 22, 2017): First release of branch

    MDM_V00_03_01 (June 22, 2017): Bug fix in MIACTEventListIRF

    MDM_V00_03_02 (June 22, 2017): Remove deprecated macros/convertSegueIntoIACTFormat.C (it works only in MDM_V02_00)

    MDM_V00_03_03 (June 29, 2017): Restore original binning after simulating sample from off distribution in MBinnedFullLkl; remove obsolete jointLkl.C; jointLklDM.C saves output plots with directory structure

    MDM_V00_03_04 (July 28, 2017): Fix smearing of dN/dE*Aeff by migration matrix and eReso+eBias; if no MIACTIRFandData object is found in input file, try CTAIRF format

  MDM_V00_04 (Oct 20, 2017): branch including the possibility of creating dNdE histograms with TF1 objects; include the possibility of defining dNdE as monochromatic line in the rc file and jointLklDM.C

    MDM_V00_04_00 (Oct 20, 2017): First release of branch

  v00.05 (Dec 10, 2018): First release branch of the GitHub era. Includes new naming convention for classes and new directory structure

    v00.05.00 (Dec 10, 2018): First release of branch

    v00.05.01 (Dec 11, 2018): Include fix to rootlogon.C to run on ROOT v6 by @TarekHC

  v00.06 (Jan 17, 2019): Release branch for the MAGIC DM workshop in Barcelona. Includes test data and macros.

    v00.06.00 (Jan 17, 2019): First release of branch

    v00.06.01 (Aug 01, 2019): Fix error messages when running convertGLikeInputFiles.C

  v00.07 (Aug 02, 2019): Add Cirelli histograms for ZZ, cc, tt, ee and hh channels; 
                         Fix (minor) bug in all Cirelli histos (all values below 1e-6 GeV-1 were set to 0);
                         jointLklDM can now read linear combination of channels from rcfile;
                         Add new GloryDuckLkl class (lkl vs <sv>) and the possibility to save results into this format
                         
    v00.07.00 (Aug 02, 2019): First release of branch 

  v00.08 (Aug 09, 2019): Content of bins in histograms parameterizing functions are assumed to be the value of such function at the center of the bin
                         Cirelli dN/dE histos are redone to cope with previous rule
                         
    v00.08.00 (Aug 09, 2019): First release of branch 

  v00.09 (Jul 30, 2020): Add possibility of producing DM search output in the GloryDuck format
                         Add script to compute DM limits confidence level bands
                         Add possibility to initialise IactEventListIrf from gammapy FITS files
                         Add brane tension plot when looking for branon DM
                         Add test suites for PoissonLkl.h, JointLkl.h and IactEventListIrf.h
                         Add the possibility of building gLike with cmake
                         Add metadata for publication in Zenodo and ESCAPE Zenodo community
                         
    v00.09.00 (Jul 30, 2020): First release of branch 

    v00.09.01 (Sep 02, 2020): Fix small bug when reading an input file (if you have not noticed this does not affect you)
                              Add the Zenodo references to the README (no effect on the code)

    v00.09.02 (Sep 14, 2020): Small changes related to adding the seed input string for the GloryDuck files in simulations
                              Fix bug in parabolas display

    v00.09.03 (Mar 12, 2021): Fix the quark term in the branon analysis (should not affect any other analysis)

  v00.10 (Dec  9, 2021): CMake becomes the only and improved code building method 
                         MIactEventListAndIRF deprecated (use v00.09 series if you need to convert data from the old format)
                         Root macros have been replaced by executables
                         In jointLklDM, add the possibility of simulating a DM signal with values of: process 
                           (annihilation or decay), channel (bb, tautau, ...), mass and alpha (<sv> or 1/tau) 
                           independent from those used to construct the likelihood to be maximized
                         In jointLklDM, add the possibility of analyzing FermiTables2016Lkl objects. This allows to reproduce,
                           e.g. the results of papers: Ackermann, M. et al. Phys. Rev. Lett., 115 (2015) 231301 (see 
                           rcfiles/LAT_dSph_2015_jointLklDM.rc) and Ahnen et al. JCAP 02 (2016) 039 (you need access to Segue 1 
                           MAGIC internal data for that, though)
                         Add neutrino and secluded gamma-ray production channels from Cirelli (arXiv:1012.4515)
                         Update documentation
                         Add metadata for automatic documentation in Zenodo entries
                         Many minor bug fixes    
                      
    v00.10.00 (Dec 09, 2021): First release of branch 

    v00.10.01 (Jan 21, 2022): Fix possibility of calling a null pointer when plotting the residual histograms for Iact1dBinnedLkl
                              Fix the format of the computeCLBands input files to make it compatible with the new output filename 
                              convention of jointLklDM
                              In the Iact1dBinnedLkl likelihood, avoid passing non-positive tau values for the normalization to 
                              the bins

    v00.10.01 (Jan 21, 2022): Fix .zenodo.json with correct version and publication date so that they are properly displayed at 
                              the Zenodo repository

  