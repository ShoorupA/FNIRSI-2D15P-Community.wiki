# FNIRSI 2D15P Multimeter Calibration

> [!CAUTION]
> **⚠ Calibration warnings**
>
> - **This guide is intended for experienced users. Incorrect calibration may render the instrument unusable.**
> - The multimeter is calibrated at the factory. Recalibrate it only when necessary.
> - The measurement module uses OTP (One-Time Programmable) memory. Calibration data cannot be rewritten indefinitely. The available calibration storage is limited, and the number of remaining writes is unknown. **Er3** indicates an exhausted calibration limit in the reference procedure. **ErC** indicates an input signal error and does not establish that the write limit has been reached. These error meanings still require full verification on the 2D15P.
> - Use the Community MOD's **CORrection** function to compensate for test-lead resistance. For resistance measurements, CORrection can also compensate for an incorrect calibration when further calibration writes are unavailable, provided the error can be corrected using its offset and multiplier adjustments. Verify the result against known resistances across the required range.

The hidden service mode allows the measurement module to run a self-test and calibrate measurement functions using external references.

Calibration data is stored in the measurement module's nonvolatile memory. The number of available writes on the 2D15P is currently unknown. **Press CH2 only after connecting the reference required for the selected calibration stage.**

## Entering calibration mode

1. Turn on the instrument and open **Multimeter**.
2. Select **Resistance**.
3. Disconnect the test leads and any other connections from the measurement inputs.
4. Briefly press and release **Trigger**.
5. Press **Trigger** again and hold it for approximately two seconds.
6. The display shows **CAL**, followed by numbers indicating the self-test completion percentage. The self-test should finish with **PAS**.
7. The multimeter then proceeds to the first calibration stage.

During the self-test, leave the measurement inputs floating, with no signal connected.

## Controls

| Button | Action |
|---|---|
| **CH1**, short press | Advance to the next calibration stage |
| **CH2**, short press | Calibrate the current stage using the connected reference |
| **Power**, long press | Turn off the instrument normally |

After confirming a stage, wait for the operation to finish and **PAS** to appear. Do not interrupt power while data is being written.

## Calibration stages and reference values

| Stage | Reference | Connection |
|---|---|---|
| DC voltage | **100 mV DC** | Source positive to **V/Ω**, negative to **COM** |
| Resistance | **100 kΩ** | Between **V/Ω** and **COM** |
| Low DC current | **100 mA DC** | Through the **mA** input and **COM** |
| High DC current | **1 A DC** | Through the **A** input and **COM** |

Resistance calibration using **100 kΩ** has been verified on a 2D15P. The voltage and current reference values come from procedures for related instruments and still require verification on the 2D15P.

Use references with known uncertainty. The setting resolution shown on a source's display does not establish its actual output accuracy.

## Resistance calibration

1. Prepare a precision **100 kΩ** resistor. Suitable connectors can be soldered to it for direct connection to the instrument.
2. Enter calibration mode and wait for the self-test to finish.
3. Use **CH1** to advance to the resistance calibration stage.
4. Connect the **100 kΩ** resistor between **V/Ω** and **COM**.
5. Briefly press **CH2**.
6. Wait for **PAS**.
7. After completing the procedure and restarting the instrument, check its readings using known resistances.

If the calibration is severely incorrect, the connected **100 kΩ** reference may initially appear as **OL**. This occurred on the successfully recovered instrument and did not prevent calibration. After **CH2** was pressed, **PAS** appeared and resistance measurements were restored.

**Do not short the inputs when confirming this stage. The multimeter expects a 100 kΩ reference.**

After recovery, the Community MOD's test-lead resistance correction can be configured separately.

## Display messages

- **CAL** — the self-test is running.
- **Numbers following CAL** — self-test completion percentage.
- **PAS** — the current stage completed successfully.

## Calibration error codes

These descriptions follow the [GVDA GD128PLUS calibration instructions](https://www.gvda-instrument.com/info/calibration-instructions-for-gvda-gd128plus-87249435.html). Their applicability to every 2D15P error has not yet been verified.

- **Er1** — Calibration data write error, usually associated with an external hardware fault.
- **Er2** — Calibration data was written incorrectly. Possible causes include an incorrect capacitor value at **VPP**, a wire-bonding fault, or a soldering fault.
- **Er3** — The calibration write limit has been exhausted. The GD128PLUS instructions specify up to **16 writes per calibration stage**. The 2D15P limit is currently unknown.
- **ErC** — Input signal error. Check the magnitude and polarity of the applied signal.
