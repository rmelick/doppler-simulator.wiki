## Research

What do we allow for X-Band downlink?
* Ayecka SR-1 Pro: 950-2150MHz
* Orbital Research: 950 - 1450 IF [link](https://orbitalresearch.net/product/x-band-lnb-earth-observation/#Product_Specs)

So, if our doppler simulator can cover 500 MHz bandwidth, centered at 1200 MHz.

```mermaid
flowchart LR
    A[RF] -->|950-1450 MHz| B{Downmixer} -->|450-1050 +- 0.2 MHz| C[Filter] -->|450-1050 +- 0.2 MHz| D{Upmixer} -->|950-1450 +- 0.2 MHz| E[Filter] -->|950-1450 +- 0.2 MHz| F[RF]
    A2[LO] -->|500 +- 0.200 MHz| B
    C2[LO] -->|500 MHz| D
```

## Brainstorm some filters / LO of the mixers
If we are at 1200 MHz, += 500 MHz.  And we want to use a bandpass filter on the output of the mixer (after downconverting) and before attenuating or upconverting again.  Do we need the LO of the mixer to be at least 500 MHz, so that we can move any signal that used to be at 1450 MHz, down below our RF input of 950 MHz??
