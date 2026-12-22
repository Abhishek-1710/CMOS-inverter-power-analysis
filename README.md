# CMOS Inverter Dynamic Power Analysis (LTspice)

A simulation study of how supply voltage, switching frequency and load capacitance affect the dynamic power of a CMOS inverter.

## Theory

    P = α × C_L × V_DD² × f

Here α = 1, because the output makes one full charge and discharge every clock cycle.

## Test cases

| Case | V_DD | Frequency | C_L |
|---|---|---|---|
| A: Base | 5 V | 10 MHz | 1 pF |
| B: Low voltage | 2.5 V | 10 MHz | 1 pF |
| C: Double frequency | 5 V | 20 MHz | 1 pF |
| D: Double load | 5 V | 10 MHz | 2 pF |

Transistors: PMOS W/L = 25 µm / 1 µm, NMOS W/L = 10 µm / 1 µm (Level 1 models).

## Schematic

The full schematic is in [`Inverter_Power.asc`](Inverter_Power.asc). Open it in LTspice to view it.

## Results

| Case | Theory | Simulated | Relative to A |
|---|---|---|---|
| A | 250 µW | 250.3 µW | 1× |
| B | 62.5 µW | 62.5 µW | 0.25× |
| C | 500 µW | 500.6 µW | 2× |
| D | 500 µW | 500.2 µW | 2× |

![Average power comparison](screenshots/Inverter_Power_Comparison.png)

### Supply power waveforms

The supply delivers power in short spikes when the load capacitor charges.

![Instantaneous supply power for all four cases](screenshots/Inverter_Waveform.png)

### LTspice output log

![LTspice .meas results](screenshots/Output_log.png)

## How to run

1. Install LTspice.
2. Open `Inverter_Power.asc`.
3. Click **Run**. The simulation is a 1100 ns transient analysis.
4. Press **Ctrl+L** to see the average power values (`p_base`, `p_lowv`, `p_2xf`, `p_2xc`), in watts.
5. To plot power, add a trace such as `-V(VDD1)*I(V1)` in the waveform window.

Power is averaged from 100 ns to 1100 ns.

## Conclusions

- Halving V_DD reduces dynamic power by about 75%.
- Doubling the frequency or the load capacitance doubles the power.

## Limitations

The Level 1 models used here include no parasitic capacitance or subthreshold leakage, so a real process would consume more power.
