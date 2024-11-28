# Interference and Noise

interference -> reduce QoS (Quality of Service)

energy loss through channels
-> receive weak signals
-> vulnerable to interference

## interface causes

- nearby sources
  e.g. all power systems
- adjacent channels, of same or near frequency

interference can be

- intentional (jamming)
- unintentional

## Noise

Noise: interference caused by natural phenomena

noise is _Random_, but can modelled _statistically_

**cosmic noise** -> comes from outer space

### types of system noise

- Shot noise
  - occurs in all electronics, due to electrons changing energy levels
- Hum الطنين
  - rectification of AC in power supply

### Thermal Noise

- caused by random electron movement
- most common noise in electronic systems
- has average value of Zero

White Noise:

- ∞ frequency spectrum
- equal power distribution
- statistically, it has _normal distribution gaussian PDF_ (Probability Density Function)

PDF for thermal noise with voltage `v` and standard deviation `σ` is: <br/>
$P(v) = { \frac{1}{\sqrt{2\pi\sigma^2}} } e^{ \frac{-v^2}{2\sigma^2} }$

power thermal noise:

```math
\displaylines{
v^{2}_{rms} = 4kTRB \newline
B \equiv \text{bandwidth} \newline
T \equiv \text{Temperature in Kelvin}
}
```

---

for maximum power transfer

- R<sub>Load</sub> = R<sub>Source</sub>
- Z<sub>Load</sub> = Z<sup>\*</sup><sub>Source</sub>
- thus $P_{max} = v^{2}_{rms} / 4R$
- average thermal noise power:
  - N = kTB

thermal noise density

- N<sub>o</sub> = N/B = kT (W/Hz)
- also called: **Power Spectrum Density P(f)**
- in double-sided frequency domain:
  - P<sub>o</sub>(f) = N<sub>o</sub>/2

---

Additive White Gaussian Noise (AWGN)

- has constant PSD
- ACF is a delta function 𝛿(𝜏)
- Fourier pairs:
  - R(𝜏) <-> P(f)
  - 𝛿(𝜏) <-> N<sub>o</sub>/2

ACF: Auto Correlation Function

if ACF is 𝛿(𝜏) -> PEAK Randomness ![](https://raw.githubusercontent.com/wiki/ahmed-alnour123/semester-7/static/absolute-peak.jpg)

### Signal to Noise Ratio (SNR)

- evaluate noise effect and the QOS
- signal power / average noise power
- SNR = S/N
- can be expressed in dB
- SNR<sub>dB</sub> = 10 log<sub>10</sub>(S/N)
- if the noise is only thermal noise:
  - SNR = S/kTB

### Noise Factor

#### as a ratio of average noise power

```math
\displaylines{
N_f = N_o/N_i \newline
N_f = 1 + \Delta N/N_i \newline
\Delta N \equiv \text {added system noise}
}
```

output noise is ALWAYS greater than or equal to input noise
$N_o \ge N_i \rightarrow N_o = N_i + \Delta N$

> [!NOTE]
> notice we divide the **output** over the **input**

#### as a ratio of SNR

N<sub>f</sub> = SNR<sub>i</sub>/SNR<sub>o</sub>
N<sub>f</sub> = SNR<sub>i</sub> - SNR<sub>o</sub> (in dB)

the second equation is called **_Noise Figure_**

- Noise Figure = Noise factor in dB

> [!NOTE]
> notice we divide the **input** over the **output**

## Equivalent System Temperature

the Equivalent System Temperature of system **(T<sub>e</sub>)**: the system temperature if we converted every noise to thermal noise

- $N_f = 1 + T_e / T_o$
- $T_e = (N_f - 1) T_o$

where T<sub>o</sub> = 290K [constant]

### for cascading stages

> [!NOTE]
> the first stage has the most effect, so we pay close attention to it

#### in terms of gain **G**

$T_e = T_{e1} + \frac{T_{e2}}{G_1} + \frac{T_{e4}}{G_1G_2} + \frac{T_{e4}}{G_1G_2G_3}$

#### in terms of noise factor **N<sub>F</sub>**

$N_F = N_{F1} + \frac{N_{F2} - 1}{G_1} + \frac{N_{F4} - 1}{G_1G_2} + \frac{N_{F4} - 1}{G_1G_2G_3}$
