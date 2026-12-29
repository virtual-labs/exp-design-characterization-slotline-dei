## Procedure

1. Open the **Design and Characterization of Slotline** simulation. Review **Concept**, expand **Formulas, fitted ranges and references**, and read **Why 50 Ω?**. Select **Design and Simulation**.

2. In **Design Parameters**, click **Reset** and keep **Design · target Z₀** selected. Set the design frequency to 3 GHz, target impedance to 50 Ω, dielectric constant (εᵣ) to 9.8, substrate height (h) to 1.27 mm and physical length (L) to 30 mm. Select the 75 Ω load with zero reactance. Keep the frequency sweep at 2.5–3.5 GHz with 201 points.

3. Click **Run Simulation** to determine the required slot width (W). Record the characteristic impedance, required slot width, guided wavelength and electrical length. Expand **Secondary results** and note the effective permittivity, wavelength ratio, half wavelength and phase velocity.

4. Examine **3D View**, **Top View** and **Cross-section** under **Geometry preview**. Identify the two metal regions separated by the slot and the dielectric substrate. Note the absence of a bottom ground plane. Drag the 3D view to rotate it, use +/− to zoom, and enable the **E-field overlay** to observe the electric field direction across the slot.

5. Open **Reflection & Power** under **Results & analysis**. Compare the **S₁₁ (dB)**, **Delivered power** and **VSWR** plots. Record the reflection coefficient magnitude, return loss, VSWR and percentage of delivered power at the sweep center (3 GHz).

6. Open **Load & Impedance** and compare the load impedance with the input impedance. Examine the **Resistance R** and **Reactance X** plots. Open **Smith Chart**, locate the load and input markers, and move the **Inspect frequency** slider across the sweep. Observe how the input reflection coefficient varies in magnitude and phase.

7. Open **Standing Waves**. Record the normalized voltage envelope maximum and minimum and the spacing between successive maxima. Open **Equivalent circuit** and identify the series inductance and shunt capacitance. Record the inductance and capacitance per unit length.

8. Open **Field distribution**. Select **E-Field**, **H-Field** and **Combined** in turn. Observe the electric field across the slot and its fringing into air and dielectric, the transverse magnetic field projection and the symbols for longitudinal magnetic field directions.

9. Switch to **Analysis · enter W** and set W to 0.2 mm while retaining the other parameters and the 75 Ω load. Click **Run Simulation**. Record Z₀, guided wavelength, S₁₁, VSWR and input impedance. Change only W to 0.35 mm and run again. Compare the propagation and impedance results for both widths.

10. Restore W to 0.2 mm and L to 30 mm, retaining the 75 Ω load. Run the simulation and record the input impedance and Smith Chart marker at 3 GHz. Click **Use λs/2** under **Physical length (L)** and run again. Compare the input impedance with the 75 Ω load and observe how the Smith Chart input marker approaches the load marker. Compare the reflection magnitude and VSWR before and after changing the length.

11. Retain W = 0.2 mm, restore L to 30 mm and select **Match at sweep center** under **Termination**. Run the simulation and observe the return loss, VSWR, Smith Chart and standing-wave envelope at 3 GHz. Select **Short circuit** and run again. Compare the reflected power, delivered power and standing-wave pattern with those of the matched termination.

12. Restore the 75 Ω load and change only the sweep start frequency to 2.0 GHz. Run the simulation and identify the amber dashed portions of the plots and Smith Chart that correspond to extrapolated frequencies. Restore the original 2.5–3.5 GHz sweep and run again. Summarize the effects of slot width, electrical length and load impedance on slotline characteristics.

**Notes:**

- Record the results before changing parameters, and click **Run Simulation** after every change. The primary design cards refer to the design frequency, while the reflection and impedance cards refer to the sweep center.
- Use parameters within the fitted ranges shown under **Concept → Formulas, fitted ranges and references**. Extrapolated results are not independently validated; formula output limits may prevent a run.
- Field Distribution illustrates the fundamental-mode cross-section qualitatively. It is not a full-wave field-intensity calculation. The equivalent circuit is an illustrative LC representation; numerical impedance and reflection results use the distributed line model.
