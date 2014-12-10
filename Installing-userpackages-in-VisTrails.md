Author: Wei Xu

# Prerequisites

1. Have a working VisTrails installed.
2. `git clone` VTTools from `https://github.com/Nikea/VTTools` and install with `python setup.py develop`
2. Enable existing NSLS-II packages in VisTrails to have a clean start.
    - Run `conda create -n vt_bare vttools -c tacaswell` to install all dependent modules from virtual environment.
    - Start VisTrails by running `python VisTrails/vistrails/run.py`.
    - In VisTrails main interface, go to "Preferences-->Packages" and enable "NSLS-II" packages.
3. Have a working user defined package, which includes all the functions that you want to integrate. Please make sure the docstring has all the input and output parameters in the correct format.
    - e.g. Create a Python file `tomo.py` that includes a few functions (load_data, phase_retrieval, gridrec, etc.).
    - To check up legal parameter types, please find dictionary variable `sig_map` in `VTTools/vttools/wrap_lib.py`

# Steps

1. Go to `VTTools/vttools/to_wrap`, put file `tomo.py`under it.
2. Go to `VTTools/vtmods/import_lists/modules.yaml`, append your modules there. Each module will show up as a single draggable box in VisTrails.
    - e.g. Create a new namespace "tomography", which will show up as a new group under group "NSLS-II". Add the following code in `modules.yaml`:

    # TOMOGRAPHY
    - func_name: load_data
      module_path: vttools.to_wrap.tomo
      namespace: tomography
    - func_name: save_data
      module_path: vttools.to_wrap.tomo
      namespace: tomography