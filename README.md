# Adaptive Equalization: LMS, NLMS, and RLS
This ENEL 671 Adaptive Signal Processing project studies adaptive equalization for binary data transmitted through multipath channels. The included paper presents the theory and compares LMS, normalized LMS (NLMS), and recursive least squares (RLS); it also describes an NLMS-based angle-of-arrival (AoA) demonstration using a USRP X310. The notebook in this repository focuses on the simulation and equalizer experiments described below.
## Repository contents
| File | Description |
| --- | --- |
| `ENEL_671_project_LMS_NLMS_RLS.ipynb` | Python simulations, learning-curve plots, eigenvalue-spread calculations, and an RLS message-recovery check. |
| `NLMS_RLS.pdf` | Project paper on adaptive equalization and the USRP X310 AoA implementation. |
| `USRPx310 Implementation/NLMS on USRP/` | GNU Radio Companion flowgraph, generated Python, and embedded blocks for the live USRP X310 NLMS DoA experiment. |
## Experiments
The simulations use three three-tap channel impulse responses:
| Channel | Impulse response |
| --- | --- |
| 1 | `[0.2194, 1.0, 0.2194]` |
| 2 | `[0.2798, 1.0, 0.2798]` |
| 3 | `[0.3365, 1.0, 0.3365]` |
The notebook runs these experiments:
1. **LMS and NLMS learning curves:** Compares ensemble-averaged MSE across all three channels over 500 iterations and 250 runs, using filter length `M=11`, SNR `30 dB`, LMS step size `0.025`, and NLMS step size `0.2`. The curves are normalized by their maximum MSE and plotted on a logarithmic scale.
2. **RLS and eigenvalue spread:** Computes the input autocorrelation matrix and its eigenvalue spread for each channel, then compares RLS learning curves (`M=9`, `lambda=1`, `delta=0.01`, SNR `40 dB`, 250 runs). The plot marks the approximate `2M=18`-iteration convergence region discussed in the paper.
3. **RLS filter length:** Compares filter lengths `M=9`, `11`, and `21` on Channel 2 over 500 iterations and 200 runs.
4. **RLS message recovery:** Runs a fixed-seed, single-trial Channel 2 simulation and prints the final soft estimates and hard decisions, along with the number of decision errors after the first 20 samples.
5. **NLMS and RLS comparison:** Compares both algorithms on Channel 2 with `M=9`, SNR `40 dB`, 500 iterations, and 250 runs. Both curves are normalized by their maximum MSE.
## Running the notebook
Install the notebook dependencies:
```bash
python -m pip install numpy matplotlib notebook
```
Start Jupyter and open the notebook:
```bash
jupyter notebook ENEL_671_project_LMS_NLMS_RLS.ipynb
```
Run the cells from top to bottom so the helper functions and eigenvalue-spread results are available to later experiments. The LMS/NLMS simulations use unseeded random data, so their plotted curves can vary between runs; the RLS simulations use fixed per-run seeds.
## USRP X310 flowgraph
Open `USRPx310 Implementation/NLMS on USRP/usrp_nlms.grc` in GNU Radio Companion to inspect or run the hardware flowgraph. Running it requires GNU Radio with UHD support, a configured USRP X310, and the two-channel antenna/RF setup described in the paper. The adjacent `.py` files are generated flowgraph code and embedded Python blocks.
## Notes
- LMS and NLMS update the filter weights using the instantaneous estimation error; NLMS scales its update by the input-vector power.
- RLS updates the weights using a recursive inverse-correlation estimate. Its matrix updates have higher computational cost (`O(M^2)` per iteration) than LMS/NLMS (`O(M)` per iteration), as discussed in the paper.
- The notebook contains software simulations; the separate GNU Radio flowgraph contains the live USRP X310 implementation.
