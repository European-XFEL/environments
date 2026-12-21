# Environments

This repository is stored in the directory `/gpfs/exfel/sw/software/euxfel-environment-management` on Maxwell.

An environment is created per European XFEL experiment cycle, this is done so that previous environments are preserved for reproducibility. The files defining the environments are stored `./environments/${CYCLE}` (note: `./` refers to **this git repository**, not the GPFS software directory).

Each environment directory will have a few files:

- `pixi.toml` - manually curated, defines what packages we want to be installed, along with the required version ranges.
- `pixi.lock` - managed by Pixi, lists every package installed in the environment, with precise versions.

The Pixi tool is installed in a separate module (`module load exfel pixi`). This is required to create or modify the Python environments, but not to use them.

## Creating a New Specification

Create a new directory under either `./environments/${CYCLE}` or `./applications/${APPLICATION_NAME}/{APPLICATION_VERSION}` depending on whether the environment is intended to be a generic environment users will activate to write and execute their own code, or if the environment exists only to provide a specific application.

If a new **cycle environment** is being created, copy the `pixi.toml` file from the previous cycle and use it as a starting point. At this stage some pinned versions can be shifted, e.g. updating python to the latest release.

!!! info

    If the environment is likely to be used as a Jupyter kernel on Max-JHub then you need to take care to have the same versions of certain packages as the DESY environment where the user's Jupyter server runs, see [Interactive Plotting Issues in Jupyter Notebooks](#interactive-plotting-issues-in-jupyter-notebooks). The relevant packages are particularly those relating to IPython & matplotlib widgets, where interactive elements in notebooks talk to the kernel.

Otherwise create a standard `pixi.toml` file defining the channels and the dependencies you require.

