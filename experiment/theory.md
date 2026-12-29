## Theory

### 1. Introduction

A slotline is a planar microwave transmission line formed by a narrow longitudinal slot in a conducting film deposited on one surface of a dielectric substrate. The two conducting regions on either side of the slot support electromagnetic wave propagation along the slot. In the conventional unbacked slotline studied in this experiment, there is no conducting ground plane on the opposite surface of the substrate.

Slotlines are used in microwave integrated circuits, transitions, couplers, filters and antenna feed structures. Their planar construction makes them suitable for integration with other planar microwave components.

The purpose of this experiment is to design a slotline for a specified characteristic impedance and study the effects of its geometry, frequency, electrical length and load termination on its propagation and reflection characteristics.

### 2. Structure and field distribution

The main design parameters are:

| Symbol | Parameter | Unit |
|---|---|---|
| $W$ | Slot width (gap between metal regions) | mm |
| $h$ | Substrate thickness | mm |
| $L$ | Physical length of the slotline | mm |
| $\varepsilon_r$ | Relative permittivity of the substrate | Dimensionless |
| $f$ | Operating frequency | GHz |
| $Z_0$ | Characteristic impedance | Ω |
| $Z_L$ | Load impedance at the termination | Ω |

The transverse electric field extends across the slot and fringes into both the air and the dielectric. Energy propagates along the slot. Since the fields occupy different dielectric regions, the fundamental slotline mode is not a pure transverse electromagnetic (TEM) mode. Its propagation is dispersive, and longitudinal field components may be present.

The electric-field and magnetic-field views illustrate a representative fundamental-mode cross-section. Magnetic field lines continue in three dimensions; the symbols ⊙ and ⊗ denote illustrative longitudinal directions out of and into the cross-section, respectively. These diagrams explain the field topology rather than providing calculated spatial field magnitudes or the instantaneous fields for a particular load.

### 3. Free-space and guided wavelength

The free-space wavelength is

$$
\lambda_0=\frac{c}{f},
$$

where $c$ is the speed of light, approximately $3\times10^8$ m/s. Using frequency in GHz and wavelength in mm,

$$
\lambda_0=\frac{300}{f_{\mathrm{GHz}}}\ \mathrm{mm}.
$$

Let $\lambda_s$ be the guided wavelength of the slotline, and let $r_s=\lambda_s/\lambda_0$ be its wavelength ratio. The effective relative permittivity, defined from the phase propagation constant, is

$$
\varepsilon_{\mathrm{eff}}=\left(\frac{\lambda_0}{\lambda_s}\right)^2=\frac{1}{r_s^2}.
$$

The phase velocity and phase constant are

$$
v_p=\frac{c}{\sqrt{\varepsilon_{\mathrm{eff}}}}=c r_s,
$$

$$
\beta=\frac{2\pi}{\lambda_s}.
$$

The electrical length of a slotline of physical length $L$ is

$$
\theta=\beta L=\frac{2\pi L}{\lambda_s}\quad\text{radians},
$$

or

$$
\theta_{\mathrm{deg}}=\frac{360L}{\lambda_s}.
$$

When $L$ and $\lambda_s$ are expressed in mm, $\beta$ is in rad/mm. Both the characteristic impedance and the guided wavelength depend on frequency. The effective permittivity above describes phase propagation, not the substrate permittivity itself; phase velocity need not equal group velocity in a dispersive line.

### 4. Characteristic impedance and empirical design equations

For a non-TEM slotline, the characteristic impedance depends on the chosen voltage and power convention. The simulator interprets its characteristic impedance using the voltage–power convention, in which $V^+$ is the peak forward slot voltage and $P^+$ is the average forward power:

$$
Z_0=\frac{|V^+|^2}{2P^+}.
$$

The simulation evaluates empirical closed-form approximations attributed to Garg and Gupta for the characteristic impedance and guided wavelength. These quantities are functions of the slot width, substrate thickness, relative permittivity and frequency.

Define

$$
u=\frac{W}{h},\quad v=\frac{h}{\lambda_0},
\quad a=\log_{10}(\varepsilon_r),\quad b=100v.
$$

The following equations reproduce the implementation in the simulator. All logarithms are base 10.

#### Narrow-slot region

For $0.02\leq u\leq0.2$,

$$
r_s=0.923-0.448a+0.2u-(0.29u+0.047)\log_{10}(b).
$$

For the impedance, define

$$
A_1=0.32a-0.11+u(1.07a+1.44),
$$

$$
B_1=11.4-6.07a-b.
$$

Then

$$
\begin{aligned}
Z_0={}&72.62-35.19a+\frac{50(u-0.02)(u-0.1)}{u}\\
&+\log_{10}(100u)(44.28-19.58a)-A_1B_1^2.
\end{aligned}
$$

#### Wide-slot region

For $0.2<u\leq1$,

