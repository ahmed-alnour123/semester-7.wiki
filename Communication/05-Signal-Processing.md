# Signal Processing

- it's main goal is to _increase_ SNR, and enhance signal quality
- most common technique is: **_Filtering_**

## Filters

Goal:

- reduce noise & interference
- enhance SNR

we use:

- LPF for lowerpass (baseband) signals
- BPF for bandpass (modulated) signals

Bandwidth size:

- should be big enough to pass all the information signal without distortion or loss
- should NOT be too big to pass unwanted noise

since:

- information signals -> band limited
- noise signals -> wide band

filters will:

- reject out-of-bounds noise signals
- pass within-band noise signals (along with information signals)

> [!IMPORTANT]
> see ideal LPF and BPF equations in lecture

### Real Filters

- NO flat-response in passband
- there ripples add distortion
- slow roll-of transition between pass & stop bands
  - increase leakage noise in stop band

when designing a filter, you need to specify:

- max allowed ripple
- attenuation of stopband
- limits of transition bands (cut-offs)
  - f<sub>p</sub> and f<sub>s</sub>