Once all required dependencies have been added to the dependencies list, carry on with the instructions in [Locking and Installing an Environment](#locking-and-installing-a-new-environment), as well as [Creating a Modulefile](#creating-a-modulefile).

### Locking and Installing a New Environment

First run `module load exfel pixi`, to make Pixi available.

Now, `cd` into the directory of the environment you are working on (e.g. `cd ./environments/202701`), and run the following command:

```bash
pixi install
```

This will figure out all the packages required, write the lock file, then create the environment and install the necessary packages into it.
If it fails because the required packages are not all compatible, change `pixi.toml` and try again.

Once the environment has successfully been created, commit both `pixi.toml` and `pixi.lock` to the git repository to record the environment details:

```bash
git add .

git commit -m "Add environment for cycle 202701"
```

When creating a new cycle environment, the `current-python-env` symlink in this repository should be updated. This gives scripts a convenient way to refer to the current cycle environment.

### Modifying Existing Specifications

To add a new package to an existing environment, add a line in `pixi.toml`, under `[dependencies]` for a conda package or under `[pypi-dependencies]` for a PyPI package. You can also use the `pixi add` command to do this.

Then run `pixi install` to install the new package to the environment & add it to the lock file. Finally, commit the changes:

```bash
git add .

git commit -m "Add XYZ to 202701 environment"
```

To update a package that's already installed, use `pixi update <package>`. It will usually ignore new package versions until they are 7 days old, to give people a chance to spot malicious code before we pull it in. You can make exceptions to this in the `[exclude-newer]` (conda) and `[pypi-exclude-newer]` (PyPI) sections.

After updating the package, run `pixi install`, and again, commit the changes:

```bash
git add .

git commit -m "Update XYZ to v2.1 in 202701 environment"
```

## Creating a Modulefile

If you are updating an environment, the modulefile does not require changes. If you've created a new environment, you need to create a module file for it so that users can easily activate it.

The module definitions also live in this repository (in `modules/`), and new or modified module files should be committed. The module system finds them in `/gpfs/exfel/sw/software/xfel_modules`, which is a symlink.

### 1. Adapt Existing Modulefile

If this is a new cycle environment (or similar to an existing one) then you can copy an existing modulefile and adjust the paths.

### 2. Create Via `sh-to-mod`

For other kinds of environment, the module system has a `sh-to-mod` helper to convert an activation script into a module file.

```shell
$ module load exfel mambaforge

$ export TERM=xterm-256color  # some of the changes made by activation depend on an interactive coloured terminal so make sure TERM is set

$ echo "conda activate 202301" > "activate"

$ module sh-to-mod bash ./activate

#%Module
prepend-path    PATH /gpfs/exfel/sw/software/mambaforge/22.11/envs/202301/bin
prepend-path    XML_CATALOG_FILES file {///gpfs/exfel/sw/software/mambaforge/22.11/envs/202301/etc/xml/catalog file} ///etc/xml/catalog
setenv          CONDA_DEFAULT_ENV 202301
setenv          CONDA_PREFIX /gpfs/exfel/sw/software/mambaforge/22.11/envs/202301
setenv          CONDA_PROMPT_MODIFIER {(202301) }
setenv          CONDA_SHLVL 1
setenv          GSETTINGS_SCHEMA_DIR_CONDA_BACKUP /gpfs/exfel/sw/software/mambaforge/22.11/envs/202301/share/glib-2.0/schemas
```

This module file is enough to activate a conda environment assuming that `mambaforge` is already loaded. Given that's not necessarily the case there are a few modifications that should be made to this file:

1. Add help and description:

    ```tcl
    proc ModulesHelp {} {
        puts stdout    "Mamba environment for cycle 202301"
    }

    module-whatis  "Module loads the mamba environment for cycle 202301"
    ```

2. Add a call to the `metrics.sh` script which tracks module activations:

    ```tcl
    if { [ module-info mode load ] } {
        system    "/gpfs/exfel/sw/software/local/etc/metrics.sh 'mamba/202301'"
    }
    ```

3. Optionally, create scripts for other shells (`konsh`, `fish`) and use a switch case to support them:

    ```tcl
    switch -- [module-info shelltype] {
            sh {
              ...
            }
            fish {
              ...
            }
    ```

Note that this will *semi* work even without `module load mambaforge`. Python will work correctly as will its dependencies however `conda`/`mamba` commands will not work.

### 3. Direct `system` Calls

Use `system` calls to directly call `conda activate ...;` in the user shell. This works as well as normally calling the activate commands, but can cause **large amounts of latency** due to the activate command accessing a lot of files.

??? note "Example module file"

    ```tcl
    #%Module 1.0
    proc ModulesHelp {} {
        puts stdout    "Mamba environment for cycle 202301"
    }

    module-whatis  "Module loads the mamba environment for cycle 202301"

    module load mambaforge

    # NOTE: the final semicolon is required
    puts stdout "mamba activate 202301;"
    ```

### Setting a Default Modulefile

To set a default modulefile, go to the directory the modulefile is in (for cycle environments that would be `/gpfs/exfel/sw/software/xfel_modules/exfel-python`) and create a file called `.version` containing:

```tcl
#%Module1.0
set ModulesVersion "{NEW_CYCLE_NUMBER}"
```

This will set the default for that directory to the new cycle number.

## Creating a Kernel for Max-JHub

The following directory contains kernels which are automatically on the kernel list on Max-JHub:

```shell
/gpfs/exfel/sw/software/local/share/jupyter/kernels
```

To add a new kernel, create a new directory in this location with the name of the kernel, and then create a `kernel.json` file in that directory with the following contents:

```json
{
  "argv": [
    "${PYTHON_PATH}",
    "-m",
    "ipykernel_launcher",
    "-f",
    "{connection_file}"
  ],
  "env": {
    "PYTHONWARNINGS": ""
  },
  "display_name": "xfel (202701)",
  "language": "python"
}
```

The `display_name` is what will be displayed in the Max-JHub kernel list, this should be descriptive and (if for a cycle environment) include the cycle number.

Replace `${PYTHON_PATH}` with the path to the python executable for the environment, this can be easily found by loading/activating the environment and running `which python`.

For cycle environments, also update the `xfel-current` kernel to point to the new Python environment. This can be done at the same time as making the new kernel, or a week or two later.

## FAQ

### Interactive Plotting Issues in Jupyter Notebooks

If an environment has issues with interactive plotting in Jupyter notebooks it is likely that the packages in it are out of sync with those in the environment running Jupyter/JupyterLab on Max-JHub.

The module used for Max-JHub is mentioned on the DESY documentation page here: <https://confluence.desy.de/display/MXW/JupyterHub+on+Maxwell>. Currently this is `conda/3.8`.

You should load that environment and then check the versions of the following packages:

- ipympl
- ipywidgets
- matplotlib

And pin them to be the same as the versions currently used by Max-JHub. Currently (August 2023) this means:

```text
- ipympl=0.9.3
- ipywidgets=7.7.0
- matplotlib=3.5.2
```
