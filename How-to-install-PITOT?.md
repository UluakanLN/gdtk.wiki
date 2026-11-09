# PITOT3 Installation Manual
## Installation of PITOT3 with Legacy NASA CEA2 in an Existing GDTK/Eilmer Environment

**Operating system:** Ubuntu Linux (x86-64)  
**Installation method:** GDTK source installation using GNU Make  
**GDTK repository:** https://github.com/gdtk-uq/gdtk  
**CEA2 source:** Stanford University's legacy NASA CEA2 archive  
**Installation record:** 3 November 2026

---

## 1. Introduction and Scope

This document describes the installation of PITOT3 within an existing, functional GDTK/Eilmer installation.

The procedure assumes that Eilmer has already been compiled and installed successfully and that the user can run CFD simulations.

PITOT3 is a Python 3-based impulse facility simulation program that uses the GDTK gas-dynamics infrastructure. In particular, it requires the legacy NASA CEA2 program to perform equilibrium-gas calculations.

The installation described here involved three main stages:

1. Resolving a missing symbol in the GDTK equilibrium chemistry library.
2. Obtaining, compiling, and integrating the legacy NASA CEA2 program.
3. Installing PITOT3 and conducting initial verification tests.

**Important:** The CEA2 makefile documented here is a custom integration makefile, not an official NASA or University of Queensland distribution.

## 2. Initial System Configuration

### 2.1 Existing directory structure

The following directories were already available or created during installation:

```text
/home/cookiemonster/
├── gdtk/
│   ├── src/
│   │   ├── gas/
│   │   ├── kinetics/
│   │   ├── eilmer/
│   │   ├── pitot3/
│   │   └── extern/
│   │       └── eqc/
│   │           └── source/
│   ├── extern/
│   │   └── cea2/
│   └── examples/
│       └── pitot3/
└── gdtkinst/
    ├── bin/
    ├── lib/
    └── share/
```

The directories serve different purposes:

- `gdtk/src`: source code for GDTK applications and libraries.
- `gdtk/extern/cea2`: separately obtained legacy CEA2 source code.
- `gdtk/examples/pitot3`: example PITOT3 simulations.
- `gdtkinst`: destination for installed executables, libraries, and supporting data.

### 2.2 Existing `.bashrc` environment

Before PITOT3 installation, the following lines were present in `~/.bashrc`:

```bash
export PATH=$HOME/opt/ldc2/bin:$PATH
export DGD_REPO=$HOME/gdtk
export DGD=${HOME}/gdtkinst
export PATH=$PATH:$DGD/bin
export PATH=$PATH:${DGD}/bin:${HOME}/opt/ldc2/bin
export DGD_LUA_PATH=$DGD/lib/?.lua
export DGD_LUA_CPATH=$DGD/lib/?.so
export PYTHONPATH=${PYTHONPATH}:${DGD}/lib
export RUBYPATH=${RUBYPATH}:${DGD}/lib
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${DGD}/lib
```

These settings were retained. Some `PATH` entries are redundant, but this did not prevent installation.

After PITOT3 installation, the following additional lines were required:

```bash
export PITOT3_DATA=$DGD/share/pitot3_data
export PYTHONPATH=$PYTHONPATH:$DGD/bin
```

The configuration is activated using:

```bash
source ~/.bashrc
```

## 3. Initial Attempt to Install PITOT3

The first installation attempt used:

```bash
cd ~/gdtk/src/pitot3
make install
```

The official PITOT3 makefile defines the following dependency locations:

```makefile
INSTALL_DIR ?= $(HOME)/gdtkinst

GAS_DIR := ../gas
CEA_DIR := ../../extern/cea2
```

Its installation procedure first calls:

```makefile
$(MAKE) -C $(GAS_DIR) install
```

and subsequently:

```makefile
$(MAKE) -C $(CEA_DIR) install
```

After these dependencies, the makefile installs PITOT3 itself.

Therefore, running `make install` under `src/pitot3` does not immediately install only PITOT3. It also invokes installation targets for its dependencies.

### 3.1 First installation error: missing `satpt` symbol

The first installation attempt failed during the GDTK gas-library installation:

```text
/home/cookiemonster/gdtk/src/gas/../kinetics/equilibrium_update.d:144:
undefined reference to `satpt'

collect2: error: ld returned 1 exit status
Error: /usr/bin/cc failed with status: 1

