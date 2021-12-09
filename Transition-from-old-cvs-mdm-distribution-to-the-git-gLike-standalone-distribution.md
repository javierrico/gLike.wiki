

In order allow for gLike future expansion, several actions were taken when moving from the old cvs mdmd to the new git gLike standalone distribution:
- gLike classes have been removed from the dark matter oriented mdm library and the resulting standalone gLike distribution has been moved to the gitHub repository
- More importantly, the naming convention of the different classes have changed. The following table provides the correspondence between old and new class names


 |Class old name| Class new name|
  |----:|-----:|
  |`MLkl`  | [`Lkl`](https://github.com/javierrico/gLike/blob/master/include/Lkl.h) |
  |`MJointLkl`  | [`JointLkl`](https://github.com/javierrico/gLike/blob/master/include/JointLkl.h) |
  |`MFullLkl`  | [`Iact1dUnbinnedLkl`](https://github.com/javierrico/gLike/blob/master/include/Iact1dUnbinnedLkl.h) |
  |`MBinnedFullLkl`  | [`Iact1dBinnedLkl`](https://github.com/javierrico/gLike/blob/master/include/Iact1dBinnedLkl.h) |
  |`MBinnedFluxLkl`  | [`FermiTables2016Lkl`](https://github.com/javierrico/gLike/blob/master/include/FermiTables2016Lkl.h) |
  |`MPoissonLkl`  | [`PoissonLkl`](https://github.com/javierrico/gLike/blob/master/include/PoissonLkl.h) |
  |`MParabolaLkl`  | [`ParabolaLkl`](https://github.com/javierrico/gLike/blob/master/include/ParabolaLkl.h) |
  |[`MIACTEventListIRF`](https://github.com/javierrico/gLike/blob/master/include/MIACTEventListIRF.h)|[`IactEventListIrf`](https://github.com/javierrico/gLike/blob/master/include/IactEventListIrf.h)| 


- These changes should be transparent to the user except for two aspects:
	- The class names are used in the rcfile for the definition of the joint likelihood, and the new naming convention should be used from now on. This means that if you used to run gLike in the old mdm times, you need to change your rcfiles according to the previous table.
	- Data+IRF input files produced in the format defined in [`MIACTEventListIRF`](https://github.com/javierrico/gLike/blob/master/include/MIACTEventListIRF.h) will not work anymore. The new files should store data+IRF in the format defined in [`IactEventListIrf`](https://github.com/javierrico/gLike/blob/master/include/IactEventListIrf.h). In order to facilitate the conversion, the macro [`convertGLikeInputFiles.C`](https://github.com/javierrico/gLike/blob/master/scripts/convertGLikeInputFiles.C) is provided (v00.09 only). Run the macro from release v00.06.01 in compiled mode. For this purpose, the old class [`MIACTEventListIRF`](https://github.com/javierrico/gLike/blob/master/include/MIACTEventListIRF.h) has also not been yet removed from gLike yet. Both [`convertGLikeInputFiles.C`](https://github.com/javierrico/gLike/blob/master/scripts/convertGLikeInputFiles.C) and [`MIACTEventListIRF`](https://github.com/javierrico/gLike/blob/master/include/MIACTEventListIRF.h) were removed from the gLike distribution since v00.10

- Remember also to define the environment variable GLIKESYS pointing to your build gLike directory, e.g., for bash:

    `export GLIKESYS="/Users/rico/gLike/build"`

    and include it in the library path, eg. for Mac:

    `export DYLD_LIBRARY_PATH="${GLIKESYS}:${DYLD_LIBRARY_PATH}"`