$$
\begin{aligned}
r_s={}&0.987-0.483a+u(0.111-0.0022\varepsilon_r)\\
&-(0.121+0.094u-0.0032\varepsilon_r)\log_{10}(b).
\end{aligned}
$$

Define

$$
A_2=0.15+0.23a+u(-0.79+2.07a),
$$

$$
B_2=10.25-5a+u(2.1-1.42a)-b.
$$

The characteristic impedance in ohms is

$$
\begin{aligned}
Z_0={}&113.19-53.55a+1.25u(114.59-51.88a)\\
&+20(u-0.2)(1-u)-A_2B_2^2.
\end{aligned}
$$

The fitted ranges adopted in the simulator are

$$
9.7\leq\varepsilon_r\leq20,
$$

$$
0.02\leq\frac{W}{h}\leq1,
$$

$$
0.01\leq\frac{h}{\lambda_0}\leq\frac{0.25}{\sqrt{\varepsilon_r-1}}.
$$

The two separately fitted branches need not agree exactly at $W/h=0.2$. In Design mode, the calculator searches the branches separately and checks the calculated slot width against the requested impedance. A target can be unreachable across a branch gap, or more than one width may satisfy it.

In Analysis mode, the slot width is entered directly to determine the corresponding propagation quantities. Permittivity and frequency values outside the fitted ranges give extrapolated estimates, shown by amber dashed portions of the plots. Width ratios outside the supported interval and internal formula-output limits block the simulation. The empirical equations do not provide an independently established accuracy guarantee for all admissible inputs.

### 5. Input impedance and reflection coefficient

The slotline is modeled as a uniform, lossless transmission line terminated by a complex load

$$
Z_L=R_L+jX_L,
$$

where $R_L$ is the load resistance and $X_L$ is the load reactance. A positive reactance corresponds to inductive behavior and a negative reactance to capacitive behavior.

For a lossless line, the input impedance is

$$
Z_{\mathrm{in}}=Z_0\frac{Z_L+jZ_0\tan(\beta L)}{Z_0+jZ_L\tan(\beta L)}.
$$

The load reflection coefficient is

$$
\Gamma_L=\frac{Z_L-Z_0}{Z_L+Z_0}.
$$

At the input of the line,

$$
\Gamma_{\mathrm{in}}=\Gamma_L e^{-j2\beta L}.
$$

The input impedance can also be obtained from

$$
Z_{\mathrm{in}}=Z_0\frac{1+\Gamma_{\mathrm{in}}}{1-\Gamma_{\mathrm{in}}}.
$$

At a fixed frequency, changing the line length alters the phase of the input reflection coefficient but does not change its magnitude in a lossless line:

$$
|\Gamma_{\mathrm{in}}|=|\Gamma_L|.
$$

During a frequency sweep, $Z_0(f)$ and $\beta(f)$ are reevaluated at each frequency. Therefore, both the reflection magnitude and phase may change across the sweep.

#### Special electrical lengths

For a half-wave line, $L=\lambda_s/2$ and $\beta L=\pi$, hence

$$
Z_{\mathrm{in}}=Z_L.
$$

For a quarter-wave line, $L=\lambda_s/4$ and $\beta L=\pi/2$, hence for a finite, nonzero load,

$$
Z_{\mathrm{in}}=\frac{Z_0^2}{Z_L}.
$$

These relations apply at the frequency corresponding to the guided wavelength used to set the line length.

### 6. Reflection, return loss, VSWR and delivered power

The simulator evaluates the one-port reflection parameter using the frequency-dependent characteristic impedance of the line as its reference:

$$
S_{11}=\Gamma_{\mathrm{in}}.
$$

The plotted reflection magnitude in decibels and the return loss are

$$
S_{11,\mathrm{dB}}=20\log_{10}|\Gamma_{\mathrm{in}}|,
$$

$$
RL=-20\log_{10}|\Gamma_{\mathrm{in}}|.
$$

Return loss is nonnegative for a passive load; a larger return loss indicates a better match. The voltage standing wave ratio is

$$
\mathrm{VSWR}=\frac{1+|\Gamma_{\mathrm{in}}|}{1-|\Gamma_{\mathrm{in}}|}.
$$

The fraction of incident power delivered to the load in this lossless model is

$$
\frac{P_L}{P_{\mathrm{inc}}}=1-|\Gamma_{\mathrm{in}}|^2.
$$

Multiplying this ratio by 100 gives the percentage of delivered power. If expressed in decibels, its value is $10\log_{10}(P_L/P_{\mathrm{inc}})$. The model does not calculate a two-port transmission coefficient $S_{21}$ or insertion loss.

| Termination | Reflection magnitude | VSWR | Delivered power |
|---|---|---|---|
| Matched, $Z_L=Z_0$ | 0 | 1 | 100% |
| Short circuit, $Z_L=0$ | 1 | Infinite | 0% |
| Ideal open circuit | 1 | Infinite | 0% |
| Purely reactive load | 1 | Infinite | 0% |

