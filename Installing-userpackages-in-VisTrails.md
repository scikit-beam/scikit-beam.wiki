Author: Wei Xu

# Prerequisites

1. Have a working VisTrails installed.
2. Enable existing NSLS-II packages in VisTrails to have a clean start.
    - Run `conda create -n vt_bare vttools -c tacaswell` to install all dependent modules.
    - Start VisTrails by running `python VisTrails/vistrails/run.py`.
    - In VisTrails main interface, go to "Preferences-->Packages" and enable "NSLS-II" packages.
3. Have a working user defined package, which includes all the functions that you want to integrate. 
    - e.g. Create a Python file tomo.py that includes a few functions (load_data, phase_retrieval, gridrec, etc.).

# Steps

1. 
