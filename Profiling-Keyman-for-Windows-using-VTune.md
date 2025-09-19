Delphi apps in Keyman for Windows can be profiled with [Intel VTune](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler-download.html) and [map2pdb](https://github.com/andersmelander/map2pdb). Note that the binary map2pdb is often flagged as malware because it rewrites .exe files.

1. Configure your project linker options to output a Detailed map file.
1. Compile the project.
1. Execute map2pdb <map-filename> -bind
1. Make sure you copy both .pdb and .exe/dll if you need to put them in Progra mFiles etc
1. Profile the application with VTune (or whatever)

See also https://en.delphipraxis.net/topic/4853-map2pdb-profiling-with-vtune/

Note: I do a debug build, then copy the relevant executables into their install locations in order to get a good trace. VTune has a lot of hand-holding when you get started, so shouldn't be totally impossible to fathom ;-)
