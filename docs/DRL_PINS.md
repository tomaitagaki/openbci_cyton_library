# Driven Right Leg (DRL) Circuit Documentation

## Overview

The Driven Right Leg (DRL) circuit improves common-mode rejection in EEG/EMG/ECG recordings by actively canceling electromagnetic interference (such as 50/60 Hz power line noise). The ADS1299 chip used in OpenBCI Cyton has built-in bias drive circuitry that implements this functionality.

## How DRL Works

1. **Common-mode detection**: Selected electrode channels contribute to an averaged common-mode signal
2. **Signal inversion**: The bias amplifier inverts and amplifies this common-mode signal
3. **Drive back to body**: The inverted signal is driven back to the body through the BIAS electrode
4. **Interference cancellation**: This "bootstraps" the body potential, canceling common-mode noise

The result is significantly improved signal quality with common-mode rejection ratios exceeding 110 dB.

## ADS1299 DRL Hardware Pins

| Pin Number | Pin Name | Description |
|------------|----------|-------------|
| 54 | BIASREF | Bias reference voltage input. Connect to (AVDD + AVSS)/2 for internal reference |
| 55 | BIASIN | Bias amplifier negative input. Used for external feedback when needed |
| 56 | BIASOUT | Bias amplifier output. **Connect this to the DRL electrode on the subject** |

### OpenBCI Cyton Board Connections

On the OpenBCI Cyton board:
- **BIASOUT** is routed to the **BIAS** pin on the electrode header
- **SRB** (Signal Reference for Bias) pins provide reference electrode connections
- All 8 channels can independently contribute to the bias signal

## ADS1299 Register Configuration for DRL

### CONFIG3 Register (Address 0x03)

The CONFIG3 register controls the bias drive circuitry:

| Bit | Name | Function |
|-----|------|----------|
| 7 | PD_REFBUF | Internal reference buffer power-down (1 = powered on) |
| 4 | BIAS_MEAS | Bias measurement mode enable |
| 3 | BIASREF_INT | Internal bias reference (1 = (AVDD + AVSS)/2) |
| 2 | PD_BIAS | Bias buffer power-down (1 = powered on for DRL) |
| 1 | BIAS_LOFF_SENS | Bias lead-off sense function |

### BIAS_SENSP Register (Address 0x0D)

Controls which channels' positive electrodes contribute to bias:
- Bit 0-7: Channel 1-8 positive electrode inclusion (1 = included)

### BIAS_SENSN Register (Address 0x0E)

Controls which channels' negative electrodes contribute to bias:
- Bit 0-7: Channel 1-8 negative electrode inclusion (1 = included)

## Using DRL in OpenBCI Cyton

### Serial Commands

| Command | Action |
|---------|--------|
| `\|` | Query DRL status |
| `\|1` | Enable DRL circuit |
| `\|0` | Disable DRL circuit |

### API Functions

```cpp
// Enable or disable DRL
board.configureDRL(true);   // Enable DRL
board.configureDRL(false);  // Disable DRL

// Check DRL status
boolean enabled = board.getDRLEnabled();
```

### Default Configuration

DRL is **enabled by default** when the board initializes. The default configuration:
- Bias buffer powered on (PD_BIAS = 1)
- Internal bias reference enabled (BIASREF_INT = 1)
- All active channels contribute to bias signal

## Electrode Placement for DRL

### EEG Applications
- **DRL electrode**: Typically placed on the mastoid, earlobe, or forehead
- Connect to the **BIAS** pin on the electrode header
- Ensure good skin-electrode contact for optimal noise reduction

### EMG Applications
- **DRL electrode**: Place near the muscle of interest but on electrically quiet tissue
- Common locations: bony prominences, away from active muscle

### ECG Applications
- **DRL electrode**: Right leg (traditional) or right hip
- The "driven right leg" name originates from ECG applications

## Troubleshooting

### High 50/60 Hz Noise
1. Verify DRL electrode has good skin contact
2. Check BIAS pin connection on the board
3. Ensure DRL is enabled (`|1` command)
4. Verify channels are set to include in bias generation (BIAS_SET = YES)

### DRL Not Working
1. Check CONFIG3 register: PD_BIAS should be 1
2. Verify BIAS_SENSP and BIAS_SENSN have channels enabled
3. Use `?` command to dump all registers and verify settings

## Safety Considerations

The DRL circuit includes current-limiting resistors to ensure patient safety:
- Maximum drive current is limited
- The bias amplifier has built-in output current limiting
- Always follow medical device safety standards if using for clinical applications

## References

- ADS1299 Datasheet (Texas Instruments)
- Winter & Webster, "Driven-right-leg circuit design," IEEE Trans. Biomed. Eng., 1983
- OpenBCI Hardware Documentation