For an exact match, the ideal return loss is infinite. The simulator uses finite display limits for extreme plot values; the ideal conditions should be interpreted using the numerical result cards and notes.

As an example, for $Z_0=50\ \Omega$ and $Z_L=75\ \Omega$ at a given frequency,

$$
|\Gamma|=\frac{75-50}{75+50}=0.2,
$$

$$
RL\approx13.98\ \mathrm{dB},\qquad
\mathrm{VSWR}=1.5,
$$

$$
\frac{P_L}{P_{\mathrm{inc}}}=1-0.2^2=0.96.
$$

Thus, 96% of the incident power is delivered to the load in the ideal lossless case. The common 50 Ω system impedance is a design choice, not an inherent constant of the slotline. In a dispersive model, matching the load at one frequency does not necessarily provide a match throughout the sweep.

### 7. Smith Chart

The Smith Chart represents complex reflection coefficients and normalized impedances. The normalized impedance is

$$
z_{\mathrm{in}}=\frac{Z_{\mathrm{in}}}{Z_0}
=\frac{1+\Gamma_{\mathrm{in}}}{1-\Gamma_{\mathrm{in}}}.
$$

The center represents a matched impedance. The leftmost and rightmost points represent an ideal short circuit and an ideal open circuit, respectively. The upper half represents inductive reactance and the lower half capacitive reactance.

At a single frequency, changing the physical length of a lossless line rotates the input reflection coefficient around the center without changing its radius. In a frequency sweep of a dispersive slotline, the radius may also vary because the reference characteristic impedance varies with frequency. The Smith Chart permits comparison of the load and input reflection coefficients and their frequency-dependent transformation.

### 8. Standing waves

Incident and reflected waves combine to produce a standing-wave voltage envelope. Taking distance $x$ from the load toward the input, the normalized voltage magnitude is

$$
\frac{|V(x)|}{|V^+|}=\left|1+\Gamma_L e^{-j2\beta x}\right|.
$$

The theoretical extrema are

$$
\frac{|V|_{\max}}{|V^+|}=1+|\Gamma_L|,
\qquad
\frac{|V|_{\min}}{|V^+|}=1-|\Gamma_L|.
$$

Successive voltage maxima or successive minima are separated by $\lambda_s/2$. A maximum and its adjacent minimum are separated by $\lambda_s/4$ when reflection is nonzero.

For a matched load, the normalized voltage envelope is constant and equal to one. For a short circuit, the voltage at the load is zero, and a maximum occurs one quarter guided wavelength from the load. A plotted section shorter than a complete envelope period may not contain both theoretical extrema.

### 9. Equivalent circuit representation

At a particular frequency, the lossless transmission line may be represented by effective inductance per unit length $L'$ and capacitance per unit length $C'$. Using the characteristic impedance and phase velocity,

$$
L'=\frac{Z_0}{v_p},
\qquad C'=\frac{1}{Z_0v_p}.
$$

The units are H/m and F/m, respectively. The corresponding totals over a length $L$ in metres are $L'L$ and $C'L$.

These effective parameters reproduce the characteristic impedance and phase velocity at the chosen frequency. The displayed three-section LC circuit is a qualitative distributed-line illustration, not an exact electrically long lumped network or a broadband equivalent circuit. The numerical results use the distributed transmission-line relations.

### 10. Interpretation and limitations

The simulator allows students to investigate how the slot width and substrate parameters affect the characteristic impedance and propagation, and how the load and electrical length affect the input impedance and standing waves.

The primary design quantities are evaluated at the design frequency. Reflection, input impedance, standing-wave and equivalent-circuit summary values are evaluated at the arithmetic center of the frequency sweep. The sweep results use the propagation parameters at each respective frequency.

The model assumes a uniform, lossless slotline with a fundamental guided mode. It does not include radiation, conductor or dielectric losses, higher-mode excitation, or a full-wave solution for electric and magnetic fields. The empirical fit and its branch boundary are used as implemented; independent verification against primary coefficients, measurements and full-wave results remains partial. Extrapolated estimates and the qualitative field illustrations should be interpreted accordingly.

### References

1. S. B. Cohn, “Slot Line on a Dielectric Substrate,” *IEEE Transactions on Microwave Theory and Techniques*, vol. 17, no. 10, 1969. [DOI: 10.1109/TMTT.1969.1127058](https://doi.org/10.1109/TMTT.1969.1127058).
2. R. Garg and K. C. Gupta, “Expressions for Wavelength and Impedance of a Slotline,” *IEEE Transactions on Microwave Theory and Techniques*, vol. 24, no. 8, p. 532, 1976. [DOI: 10.1109/TMTT.1976.1128905](https://doi.org/10.1109/TMTT.1976.1128905).
3. D. M. Pozar, *Microwave Engineering*, 4th ed., Wiley.
4. A. Das and S. K. Das, *Microwave Engineering*, 3rd ed., section 3.8.3.
