This macro (present only in v00.09 branch) is used to convert files with data in the old MIACTEventListIRF format into the new IactEventListIrf one. 
Use it from root as:

`.x convertGLikeInputFiles.C(<oldfilename>,<newfilename>)`

After that you can discard your old data files.
The macro will disappear in future releases.