## Analysis of Systems

sometimes it's impractical to obtain white box model for complex systems, so we:

- identify system by trying inputs and measure outputs
- try to determine mathematical relationships

> [!Note]
> black box model ↦ has no prior known model

---

### classification of **Signals**

1. lowpass signal
1. highpass signal
1. bandpass signal

> [!Note]
> baseband ≡ a signal on it's original frequency <br/>
> RF ≡ Radio Frequency, e.g. AM & FM <br/>

```mermaid
baseband -->|RF modulation| higher frequencies
```

---

## Linear Systems

- |V<sub>o</sub>| ∝ |V<sub>i</sub>|
- if (input is sinusoidal) -> output is also sinusoidal with same frequency but can vary in: amplitude or phase shift

## Filters

filters are **systems** designed with the goal to filter something <br/>
we study filters in frequency, but there are other types of filtering

> [!NOTE]
> fc ≡ cut-off frequency <br/>
> fl ≡ lower cut-off frequency <br/>
> fh ≡ higher cut-off frequency <br/>
> fp ≡ pass frequency <br/>
> fs ≡ stop frequency <br/>

`fl & fh` are used for **bandpass & bandstop** filters <br/>
`fp & fs` are used for **real fitlers** (not ideal), since we don't have a perfect cut-off frequency

### Ideal Filters

- has rectangular shaped amplitude response
- physically impossible

real filters doesn't have cut-off frequency, but has transition band

### Classification of **Filters**

1. lowpass filter: allow lowpass signal
1. highpass filter: allow highpass signals
1. bandpass filter: _allow_ signal in specific range
1. bandstop filter: _prevent_ signal in specific range

---

## Transfer Function

> [!IMPORTANT]
> it only exists for Linear Systems

multiplying or dividing signals makes the system non-linear

if **H(f)** is transfer function, then:

- |H(f)|: amplitude response
- ɸh(f): phase response

### Time Response

- step response `g(t)`: the output for `u(t)` input
- impulse response `h(t)`: the output for `ẟ(t)` input

impulse response (IR) is a unique feature of any LTI system

transfer function `H(w)` and impulse response `h(t)` are _Fourier pairs_ <br/>
`H(w)` ↔ `h(t)`
