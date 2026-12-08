# 2.-Design-implement-and-simulatioin-of-Integrator-and-Differentiator

**Name:** Sivacharan S  |  **Register No.:** 212225060267  |  **Course:** 19EC537 – Analog Integrated Circuits

## AIM
To design, implement and simulate an integrator and a differentiator circuit.

## APPARATUS and SOFTWARE REQUIRED
| S.No | Name of the Apparatus | Range | Quantity |
|---|---|---|---|
| 1 | Signal Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0–30) V | 1 |
| 4 | Op-Amp | µA741 | 1 |
| 5 | Bread Board | – | 1 |
| 6 | Resistors | 1K, 10K, 100K | 2 |
| 7 | Capacitors | 0.1µF, 0.01µF | 1 |
| 8 | Connecting wires and probes | As required | – |
| 9 | LT SPICE software | – | – |

## THEORY
**INTEGRATOR:** A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. It is obtained from a basic inverting amplifier if the feedback resistor Rf is replaced by a capacitor Cf. The output voltage is

Vo = −(1 / R1 Cf) ∫ Vi dt

The negative sign indicates that the output is 180° out of phase with the input. Normally the circuit acts as an integrator between fa and fb, with fa < fb. The input signal is integrated properly if the time period T of the signal is larger than or equal to Rf Cf, i.e. T ≥ Rf Cf. The integrator is commonly used in analog computers, ADCs and signal-wave shaping circuits.

**DIFFERENTIATOR:** The differentiator performs the mathematical operation of differentiation; the output waveform is the derivative of the input waveform. It is obtained from a basic inverting amplifier if the input resistor R1 is replaced by a capacitor C1. The output voltage is

Vo = −Rf C1 (dVi / dt)

The negative sign indicates a 180° phase shift between output and input. A resistor Rcomp = Rf is connected to the non-inverting input to compensate for the input bias current. A workable differentiator can be designed as follows:
1. Select fa equal to the highest frequency of the input signal to be differentiated. Assuming C1 < 1 µF, calculate Rf.
2. Choose fb = 20 fa and calculate R1 and Cf so that R1 C1 = Rf Cf.

The differentiator is commonly used in wave-shaping circuits to detect high-frequency components in an input signal and as a rate-of-change detector in FM modulators.

## DESIGN
**Integrator:** To obtain the output of an integrator with R1 Cf = 0.1 ms, Rf = 10 R1 and Cf = 0.01 µF, with a 1 V peak square wave at 1000 Hz as input.

The frequency at which the gain is 0 dB is fb = 1 / (2π R1 Cf) = 1 / (2π × 0.1 ms) ≈ 1.59 kHz.
Since fb = 10 fa, the gain-limiting frequency is fa = 1 / (2π Rf Cf) ≈ 159 Hz.
Therefore R1 = 0.1 ms / 0.01 µF = 10 kΩ and Rf = 10 R1 = 100 kΩ.

**Differentiator:** Design an op-amp differentiator for fmax = 100 Hz.
Select fa = fmax = 100 Hz = 1 / (2π Rf C1). Let C1 = 0.1 µF.
Then Rf = 1 / (2π × 100 × 10⁻⁷) = 15.9 kΩ.
Now choose fb = 10 fa = 1 / (2π R1 C1), so R1 = 1 / (2π × 1000 × 10⁻⁷) = 1.59 kΩ.
Since Rf Cf = R1 C1, Cf = (1.59 × 10³ × 10⁻⁷) / (15.9 × 10³) = 0.01 µF.

## PROCEDURE
1. Connections are given as per the circuit diagram.
2. +Vcc and −Vcc supply is given to the power supply terminals of the op-amp IC.
3. By adjusting the amplitude and frequency knobs of the function generator, an appropriate input voltage is applied to the inverting input terminal of the op-amp.
4. The output voltage is observed on the CRO, and the input and output waveforms are plotted on graph sheets.

**LT-Spice procedure:**
- Double click on the LT-Spice icon.
- A new schematic window opens.
- Pick and place the required components from the library and draw the circuit diagram.
- Complete the connections.
- Save the file by giving a file name.
- Click Run → Edit Simulation Command → select the analysis type → enter the amplitude, time delay and stop time values.
- Click Run → the simulation window opens → place the probe → the output graph is obtained.

---

# LAB RECORD PAGES

## AIM, APPARATUS AND DESIGN
![Aim, apparatus and design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-01.jpg)

## CIRCUIT DIAGRAMS (INTEGRATOR AND DIFFERENTIATOR)
![Circuit diagrams](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-02.jpg)

## INTEGRATOR – GRAPHS
![Integrator graphs](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-03.jpg)

## TABULATIONS AND MODEL GRAPHS
![Tabulations and model graphs](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-04.jpg)

## DIFFERENTIATOR – GRAPHS
![Differentiator graphs](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-05.jpg)

## DESIGN, CIRCUITS AND SIMULATION OUTPUTS
![Differentiator design, circuits and outputs](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-06.jpg)

![Model graphs and LT Spice circuit](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-07.jpg)

![LT Spice – integrator circuit and waveform](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-08.jpg)

![Model graph and LT Spice – differentiator](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-09.jpg)

## LT SPICE – DIFFERENTIATOR AND RESULT
![LT Spice differentiator output and result](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-02/main/page-10.jpg)

## RESULT
Thus the integrator and differentiator were designed and their performance was successfully tested using op-amp IC 741 and LT SPICE.