make[1]: *** [makefile:228: gas-calc] Error 1
make[1]: Leaving directory '/home/cookiemonster/gdtk/src/gas'
make: *** [makefile:13: install] Error 2
```

**Interpretation**

The failure occurred when the linker attempted to build the `gas-calc` executable.

The D-language equilibrium update code referenced the function `satpt()`, but the linker could not resolve the symbol from the available compiled libraries.

This was not a missing NASA CEA2 error. It involved the separate GDTK EQC (equilibrium chemistry) library.

### 3.2 Investigation of the EQC library

The relevant source directory was:

```bash
cd ~/gdtk/src/extern/eqc/source
```

The first diagnostic command was:

```bash
nm -A libeqc.a | grep -w satpt
```

Initially, this produced no output.

The source code was then inspected:

```bash
grep -n 'int satpt(' eqc.c
```

Result:

```text
49:int satpt(double p,double T, double Gc, int ic, double* X0,int nsp,int nel,double* lewis,double* M,double* a,double* X1, int verbose){
```

This confirmed that `satpt()` existed in the source code.

Next:

```bash
nm -A eqc.o | grep -w satpt
```

Initially, this also produced no output.

These observations suggested that the existing EQC object files or static library were incomplete, outdated, or otherwise inconsistent with the available source code.

### 3.3 Solution: Recompile EQC

The following commands were executed:

```bash
cd ~/gdtk/src/extern/eqc/source

make clean
make
```

After rebuilding, the symbols were checked again:

```bash
nm -A eqc.o | grep satpt
nm -A libeqc.a | grep satpt
```

Relevant output:

```text
eqc.o:0000000000000010 T satpt
eqc.o:                 U solve_satpt

libeqc.a:satpt.o:0000000000000000 T solve_satpt
libeqc.a:eqc.o:0000000000000010 T satpt
libeqc.a:eqc.o:                 U solve_satpt
```

In `nm` output:

- `T`: symbol defined in the text/code section.
- `U`: undefined within this particular object file; the symbol must be resolved elsewhere during linking.

The results confirmed that both `satpt()` and `solve_satpt()` were now defined in the static EQC library.

### 3.4 Rebuild and install the gas library

The failed program was rebuilt directly:

```bash
cd ~/gdtk/src/gas
make gas-calc
```

This command completed without errors.

The gas-library installation was then completed:

```bash
make install
```

This also completed successfully.

**Outcome:** The original linker problem was resolved. The later PITOT3 installation proceeded beyond the gas-library stage.

### 3.5 Why the error occurred even though Eilmer worked

Eilmer had already been installed and was capable of running CFD simulations before PITOT3 installation.

However, working Eilmer executables do not imply that every independent GDTK program or build target has been compiled successfully.

The PITOT3 installation invokes the gas-library installation, which includes building and installing supporting applications such as `gas-calc`.

The `satpt` problem was therefore exposed during the additional build process.

The exact reason the earlier EQC object files lacked the symbol was not established. Recompilation corrected the observed problem.

## 4. NASA CEA2 Dependency

### 4.1 Why CEA2 is required

PITOT3 uses the GDTK gas library, including `CEAGas`, to perform equilibrium gas-property calculations.

The relevant GDTK implementation is:

```text
gdtk/src/gas/cea_gas.d
```

The code expects a legacy CEA2 executable at:

```text
$DGD/bin/cea2
```

and supporting thermochemical input databases in:

```text
$DGD/share/cea-cases/
```

The separate legacy source directory expected by the PITOT3 makefile is:

```text
gdtk/extern/cea2/
```

This is different from:

```text
gdtk/src/extern/eqc/
```

**EQC and NASA CEA2 are separate equilibrium chemistry implementations and should not be confused.**

### 4.2 Why the modern NASA CEA repository was not used

NASA maintains a newer CEA repository:

https://github.com/nasa/cea

However, this repository uses a newer build and software interface.

The investigated version includes a makefile with Python-related targets such as:

```makefile
.PHONY: py-clean py-rebuild

PYTHON ?= python
PIP ?= $(PYTHON) -m pip
PY_BUILD_DIR ?= build/py-build
PIP_EDITABLE_FLAGS ?= --no-build-isolation

py-clean:
	rm -rf $(PY_BUILD_DIR)

py-rebuild: py-clean
	$(PIP) install -e . $(PIP_EDITABLE_FLAGS)
```

This makefile is not suitable as a direct replacement for PITOT3's CEA2 dependency because it does not provide the expected legacy executable installation procedure or an `install` target.

The modern CEA installation was therefore not used.

## 5. Obtaining Legacy NASA CEA2 from Stanford University

### 5.1 Source archive

Legacy CEA2 files were obtained from the Stanford University archive:

https://web.stanford.edu/~cantwell/AA283_Course_Material/AA283_Resources/CEAforIntelMac/CEAexec/CEA%2BFortran/cea/

Stanford also provides a CEA installation guide:

https://web.stanford.edu/~cantwell/AA283_Course_Material/AA283_Resources/CEAforIntelMac/cea_how_to_mtnlion.pdf

The Stanford instructions were written for macOS, but the basic GNU Fortran compilation procedure was applicable to the Ubuntu installation.

### 5.2 Downloaded files

The following files were obtained:

| Filename | Description |
|---|---|
| `cea2.f` | Main legacy CEA2 Fortran source |
| `cea.inc` | Fortran include file |
| `thermo.inp` | Thermodynamic database input |
| `trans.inp` | Transport-property database input |
| `cea2.inp` | Example CEA2 input |
| `b1b2b3.f` | Auxiliary Fortran program |
| `syntax.f` | Auxiliary Fortran program |

The auxiliary programs were not needed for the installation performed here.

### 5.3 Download destination

The source files were placed directly in:

```bash
~/gdtk/extern/cea2
```

A separate directory under `~/` was not necessary.

A terminal-based download procedure is:

```bash
cd ~/gdtk/extern/cea2

BASE="https://web.stanford.edu/~cantwell/AA283_Course_Material/AA283_Resources/CEAforIntelMac/CEAexec/CEA%2BFortran/cea"

for f in cea2.f cea.inc thermo.inp trans.inp cea2.inp; do
    curl -fL -o "$f" "$BASE/$f"
done
```

The files can also be saved individually using the browser's **Save Link As** option.

### 5.4 Download error: SSL certificate verification

During downloading, the following error occurred:

```text
curl: (60) SSL certificate problem:
unable to get local issuer certificate
```

The error meant that `curl` could not establish a trusted certificate chain for the HTTPS connection.

Recommended troubleshooting commands:

```bash
sudo apt update
sudo apt install --reinstall ca-certificates
sudo update-ca-certificates
```

A browser-based download was also identified as an alternative.

The files were eventually downloaded successfully. The precise method that resolved the local SSL issue was not recorded.

Disabling HTTPS certificate verification with `curl -k` was not recommended.

### 5.5 Verify the downloaded files

The following command was used:

```bash
file cea2.f cea.inc thermo.inp trans.inp cea2.inp
```

Actual output:

```text
cea2.f:     FORTRAN program, ASCII text
cea.inc:    FORTRAN program, ASCII text
thermo.inp: ASCII text
trans.inp:  ASCII text
cea2.inp:   ASCII text
```

This confirmed that the downloaded files had the expected text/source formats rather than containing an HTML error page.

## 6. Compiling Legacy NASA CEA2

### 6.1 Fortran compiler

The required compiler is GNU Fortran (`gfortran`).

On Ubuntu, it can be installed using:

```bash
sudo apt install gfortran
```

Verify the compiler:

```bash
gfortran --version
```

### 6.2 Compile CEA2

Compilation was performed directly from the legacy source:

```bash
cd ~/gdtk/extern/cea2

gfortran -o cea2 cea2.f
```

This created the `cea2` executable in the same directory.

The source files were not modified.

### 6.3 Verify the executable

The following command was used:

```bash
file cea2
```

Actual result:

```text
cea2: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=7197acfe99609e67deb8d5b35868a1f55d9cd2d1, for GNU/Linux 3.2.0, not stripped
```

This confirmed that a Linux x86-64 executable had been produced.

## 7. Generating the CEA2 Databases

The legacy CEA2 program uses binary thermochemical database files, which can be generated from the corresponding input databases.

### 7.1 Generate `thermo.lib`

From the CEA2 source directory:

```bash
printf 'thermo\n' | ./cea2
```

CEA2 displayed:

```text
ENTER INPUT FILE NAME WITHOUT .inp EXTENSION.
THE OUTPUT FILES FOR LISTING AND PLOTTING WILL HAVE
THE SAME NAME WITH EXTENSIONS .out AND .plt RESPECTIVELY
```

The program was supplied with the input prefix `thermo`, corresponding to `thermo.inp`.

### 7.2 Generate `trans.lib`

The same procedure was applied to the transport database:

```bash
printf 'trans\n' | ./cea2
```

### 7.3 Verify generated files

The following command was used:

```bash
ls -lh cea2 thermo.lib trans.lib
```

Actual output:

```text
-rwxr-xr-x 1 cookiemonster cookiemonster 423K Nov  3 15:47 cea2
-rw-r--r-- 1 cookiemonster cookiemonster 594K Nov  3 16:26 thermo.lib
-rw-r--r-- 1 cookiemonster cookiemonster  35K Nov  3 16:27 trans.lib
```

All three files existed and had nonzero sizes.

**Outcome:** Legacy CEA2 compiled successfully and generated its thermodynamic and transport database files.

This verified basic execution, but not yet the numerical correctness of an equilibrium-gas calculation.

## 8. Creating the CEA2 Makefile for GDTK Integration

### 8.1 Reason for a custom makefile

The official PITOT3 makefile invokes:

```makefile
$(MAKE) -C $(CEA_DIR) install
```

where:

```makefile
CEA_DIR := ../../extern/cea2
```

Consequently, it expects `gdtk/extern/cea2` to contain a makefile with an `install` target.

The Stanford legacy CEA2 files did not provide a verified GDTK-compatible installation makefile.

A custom makefile was therefore prepared.

### 8.2 Custom CEA2 makefile

The file was created using:

```bash
cd ~/gdtk/extern/cea2
nano makefile
```

The following content was used:

```makefile
INSTALL_DIR ?= $(HOME)/gdtkinst

FC = gfortran

.PHONY: all install clean

all: cea2

cea2: cea2.f cea.inc
	$(FC) -o cea2 cea2.f

install: cea2
	mkdir -p $(INSTALL_DIR)/bin
	mkdir -p $(INSTALL_DIR)/share/cea-cases
	cp -f cea2 $(INSTALL_DIR)/bin/
	cp -f thermo.inp trans.inp $(INSTALL_DIR)/share/cea-cases/

clean:
	rm -f cea2
```

**Note:** Makefile recipe lines must begin with TAB characters rather than ordinary spaces.

### 8.3 Explanation of the makefile

`INSTALL_DIR` defines the destination for installed software:

```makefile
INSTALL_DIR ?= $(HOME)/gdtkinst
```

`FC` specifies the Fortran compiler:

```makefile
FC = gfortran
```

The compilation rule:

```makefile
cea2: cea2.f cea.inc
	$(FC) -o cea2 cea2.f
```

creates the executable from the source file if the executable is missing or its dependencies have changed.

The `install` rule:

```makefile
install: cea2
```

ensures the executable is available before installation.

The installation commands place:

```text
cea2 → ~/gdtkinst/bin/cea2
```

and:

```text
thermo.inp → ~/gdtkinst/share/cea-cases/thermo.inp
trans.inp  → ~/gdtkinst/share/cea-cases/trans.inp
```

These destinations are based on the paths explicitly expected by GDTK's `cea_gas.d` implementation.

The `.lib` files generated during the preliminary test were not required to be copied into the installation directory. GDTK's `CEAGas` implementation can generate them in a calculation's working directory using the installed CEA2 executable and `.inp` databases.

### 8.4 Avoiding duplicate compilation

CEA2 had already been compiled manually.

With the executable present and newer than its source dependencies, GNU Make did not need to compile the same program again.

Therefore, executing PITOT3's `make install` did not inherently require a duplicate CEA2 compilation.

## 9. Final PITOT3 Installation

After successfully installing the GDTK gas library and preparing the CEA2 makefile, the following command was executed again:

```bash
cd ~/gdtk/src/pitot3
make install
```

### 9.1 Successful gas-library installation

The terminal displayed:

```text
installing gas library
make -C ../gas install
```

The installation copied programs and libraries into `~/gdtkinst`.

This stage completed without errors.

### 9.2 Successful CEA2 installation

The terminal then displayed:

```text
installing cea
make -C ../../extern/cea2 install
```

The custom CEA2 makefile executed:

```text
mkdir -p /home/cookiemonster/gdtkinst/bin
mkdir -p /home/cookiemonster/gdtkinst/share/cea-cases
cp -f cea2 /home/cookiemonster/gdtkinst/bin/
cp -f thermo.inp trans.inp /home/cookiemonster/gdtkinst/share/cea-cases/
```

This stage completed without errors.

### 9.3 Successful PITOT3 installation

The subsequent commands installed:

- `pitot3.py`
- `pitot3_condition_builder.py`
- `pitot3_utils/`
- `pitot3_data/`

The final terminal output was:

```text
-----------------------------------------
pitot3 should now be installed.
-----------------------------------------
```

**Outcome:** All three installation stages completed successfully.

## 10. Post-Installation Environment Configuration

The following lines should be present in `~/.bashrc`:

```bash
export PITOT3_DATA=$DGD/share/pitot3_data
export PYTHONPATH=$PYTHONPATH:$DGD/bin
```

After editing:

```bash
source ~/.bashrc
```

The resulting paths can be checked with:

```bash
which pitot3.py
which cea2
echo "$PITOT3_DATA"
```

Expected installation paths:

```text
/home/cookiemonster/gdtkinst/bin/pitot3.py
/home/cookiemonster/gdtkinst/bin/cea2
/home/cookiemonster/gdtkinst/share/pitot3_data
```

The installation does not require replacing the existing Eilmer executable or using a separate `gdtkinst` directory.

## 11. Initial Verification of PITOT3

### 11.1 CLI verification

The following command was executed:

```bash
pitot3.py --help
```

It completed successfully, confirming that the PITOT3 executable was accessible from the terminal and could display its command-line interface.

This command can be executed from any working directory when `$DGD/bin` is included in `PATH`.

### 11.2 Available examples

The examples are located in:

```text
~/gdtk/examples/pitot3/
```

Several example configurations were present, including:

```text
x2_cold_driver_air_theory
x2_cold_driver_co2_theory
x2_titan_nrst
x2_uranus_entry_with_secondary_driver_theory
x2_venus_theory
x2_zander_condition_air_theory
x3_hayabusa_condition_air_theory
```

The selected first test case was:

```text
x2_zander_condition_air_theory
```

### 11.3 Test-case configuration

The example directory contains:

```text
x2_zander_condition_air_theory.yaml
x2_zander_condition_air_theory.sh
```

The YAML configuration includes these principal parameters:

```yaml
mode: 'fully_theoretical'
output_filename: 'x2_zander_condition_air_theory'

facility: 'x2_nozzle'
driver_condition: 'x2-lwp-2.0mm-0'

test_gas_gas_model: 'CEAGas'
test_gas_name: 'n2-o2-with-ions'

p1: 3000.0
p5: 10.0

acceleration_tube_expand_to: 'shock_speed'

area_ratio: 5.64

cone_half_angle_degrees: 15.0
wedge_angle_degrees: 54.0
```

The key parameter for the installation test is:

```yaml
test_gas_gas_model: 'CEAGas'
```

This means the test is suitable for exercising the CEA2-based equilibrium gas-model interface.

### 11.4 Running the example

The example shell script contains:

```bash
pitot3.py --config_file x2_zander_condition_air_theory.yaml
```

For the inspected PITOT3 version, the explicitly defined command-line option is:

```bash
--config_filename
```

The recommended full command is therefore:

```bash
cd ~/gdtk/examples/pitot3/x2_zander_condition_air_theory

pitot3.py --config_filename x2_zander_condition_air_theory.yaml
```

Alternatively, run the provided shell script if its command-line option is accepted by the installed version:

```bash
bash x2_zander_condition_air_theory.sh
```

**Status at the time of writing:** The example was started and appeared to be running. Successful completion and numerical validation had not yet been confirmed.

## 12. Troubleshooting Summary

| Problem | Cause or interpretation | Resolution |
|---|---|---|
| `undefined reference to satpt` | EQC symbol missing from the linked build | Rebuild EQC using `make clean && make`, then rebuild `gas-calc` |
| `nm` gives no `satpt` output | Required symbol not present in inspected binary | Check `eqc.c` and rebuild EQC |
| `No rule to make target install` | CEA2 directory does not provide an `install` target | Add a compatible CEA2 makefile |
| `No such file or directory` at CEA2 stage | Missing CEA2 source directory or files | Populate `gdtk/extern/cea2` |
| `curl: (60) SSL certificate problem` | HTTPS certificate chain could not be verified | Check/update CA certificates or download using the browser |
| `cea2` executable missing | CEA2 not compiled or not installed | Compile with `gfortran` and install to `$DGD/bin` |
| `thermo.lib` missing | Thermodynamic binary database not generated | Run CEA2 with the `thermo` input prefix |
| `trans.lib` missing | Transport binary database not generated | Run CEA2 with the `trans` input prefix |
| `pitot3.py: command not found` | Executable directory not in `PATH`, or installation incomplete | Check `$DGD/bin`, `PATH`, and installation files |
| `ModuleNotFoundError: yaml` | Python YAML dependency unavailable | Install PyYAML for the Python interpreter in use |
| `Text file busy` | Attempt to overwrite an executable currently in use | Stop running simulations before reinstalling shared executables |
| Example script rejects `--config_file` | CLI spelling differs between example and installed program | Use `--config_filename` |

## 13. Final Installation Structure

After successful installation, the essential directory layout is:

```text
~/gdtk/
├── src/
│   ├── gas/
│   ├── pitot3/
│   │   ├── makefile
│   │   ├── pitot3.py
│   │   ├── pitot3_utils/
│   │   └── pitot3_data/
│   └── extern/
│       └── eqc/
│           └── source/
├── extern/
│   └── cea2/
│       ├── makefile
│       ├── cea2.f
│       ├── cea.inc
│       ├── cea2
│       ├── thermo.inp
│       ├── trans.inp
│       ├── thermo.lib
│       └── trans.lib
└── examples/
    └── pitot3/

~/gdtkinst/
├── bin/
│   ├── cea2
│   ├── pitot3.py
│   └── pitot3_condition_builder.py
├── lib/
│   ├── libgas.so
│   ├── libeqc.so
│   ├── gdtk/
│   └── pitot3_utils/
└── share/
    ├── cea-cases/
    │   ├── thermo.inp
    │   └── trans.inp
    └── pitot3_data/
```

The full directories also contain other Eilmer and GDTK installation files.

## 14. Final Status and Limitations

The following operations were successfully completed:

- Recompilation of the EQC library.
- Resolution of the `satpt` linker error.
- Compilation and installation of `gas-calc`.
- Download and compilation of legacy NASA CEA2.
- Generation of CEA2 thermodynamic and transport databases.
- Integration of CEA2 through a custom makefile.
- Successful execution of PITOT3's `make install`.
- Successful display of PITOT3's help menu.
- Initiation of an equilibrium-gas PITOT3 example.

The following items remain to be verified:

1. Successful completion of the example PITOT3 simulation.
2. Correct operation of CEA2 when called through GDTK during a complete facility calculation.
3. Numerical agreement with published or independently validated reference results.
4. Compatibility of the Stanford legacy CEA2 version with all equilibrium-gas models supported by PITOT3.

The original UQ-maintained CEA2 version may have included modifications not present in the Stanford archive. Therefore, successful installation alone does not establish complete equivalence between the two versions.

## 15. References and Official Sources

1. **GDTK repository:**  
   https://github.com/gdtk-uq/gdtk

2. **PITOT3 installation makefile:**  
   https://github.com/gdtk-uq/gdtk/blob/master/src/pitot3/makefile

3. **GDTK CEA gas-model implementation:**  
   https://github.com/gdtk-uq/gdtk/blob/master/src/gas/cea_gas.d

4. **GDTK EQC build makefile:**  
   https://github.com/gdtk-uq/gdtk/blob/master/src/extern/eqc/source/makefile

5. **Stanford University — legacy NASA CEA2 files:**  
   https://web.stanford.edu/~cantwell/AA283_Course_Material/AA283_Resources/CEAforIntelMac/CEAexec/CEA%2BFortran/cea/

6. **Stanford University — CEA installation guide:**  
   https://web.stanford.edu/~cantwell/AA283_Course_Material/AA283_Resources/CEAforIntelMac/cea_how_to_mtnlion.pdf

7. **NASA CEA GitHub repository (modern version):**  
   https://github.com/nasa/cea

8. **PITOT3 example configuration:**  
   https://github.com/gdtk-uq/gdtk/tree/master/examples/pitot3/x2_zander_condition_air_theory

---

**Document status:** Installation procedure documented and installation verified; complete numerical validation pending.
