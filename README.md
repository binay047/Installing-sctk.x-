# Installing Superconducting-Toolkit (`sctk.x`) with Quantum ESPRESSO

## Theory
Superconducting-Toolkit (`sctk.x`) is a first-principles Fortran program package based on Density Functional Theory for Superconductors (SCDFT). It evaluates superconducting transition temperatures ($T_c$) and superconducting gaps ($\Delta_{n\mathbf{k}}$) and, with finite-momentum pairing, coherence lengths ($\xi_0$) and magnetic penetration depths ($\lambda_L$), without an empirical Coulomb parameter $\mu^*$. It uses normal-state Kohn-Sham states, phonons and electron-phonon matrix elements from Quantum ESPRESSO (QE), and a screened Coulomb kernel that it computes itself. SCTK is distributed as an add-on source tree: applying `patch.diff` modifies the QE sources, and `make pw ph pp sctk` then builds the patched QE programs and `sctk.x` into `q-e/bin/`. The QE branch and the SCTK branch must belong together (QE `master` with SCTK `main`), otherwise the patch does not apply cleanly. Running `configure` detects the Fortran compiler, MPI, BLAS/LAPACK and FFTW and writes `make.inc`.

## Procedure

### 1. Install Required System Dependencies
```bash
sudo apt update
sudo apt install -y build-essential gfortran git patch wget libopenmpi-dev openmpi-bin libblas-dev liblapack-dev libfftw3-dev
```

### 2. Clone Quantum ESPRESSO and SCTK
Clone the Quantum ESPRESSO repository, enter the directory, clone SCTK inside it (folder name `SCTK`), and apply the patch:
```bash
cd "$HOME"
git clone https://gitlab.com/QEF/q-e.git -b master
cd q-e
git clone https://github.com/mitsuaki1987/sctk.git -b main SCTK
patch -p1 < SCTK/patch.diff
find . -name "*.rej"
```
> **Note:** The last command must print nothing. If any file is listed, the patch failed: do not compile. Delete the folder (`cd ~; rm -rf q-e`) and check the SCTK readme for the matching QE branch.

### 3. Configure and Compile
```bash
./configure --enable-openmp CFLAGS="-O3 -std=gnu17"
make -j "$(nproc)" pw ph pp sctk 2>&1 | tee make.log
```
> **Note:** `CFLAGS="-O3 -std=gnu17"` is required with gcc 15 (Ubuntu 26.04), where QE's C code fails to compile under the default C23 standard. Compilation takes several minutes. If it fails, run `grep -n -m5 Error make.log` and read the first error, not the last lines.

### 4. Verify the Compiled Binaries and Get the Full Path
```bash
cd bin
ls -lLh sctk.x pw.x ph.x pp.x
pwd
```
> **Note:** The files in `bin/` are symbolic links. `-L` makes a missing target show as an error. All four must show real file sizes (tens of MB).

### 5. Add `bin/` to `$PATH`
```bash
echo 'export PATH="$HOME/q-e/bin:$PATH"' >> ~/.bashrc
```
Then close the terminal and open a new one (or start a new SSH session).

### 6. Confirm Installation
```bash
which sctk.x pw.x ph.x pp.x
sctk.x < /dev/null 2>&1 | head -20
```

* **Note:** Copy the line in Step 5 exactly, with single quotes, `$HOME` and `$PATH` as shown. A backslash before `$PATH`, or a line break inside the line, overwrites `$PATH` and basic commands such as `ls` and `sed` stop working.
* **Note:** `sctk.x < /dev/null` only prints the version header (`SCTK v.…`) and exits. Run alone, `sctk.x` waits for standard input until you press `Ctrl+C`.
* **Note:** Record the exact build for reproducibility, and keep both hashes with your project notes:
  ```bash
  git -C "$HOME/q-e" log -1 --format=%H
  git -C "$HOME/q-e/SCTK" log -1 --format=%H
  ```
  If a later clone no longer patches cleanly, run `git checkout <hash>` in `q-e` and in `SCTK` before applying the patch.
