## Lectures Overview

### Part 1 Signal Processing

- Introduction
- Analysis of Signals
- Analysis of Systems
- Interference and Noise
- Signal Processing

### Part 2 Modulation

- Modulation of Signals
- Demodulation of Signals
- Supplementary Topics in Envelope Modulation
- Modulators
- Angle Modulation
- Pulse Communication
- Pulse Code Modulation

## Outline Graphs

### Modulation Types

```mermaid
flowchart TD
    linkStyle default curve linear
    A["Modulation Types"] --> analog[Analog] & digital[Digital] & pulse[Pulse]

    analog --> env[Envelope] & angle[Angle]
    digital ---> ASK & FSK & PSK
    pulse ---> PAM & PWM & PPM

    env --> DSB-SC & SSB & AM & VSB
    angle --> Frequency & Phase
```

![](https://raw.githubusercontent.com/wiki/ahmed-alnour123/semester-7/static/diagram-modulation-types.png)

### Modulators and Demodulators (Detectors)

```mermaid
flowchart TD
    mod[Modulators]
    demod[Demodulators]

    mod --> nlam["Non Linear AM"] & lin-am["Linear AM"] & Balanced & dbl["Double Balanced <br> (Ring)"]
    demod --> sync["Synchronous <br> (coherent)"] & async["Envelope<br>(asynchronous/<br>non-coherent)"]
```

![](https://raw.githubusercontent.com/wiki/ahmed-alnour123/semester-7/static/diagram-modulator-demodulators.png)

## Comparisons

### Modulation: Digital vs Analog vs Pulse

| Analog Modulation | Digital Modulation              | Pulse            |
| ----------------- | ------------------------------- | ---------------- |
| analog signal     | digital signal                  | analog signal    |
| RF signals        | baseband signals                | baseband signals |
| continuous signal | digital signal                  | pulse signal     |
| ---               | better immunity to Interference | ---              |
| less bandwidth    | ---                             | ---              |
| ---               | require less SNR                | ---              |

### Analog Modulation: Envelope vs Angle

| Envelope                  | Angle                                         |
| ------------------------- | --------------------------------------------- |
| changes carrier amplitude | changes carrier frequency or phase            |
| ---                       | better fidelity and noise immunity            |
| ---                       | better performance through non-linear systems |
| ---                       | require less power                            |
| ---                       | require less SNR                              |
| smaller bandwidth         | ---                                           |
| ---                       | higher quality                                |

### Envelope Modulation: DSB-SC vs SSB vs AM vs VSB

| DSB-SC                       | SSB               | AM                                 | VSB              |
| ---------------------------- | ----------------- | ---------------------------------- | ---------------- |
| carrier supressed            | carrier supressed | included                           | kinda included\* |
| 2 sidebands                  | 1 sideband        | 2 sidebands + carrier              | 2\* sidebands    |
| $v(t) = m(t)cos(2\pi f_c t)$ | ---               | $v(t) = (A_c+m(t))cos(2\pi f_c t)$ | ---              |

\*) one side is transmitted and a vestige of the other is transmitted with controlled amount of carrier frequency

### Synchronous vs Asynchronous Detectors

| Synchronous Detectors                                                                      | Asynchronous Detectors                                                                      |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| work with DSB-SC                                                                           | can't work with DSB-SC                                                                      |
| require additional circuit for synchronization                                             | ---                                                                                         |
| ---                                                                                        | simpler                                                                                     |
| more sensitive                                                                             | ---                                                                                         |
| ---                                                                                        | add distortion                                                                              |
| ![](https://raw.githubusercontent.com/wiki/ahmed-alnour123/semester-7/static/sync-dem.png) | ![](https://raw.githubusercontent.com/wiki/ahmed-alnour123/semester-7/static/async-mod.png) |

### Pulse Modulation: PAM vs PWM vs PPM

See Lecture 11 slide 8

## Abbreviations

| Abbreviation   | Name                              | Definition                                                                                             |
| -------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------ |
| LTI            | Linear Time-invariant             | ---                                                                                                    |
| FT             | Fourier Transform                 | Transformation used to analyze aperiodic continuous signals                                            |
| RF             | Radio Frequency                   | ---                                                                                                    |
| LPF            | Low Pass Filter                   | ---                                                                                                    |
| HPF            | High Pass Filter                  | ---                                                                                                    |
| BPF            | Band Pass Filter                  | ---                                                                                                    |
| BSF            | Band Stop Filter                  | ---                                                                                                    |
| TF             | Transfer Function                 | the ratio of the FT of the output signal to the input signal                                           |
| IR             | Impulse Response                  | the output signal when input is impulse signal $\delta(t)$                                             |
| CCF            | Cross Correlation Function        | a function that indicates similarities and contrast between two signals                                |
| ACF            | Autocorrelation Function          | a function that indicates similarities and contrast between the signal and itself when shifted in time |
| PSD            | Power Spectral Density            | ---                                                                                                    |
| QoS            | Quality of Service                | ---                                                                                                    |
| PDF            | Probability Density Function      | ---                                                                                                    |
| AWGN           | Additive White Gaussian Noise     | ---                                                                                                    |
| SNR            | Signal to Noise Ratio             | it is the ratio between the signal power and the average noise power                                   |
| NF             | Noise Factor                      | ratio between average noise power at the output to the input                                           |
| NF             | Noise Figure                      | noise factor in dB                                                                                     |
| SSB            | Singleside Band                   | ---                                                                                                    |
| DSB-SC         | Double-Sideband Supressed Carrier | a class of envelope modulation                                                                         |
| USB            | Upper Sideband                    | ---                                                                                                    |
| LSB            | Lower Sideband                    | ---                                                                                                    |
| AM             | Amplitude Modulation              | a class of envelope modulation                                                                         |
| AGC            | Automatic Gain Control            | ---                                                                                                    |
| VSB            | Vestigial Sideband                | ---                                                                                                    |
| FDM            | Frequency Division Multiplexing   | signal multiplexing where channel bandwidth is divided by frequency                                    |
| FM             | Frequency Modulation              | ---                                                                                                    |
| PM             | Phase Modulation                  | ---                                                                                                    |
| ASK            | Amplitude Shift Keying            | ---                                                                                                    |
| PSK            | Phase Shift Keying                | ---                                                                                                    |
| FSK            | Frequency Shift Keying            | ---                                                                                                    |
| PAM            | Pulse Amplitude Modulation        | ---                                                                                                    |
| PWM/PDM        | Pulse Width/Duration Modulation   | ---                                                                                                    |
| PPM            | Pulse Position Modulation         | ---                                                                                                    |
| PCM            | Pulse Code Modulation             | ---                                                                                                    |
| Bit Error Rate | BER                               | The quality of the generated digital signal                                                            |
| MUX            | Multiplexer                       | ---                                                                                                    |
| M2M            | Machine to Machine                | ---                                                                                                    |
