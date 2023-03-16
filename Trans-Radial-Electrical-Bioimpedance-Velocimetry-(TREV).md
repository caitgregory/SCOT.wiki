Primer by Don Bernstein, Alan Macy & Scott Grafton

# Overview
A bioimpedance technique known as Trans-Radial Electrical bioimpedance Velocimetry (TREV) measures impedance across the length of the forearm (Bernstein, 2009; Bernstein, Henry, Banet, & Dittrich, 2012). TREV obtains a pulsatile impedance signal arising from changes of blood velocity within the forearm arteries. TREV uses a, simple strip, four-electrode array on the forearm. It is easy to apply and, unlike transthoracic methods, is user-friendly.  The method was developed and patented by Don Bernstein MD.

## Pros
Unlike the complicated array of eight or more chest-worn electrodes and unwieldy electrode wires, the new bioimpedance method (TREV) features:
-	Requires only 4 strip electrodes and wires
-	Is “hands off” and, unlike Doppler/Echo devices, does not require a highly trained technician
-	No effect of lung water
-	Single axially-oriented signal from the radial (and ulnar) artery as opposed to multiple signals from the chest
-	Due to the radial artery being longitudinally oriented on the forearm, and the bioimpedance signal traveling along the course of the radial artery, the signal is completely anisotropic
-	Signals are highly reproducible (excellent precision)
-	Unlike transthoracic methods, determination of optimal atrioventricular and ventriculoventricular delays can be determined simultaneously with TREV Cardiac Output (CO), with no electrical cross-contamination. The forearm electrical stimulation to determine Stroke Volume does not interfere with pacemaker diagnostic and stimulating micro-voltages, as does the transthoracic array

## Cons
-	Cannot detect excess lung fluid, such as pulmonary edema in heart failure
-	Inaccurate in the presence lower arm lymphedema (rare)
-	Inaccurate in presence of upper extremity arterial obstruction (i.e. subclavian artery stenosis), especially in the elderly (7%) (rare in both arms).

# I. Electrode placement and TREV measurement using Biopac equipment

![TREV1](https://user-images.githubusercontent.com/39175662/225456257-289f63a2-74d2-4089-b187-365e43670a0c.png)

# II. Cardiac physiology measures obtained from TREV impedance signal

The following is a review of the TREV impedance signal and its transforms along with their physiologic interpretation. To aid in this interpretation, a variety of interventions are used as examples.

## IIa. Cardiac contractility
**1: The impedance wave.** When blood flows through an artery, intraluminal red blood cells will tend to align with the flow to reduce resistance. This change in orientation will reduce electrical impedance measured parallel to the flow. The parallel orientations of the radial and ulnar arteries in the forearm are well suited for this measurement. 

The following figure demonstrates the ECG wave in channel 1 (in mvolts) and Z(t) = impedance (in units of ohms/s) along the forearm in channel 2. Note that the convention in impedance cardiography is to use units Z = ohms per second. This departs from usage of Z in other branches of physics where Z is a static measure of impedance and expressed in units of ohms (Bernstein, Henry, Banet, & Dittrich, 2012). To aid in visualization, the data represents 10 heart beats averaged together. Notice how there is an abrupt drop in impedance shortly after the QRS complex of the ECG.

![image](https://user-images.githubusercontent.com/39175662/225702086-e2c08cf7-7151-458e-9bb5-3c6b9bb6e30e.png)

**2: Acceleration.** A key idea behind TREV is that a pressure wave related to cardiac stroke velocity at the opening of the aortic valve can lead to a rapid change in red blood cell orientation and drop in impedance in the forearm. To better characterize the rate of change in impedance, we take the derivative dZ/dt, which we will refer to as acceleration (Acc). The sign of Acc has been flipped to aid visualization in channel 4. (Increased Acc = Increased pressure wave).

![image](https://user-images.githubusercontent.com/39175662/225705781-d5d97ef5-c0fa-438f-a4a8-5dfcbfe3da00.png)

We can use the acceleration curve to tag several time points. The first flag in the figure above is the initiation of the pressure wave that reaches the arteries in the arm and influences red blood cell orientation and impedance. The second flag corresponds to the time when a change in stroke velocity is at a maximum: dZ(t)/dt-max. We can use the second time point to synchronize multiple heart beats rather than the R peak of the ECG. The third flag is when impedance has returned to baseline (the end of the pressure or flow change). The duration from the first to the third time point defines the systolic flow time (SFT), analogous to LVET.

**3: Contractility.** We can also take the derivative of acceleration (known in engineering as the jerk) to define when peak acceleration occurs dZ2(t)/dt2 in units of Ohms/sec^3 as shown in channel 3. This can be interpreted as the strength with which the acceleration is generated. Since this is occurring at the moment the valve is opening, it will be determined mainly by the magnitude of intraventricular pressure that was generated during isovolumic systolic contraction. That is, the jerk is an excellent index of left ventricle contractility (Con). In the derivation sections to follow, it can be shown that this relative estimate of contractility is uninfluenced by vascular compliance, arterial flow effects etc. Notice how the height of the Con wave can be used as the measure of contractility.

![image](https://user-images.githubusercontent.com/39175662/225705160-c05b9c13-c20d-4b3b-bbde-06e386d7594c.png)

### Contractility - Example 1: What happens with exercise?

Immediately after exercising we would predict increased heart rate and contractility due to increased sympathetic drive. In this example, the participant was recorded at rest and after riding a stationary bicycle.

_Before exercise:_
![image](https://user-images.githubusercontent.com/39175662/225705160-c05b9c13-c20d-4b3b-bbde-06e386d7594c.png)

_After exercise:_
![image](https://user-images.githubusercontent.com/39175662/225742794-550ab827-4a4e-481b-8019-6e8d5f4b76a4.png)

Heart rate has increased from 65.1 to 96.9 BPM (48%). Contractility (measured from the jerk) increased from to 9.75 to 18.92 ohms/sec^3 (94%). There is also a shortening of the SFT (38%).

### Contractility - Example 2: The Cold Pressor Test

TREV Strip Electrode Array was placed on the left arm of a participant. The right arm was repeatedly inserted into an ice bath.  By visual inspection alone it is possible to observe considerable beat by beat increases in Left Ventricular Contractility (channel 10) and Acceleration (channel 9) after right arm is inserted into water/ice bath.

![image](https://user-images.githubusercontent.com/39175662/225744283-8718fe55-fc24-4f8b-9021-ce6efce43de0.png)

### Contractility - Example 3: Measurements Coincident with a Premature Ventricular Contraction (PVC) 

A PVC is a relatively common event where the heartbeat is initiated by fibers in the ventricles rather than by the sinoatrial node. PVCs may cause no symptoms or may be perceived as a "skipped beat" or felt as palpitations in the chest. Single beat PVCs do not usually pose a danger. Because the beat is out of rhythm with the normal filling time and atrial contraction, the isovolumic change in ventricular pressure is reduced, resulting in a reduced pressure wave. In case 1, note the near absence of an Acceleration and Contractility wave and in case 2, channel 6 demonstrates an associated transient drop in blood pressure (BP) in addition to the absent acceleration wave.

_Case 1_
![image](https://user-images.githubusercontent.com/39175662/225746230-8e77111a-1181-4b0d-ba69-164485320468.png)

PVC Occurrence Phenomenon 1

_Case 2_
![image](https://user-images.githubusercontent.com/39175662/225747279-2e7a7e67-ed62-4e72-ae6f-1105b62d295e.png)

PVC Occurrence Phenomenon 2

### Acceleration x Contractility - Example 4: The impact of exercise on the Acceleration x Contractility Index.

An alternative measure of left ventricle contractility is the Acceleration x Contractility Index (ACI). ACI is defined as the cyclic Acceleration (channel 41) multiplied by the cyclic Contractility (channel 43).

![image](https://user-images.githubusercontent.com/39175662/225748875-cf5fefb6-f97f-4239-8894-bbe929bde510.png)

_Exercise example_
ACI: (Acceleration pk) x (Contractility pk) - before and after exercise

Note the changes in value of ACI before and after exercise (channel 47).  Prior to exercise, in the preceding 60 second period, ACI averaged less than 0.10.  After exercise, in the subsequent 60 second period, ACI averaged above 0.30 and captures the recovery process. The speed of this recovery has been used to assess individual differences in stress resilience.

## IIb. Stroke Volume

**1: Using Acc to get stroke volume.** The time from the first to third time flag (SFT) in the dZ(t)/dt2 curve, i.e., the acceleration (Acc) wave form (channel 4), corresponds to the time from opening to closing of the aortic valve. If we take the absolute value of the (Acc) and integrate between time points 1 and 3 (the SFT interval) we can estimate the relative stroke volume. 

![image](https://user-images.githubusercontent.com/39175662/225758639-7ebf677b-4576-4b1f-a655-e8d616caa667.png)

**2. Normalizing Acc before integration.** Due to ventricular-vascular coupling the Acc wave is not symmetric above and below y = 0 (channel 4). Before doing the integration of the Acc we need to make an adjustment so that the area below equals the area above over the SFT (between flags 1 and 3). Channel 5 shows the corrected acceleration curve (Acc-Cor).

![image](https://user-images.githubusercontent.com/39175662/225758871-55bba4c4-d2a4-4fb6-8dce-bbb4382a6a1d.png)

**3. The Velocity wave.** We take the absolute value of the Acc-Cor wave and integrate over the SFT interval. This is an estimate of the changes of velocity dZ(t)/dt over SFT (Vel in channel 9).

![image](https://user-images.githubusercontent.com/39175662/225759234-dfd093e4-91bc-49e1-ad0c-447b4a5fded6.png)

**4. The stroke distance.** Integrating once more, we get an estimate (in ohms) of distance (Dis, channel 10). The height (SD or stroke distance) corresponds to relative stroke volume. (See next section for derivations).

![image](https://user-images.githubusercontent.com/39175662/225759636-a63e0465-3811-45e1-82bf-6237055a8679.png)

### Stroke Volume – Example: Exercise

Using the same measurements from the exercise  data shown previously:

_Before exercise:_
![image](https://user-images.githubusercontent.com/39175662/225760132-9845cd46-86ea-4c38-98c4-54aefcb51c14.png)
 
_After exercise:_
![image](https://user-images.githubusercontent.com/39175662/225760209-df51c35f-43a2-4694-afd9-a0a382713323.png)

The stroke distance SD increases from 0.00240 to 0.00296 Ohms (23%). This demonstrates that exercise increases contractility to a far greater degree (94% increase) than changes to stroke volume (23% increase) or SFT (38%)

## IIc. Cardiac Output

The relative cardiac output can be estimated by multiplying mean stroke distance (SD) x heart rate. This is in units of Ohms*BPM and labelled KCO.

### Cardiac Output – Example: Exercise
Using the same exercise data as before, the change of relative stroke distance (a proxy for stroke volume) can be seen in channel 7. While beat by beat cardiac output KCO can be readily measured (channel 10), it can also be averaged over a sliding window average. Channel 10 (mnKCO) shows averaging over 10 heart beats. Notice the obvious differences in Con, HR and KCO on a beat to beat time scale. 

_What happens with exercise?_
![image](https://user-images.githubusercontent.com/39175662/225760911-f55ca3da-d36d-48f5-aad5-4c3f9d3849d3.png)

Exercise – Baseline and Recovery – Cardiac Output Indicator

## IId. Systemic Vascular Resistance
If a real time blood pressure measurement is available, it is possible to estimate total systemic vascular resistance (SVR) AS BP/CO.

## IIe. Heart Rate and Heart Rate Variability
Heart rate can be determined from the peaks of the acceleration time series, dZ/dt. From this, any number of techniques can be used to estimate heart rate variability.

# III. Practical Methods

## IIIa. Biopac configuration
Equipment Setup: MP160WSW, AMI100D, NICO100D, ECG100D

![image](https://user-images.githubusercontent.com/39175662/225761837-7610115d-a38c-408c-b55f-19a72b00779f.png)

ANALOG INPUTS
* CH1: Z (Velocity)
* CH2: dZ/dt (Acceleration)
* CH3: ECG

CALCULATION CHANNELS
* CH1 > CH40: Z (DC-15Hz)
* CH2 > CH41: Acceleration (0.5 - 15Hz)
* CH3 > CH42: ECG (0.1 - 35Hz)
* CH42 > CH43: ECG (50/60 Hz Notch)

## IIIb. The effect of electrode placement on TREV measurements

The following plots illustrate basic effects of inter-electrode distances along the forearm, collected in the same participant using theBioPac NICO100D.  All plots are 10 beat averages.

![image](https://user-images.githubusercontent.com/39175662/225762383-f3900b7e-d061-4fff-aea0-2f321e252f33.png)

TREV Supine Measure **(15 cm Voltage Electrode Spacing)**

![image](https://user-images.githubusercontent.com/39175662/225762489-fdbbb619-6686-471d-a8a0-f8c56887d1d4.png)

TREV Supine Measure **(14 cm Voltage Electrode Spacing)**

![image](https://user-images.githubusercontent.com/39175662/225762522-4e6ba0d6-abbe-4f3f-ac64-1379992948f6.png)

TREV Supine Measure **(7cm Voltage Electrode Spacing)**

Note that the inner electrode spacing affects the value of the base impedance Z0(TREV).  As the spacing reduces, the base impedance drops.  Also, the Distance (SD) waveform varies in relation to the base impedance (Zo).  As base impedance drops, so do the measured SD values. Thus, interpretation of TREV cardiac measures should be based on individual subject specific variance.

## IIIc. Relationship of Transthoracic stroke volume, TREV–Stroke Distance and Z0(TREV)
![image](https://user-images.githubusercontent.com/39175662/225763027-5d50e7b7-af4d-4631-8805-dcb947e995fc.png)

where SV(transthoracic) is the stroke volume estimated by conventional ICG of the thorax, Z0(TREV) is the baseline impedance of the forearm. We can estimate a scaling factor (K2) that relates TREV and SV(transthoracic). 

In the above case: W(kg) = 100kg, SV (transthoracic) = 100 ml

K2 (TREV) varies between 7 and 12 depending on the inner electrode locations on the forearm, assuming SD is registered in milli-ohms.  K2(TREV) has units of ml/kg

* 15cm spacing:  (11.61/91.96) = 1/K2(TREV) → K2(TREV) = 7.9
* 14cm spacing:  (11.14/84.49) = 1/K2(TREV) → K2(TREV) = 7.5
* 7.5cm spacing:  (4.66/46.58) = 1/K2(TREV) → K2(TREV) = 10

Relationship of Transthoracic stroke volume, TREV-contractility and Z0(TREV)

![image](https://user-images.githubusercontent.com/39175662/225762943-aaa5e2bf-8a98-4d7a-80a3-009e9187d880.png)

Here, we estimate the scalar K1 (TREV) to relate stroke volume and dZ/dt-max. 
K1 (TREV)  varies between 25 and 35 depending on the inner electrode locations on the forearm. K1(TREV) has units of ml/kg

In the above case: W(kg) = 100kg, SV (transthoracic) = 100 ml

* 15cm spacing:  sqrt(1.532/91.96)*0.262 = 1/K1(TREV) → K1(TREV) = 29.6
* 14cm spacing:  sqrt(1.135/84.49)*0.287 = 1/K1(TREV) → K1(TREV) = 30.1
* 7.5cm spacing: sqrt(0.869/46.58)*0.209 = 1/K1(TREV) → K1(TREV) = 35.0

## IIId. Averaging

When performing beat averages, if the ECG is used as synchronization reference, then the magnitude of Contractility, Acceleration, Velocity and Distance will be reduced as a consequence of varying time delays between the R–wave to TREV measurement site.  Time delays vary because of changes in vascular resistance, compliance and blood pressure.  To preserve data integrity during averaging, employ the peak value of the Acceleration waveform as the synchronization reference.

## IIIe. Ventilation Baseline Corrections

The low frequency variation of impedance due to respiration can be observed in the following plot. This can be removed by a variety of techniques including high pass filtering, baseline correction after smoothing or if an independent measure of respiration is available, residualization with a general linear model.

![image](https://user-images.githubusercontent.com/39175662/225763781-ce082735-81cb-4a01-8bed-98e3c70ec9af.png)

# IV. End-Systolic and End-Diastolic Pressure-Volume Relationship

Figure 1 relates the ECG, ventricular valve state and pressure within the aorta atria and ventricle over time.  The isovolumetric contraction time (IVCT) extends from mitral valve closure to aortic valve opening. As compared to the IVCT, the pre-ejection period (PEP) that is obtained by transthoracic impedance cardiography extends from the onset of the Q wave of the ECG of aortic valve opening. The increase of the time interval for PEP is due to the electromechanical delay (EMD). Note that in mid systole, aortic pressure exceeds left ventricular pressure.

![image](https://user-images.githubusercontent.com/39175662/225763863-78f7b5b5-d562-48b4-9834-268b219bb408.png)

Figure 1

Figure 2 replots the relationships between pressure and volume in a state space representation. Notice how intraventricular pressure rapidly increases during isovolumitric contraction.

![image](https://user-images.githubusercontent.com/39175662/225763976-5b510cbf-e84b-425f-b249-35c101581783.png)

Figure 2

Note how the temporal landmarks on the physiologic hemodynamic diagram on the left (fig. 3) parallel the fiducial landmarks on the pressure-volume loop on the right. The steeper the slope intersecting end-systolic pressure, the lower the left ventricular end-systolic volume. The smaller the LV end-systolic volume implies a large ejection fraction.  Since the end-systolic pressure is close in magnitude to mean arterial blood pressure (MAP), an approximation of afterload can be deduced therefrom.

![image](https://user-images.githubusercontent.com/39175662/225764045-d7218980-84eb-4012-8bed-8a4279d7d4dc.png)

Figure 3

**Relationship to TREV:** The 2nd time-derivative, d^2Z(t)/dt^2 max (ohm/s^3) is an index of Contractility. This Contractility Index occurs at the instant of aortic valve opening, before any volume changes occur. In essence, this Contractility Index is the ohmic image of isovolumic dP(t)/dt max and the rate of change of dP(t)/dt max, which is, d^2P(t)/dt^2 max.   This Contractility Index is a valid alternative to historical isovolumic contractility indexes.

# V. Principal Equations 
Because the arterial system is compliant and not made of rigid pipes, the relationship between changes of pressure distal to the aortic valve and left ventricular pressure are not 1:1. Here, we develop analytical methods for the assessment of Isovolumic Rate of Change of Left Ventricular Pressure (LV-dP(t)/dt), Ejection Rate of Change of Radial Artery Pressure (RA-dP(t)/dt), and Dynamic Compliance of the vasculature.

**Derivation of LV-dP(t)/dt<sub>max</sub>**

Pressure P=F/A [Eq 1]  
Where F = force and A = surface area = cm<sup>2</sup>

Further,  F = mass x acceleration = ma = dv/dt in units g x cm/s<sup>2</sup> [Eq 2]

Where the adynamic or static change in pressure ΔP = dF/dA [Eq 3]

The dynamic change in Pressure with respect to time is ΔP(t) = dF(t) / dA(t) [Eq 4]

During the isovolumic phase of cardiac contraction, dA = 0, is a constant; hence, the left ventricular isovolumic rate of change of Pressure, LV-dP(t)/dt = d(F(t)/A)/dt [Eq 5]

This quotient (Eq 5) represents the force of contraction of the myocardial muscle fibers accelerating against a bolus of non-compressible blood (F = ma).  During the isovolumic phase of LV systole, the internal surface area and volume of the LV does not change; A is thus a constant which is non-differentiable . Rearranging:

LVxdP(t)/dt = (1/A)x(dF(t)/dt) [Eq 6]

At the instant prior to opening of the aortic valve, dF(t)/dt is at maximum dF(t)/dt<sub>max</sub>, generating the maximum isovolumic rate of change of pressure during left ventricular systole

LVxdP(t)/dt<sub>max</sub> = (1/A)x(dF(t)/dt<sub>max</sub>) [Eq 7]

LV-dP/dt<sub>max</sub> is generated in the time domain of isovolumic contraction (IVCT, isovolumic contraction time). The onset of IVCT begins with closure of the mitral valve (MVC) and terminates at an instant prior to aortic valve opening (AVO) as shown in Figure 1. LV-dP(t)/d<sub>tmax</sub> and IVCT are equivalently reciprocal to each other. That is, the shorter of the IVCT inversely implies a greater magnitude of dP(t)/dt<sub>max</sub>. Thus, IVCT and dP(t)/dt<sub>max</sub> are inversely equivalent to one another with respect to LV contractility.

**Influences of Preload and Afterload: **

As an index of contractility, which implies insensitivity to preload and afterload, in actuality, dP(t)/dt<sub>max</sub> is moderately sensitive to preload, which by magnitude is the left ventricular diastolic volume (LVEDV). To compensate for this sensitivity, dP(t)/dt<sub>max</sub> must be divided by the LVEDV to yield a robust index of contractility. Even then, trivial sensitivity to preload exists. This measurement is highly invasive and difficult to measure in clinical practice. In contrast to the sensitivity of LV-dP(t)/dt<sub>max</sub> to preload, it is virtually insensitive to afterload, which causes the impediment to ventricular ejection. While several measurements of afterload have been proposed, it is now generally accepted that aortic end-systolic pressure fits the optimal description.  Inspection of the diagram (figure 2 and 3) of the left ventricular end-systolic pressure volume relationship, shows that the maximum slope intersects the left ventricular end-systolic pressure, which is equivalent in magnitude to aortic end-systolic pressure.

**Determinants of Arterial dP(t)/dt-max**

Unlike the ventricular internal surface area and ventricular volume in isovolumic systole, where dA = 0, and dV = 0, the change in the internal surface area of arterial vessels during ejection is a time-dependent, non-linear function of blood pressure. Differentiating the determinants of dP(t)/dt for arteries by parts implements the quotient rule. For dP(t)/dt of the arterial vessel walls, disregarding compliance change over distance from the LV yields the following:

dP(t)<sub>art</sub>/dt = d(dF(t)/dA(t))/dt = (1/A)x(dF(t)/dt)-(F/A<sup>2</sup>)x(dA(t)/dt) [Eq 8]

Clearly, radial artery dP/dt<sub>max</sub> will, at all times, be less than isovolumic LV-dP/dt<sub>max</sub>, due to the subtraction of the right hand side (rhs) of the differential. The magnitude of decrease is determined by the peripheral force applied to the vessel walls, as well as the continual tapering (narrowing) of the internal surface and cross-sectional area down the arterial tree. In conjunction with tapering of the distal arterial tree, the relative increase in thickness and reduction in intraluminal diameter causes progressive stiffness (elastance, ΔP/ΔV) of the distal vessels, namely the radial and ulnar arteries. The relative increase in thickness and reduction of the intraluminal internal surface and cross-sectional area can be represented by the ratio, h/r, where h = thickness and r = intraluminal radius. That is, functional stiffness, Ep is related to structural stiffness, Y, by the approximation, 

E<sub>p</sub> ≈ Y x h/r [Eq 9]

The structural stiffness Y is related to the thickness h, radius r and material composition of the vessel wall (more collagen, less elastin), which increases as the arteries progressively taper downstream. Upon onset of aortic blood flow, the thin-walled viscoelastic proximal aorta expands easily as compared to the stiffer non-elastic peripheral arteries, such as the radial artery. As blood is ejected into the proximal aorta, a portion of the stroke volume is stored radially as potential energy in the expanded (distended) lumen. Simultaneously, the residual stroke volume is ejected axially to the periphery. Expulsion of stored blood, representing potential energy, occurs, temporally, as ventricular pressure falls below aortic pressure during mid systolic ejection (fig. 1, fig. 4). Due to recoil of the proximal aorta, stored blood as potential energy is expelled as kinetic energy. The continuous forward flow of blood during systole and diastole is a function of two hemodynamic phenomena; 1) the axial flow of blood, which diminishes in mid- systole, and ceases with aortic valve closure and 2), simultaneous recoil unloading of the stored blood in the proximal aorta as aortic pressure exceeds ventricular pressure in mid systole. Thus, as forward axial blood flow during systole diminishes and then ceases, the stored blood is expelled from the distended aorta as kinetic energy. Flow out of the distended proximal aorta extends throughout diastole exhibiting mono-exponential pressure decay (fig. 4). This is the genesis of continuous, rather than pulsatile blood flow. A stiff, non-compliant proximal aorta, especially in the elderly, can be deduced when cannulating the radial artery and observing the flow out of the cannula. In the stiff proximal aorta, blood flow can be observed to have both a pulsatile (AC) and a continuous (DC) component. In this case there is no potential energy to be expelled as kinetic energy, therefore mono-exponential pressure decay in diastole has a very steep down-slope to end-diastole (fig. 5). In the case of a compliant proximal aorta, as axial flow diminishes before closure of the aortic valve, the potential energy stored is expelled as kinetic energy well into the end of diastole. In this case, the slope of the mono-exponential pressure decay is of lesser slope as compared to stiff arteries (fig. 5).

![image](https://user-images.githubusercontent.com/39175662/225768778-cb68b8df-0134-4ee5-badf-9e298221986d.png)

Figure 4

Thus, in the young, compliant aorta, flow appears to be continuous and non-pulsatile. Thus, phenomenologically, the heart and arteries mimic and function similarly to a Windkessel. Physiologically, this is known as ventricular-arterial or ventricular-vascular coupling.

![image](https://user-images.githubusercontent.com/39175662/225768879-4d8a164a-d001-48dd-984b-c482fce6be68.png)

Figure 5

Numerous studies have shown that the magnitude of isovolumic LV-dP(t)/dt<sub>max</sub> is, by magnitude, between two (2) to three (3) times greater than radial (R) artery (RA) dP(t)/dt<sub>max</sub> (i.e. RA-dP(t)/dt<sub>max</sub>.). This relationship holds over the full gamut of preload, afterload, and contractility changes. Inspection and interpretation of differential equation 7 shows that isovolumic LV-dP(t)/dt<sub>max</sub> is affected only by the maximum rate of change of force, dF(t)/dt<sub>max</sub>, whereas peripheral arterial dP(t)/dt<sub>max</sub> (i.e. RA-dP(t)/dt<sub>max</sub>) is affected by locally applied force (F), the rate of change of force (dF(t)/dt) to the radial artery, the change of internal surface area (dA(t)) and the rate of change of the cross-sectional and internal surface area of the radial artery (dA(t)/dt). Clearly, the reduction of force (F) and the rate of change of force (dF(t)/dt) in the radial artery during ejection are less than that of the left ventricle during isovolumic systole. Additionally, subtraction of the rhs of the differential of peripheral arteries further reduces RA-dP(t)/dt<sub>max</sub>. Inspection of the rhs of the differential can be interpreted as follows: dA(t)/dt<sub>max</sub> is of trivial consequence as a function of stiff arterial walls resisting change in radial artery internal and cross-sectional area A (i.e. dA→0). However, while the magnitude of force F applied to the radial arterial wall is somewhat diminished, by percentage, the internal surface area A decreases more than the reduction in force.     Therefore, the ratio of F/A2 in the RA is undoubtedly greater than F/A2 in the proximal aorta. This predicts that proximal aortic maximum dP(t)/dt would be greater than RA-dP(t)/dt<sub>max</sub>, which is true.  However, due to the much greater rate of change of proximal aortic dA(t)/dt<sub>max</sub>, versus the radial artery RA-dA(t)/dt<sub>max</sub>, this somewhat attenuates the difference. Thus, even if the maximum rate of change of force in the radial artery (RA-dF(t)/dt<sub>max</sub>) were equivalent to the maximum rate of change of force in the left ventricle during isovolumic systole (LV-dP(t)/dt<sub>max</sub>) (which it isn’t), the subtraction of the rhs of the differential would still render RA-dP/dt<sub>max</sub> less than LV-dP(t)/dt<sub>max</sub>. Recent studies have shown that, while diminished, in many clinical scenarios, relative change in RA-dP(t)/dt<sub>max</sub> is a valid surrogate for changes in isovolumic LV-dP(t)/dt<sub>max</sub>. It is interesting to note that, pulse pressure (ΔP, SBP-DBP) progressively increases as the arteries monotonically taper down the arterial tree. As force F decreases, A decreases by percentage even more. Thus, the ratio of ΔA/ΔF decreases as arterial vessels continue to taper down the arterial tree. It is interesting to note that, increased pulse pressure ΔP is associated with increased systolic pressure and decreased diastolic pressure. The magnitude of ΔP is important in the diagnosis and treatment of increased systemic arterial pressure (hypertension).
Compliance of the Aorta and Peripheral Arteries

Upon opening of the aortic valve, the blood bolus (SV) is accelerated into the systemic circulation, namely into the proximal aorta. Unlike the static volume of the ventricle in isovolumic systole, blood is accelerated axially toward peripheral arteries as well as radially against the internal surface area (A) of the proximal viscoelastic arterial walls over a segment S. Since the downstream arterial vessel walls are of increasing thickness h, and decreasing intra-luminal radius r, internal surface area A, and luminal volume, V, the quotient of the volume change ΔV at any pressure change ΔP at any time t, represents a static compliance, C<sub>art</sub>:

C<sub>art</sub> = dA x S / dP = dV / dP [Eq 10]

Due to the time-dependent nature of pressure-induced expansion and recoil, pulsatile blood flow in the proximal and peripheral arteries is a dynamic, time-dependent function. Therefore, dynamic compliance, dC(t)<sub>art</sub> is given as:

dC(t)<sub>art</sub> = dV(t) / dP(t) [Eq 11]

Thus, from this ratio, it can be deduced that, compliance in the proximal aorta is greater than compliance in the smaller, stiffer peripheral arteries during pressure deformation. Since the change in volume in the proximal aorta is greater than the radial artery (RA), and the pulse pressure lower in the proximal aorta versus that in the RA, the compliance change in the proximal aorta is greater than that of the compliance of the radial artery.  And due to the varying time-dependent compliance of the vessel walls over a systolic pressure pulse, the dynamical rate of change of compliance, dC(t)art/dt is given as:

dC(t)<sub>art</sub>/dt = d(dV(t)/dP(t))/dt = 1/P x dV(t)/dt - V/P<sup>2</sup> x dP(t)/dt [Eq 12]

Similar to the change of compliance, which is a non-linear pressure dependent function, the rate of change of compliance is a much greater non-linear function of the rate of change of blood pressure.  
Reiterating, for dP(t)/dt of the arterial vessel walls, disregarding 
compliance changes:

dP(t)<sub>art</sub>/dt = d(dF(t)/dA(t))/dt = 1/A x dF(t)/dt - F/A<sup>2</sup> x dA(t)/dt [Eq 13]

As concerns the magnitude of the rate of change of compliance dC(t)/dt of the proximal aorta versus the peripheral arteries, such as the radial artery (RA), it is quite apparent that, since the magnitude and rate of expansion of the proximal aorta is much greater than the RA, the rate of change of volume of the proximal aorta is, by many magnitudes, greater than the RA (RA-dV(t)/dt→0). Thus, for the proximal aorta, the left hand side (lhs) of the differential of eq 13 would be much greater than the rhs. Additionally, and referring to Eq 12, since the volume V of the radial artery is much less than that in the proximal aorta, and the pressure P being larger, the ratio of V/P2 of the RA is much less than that of the proximal aorta. While dP(t)/dt<sub>max</sub> of the proximal aorta is perhaps twice to three times the magnitude of the radial artery, the net reduction of RA compliance and rate of change of compliance is, by magnitude, much less than the highly compliant proximal aorta.

Thus, if compliance C is multiplied by pulse pressure (ΔP), the result is stroke volume (SV), That is:

SV = ΔV = C x ΔP = mL = Volume [Eq 14]

It follows that the rate of change of volume dV(t)/dt would be compliance C multiplied by dP(t)/dt.
 
Thus:

dV(t)/dt = C x dP(t)/dt = mL/s = Flow [Eq 15]

It follows that, acceleration of blood flow is given as:

d<sup>2</sup>V(t)/dt<sup>2</sup> = dC(t)/dt x dP(t)/dt = mL / s<sup>2</sup> = Acceleration [Eq 16]

which is the product of two differentials. The components of the differentials are given as follows:

d<sup>2</sup>V(t)/dt<sup>2</sup> = d(dV(t)/dP(t))/dt x d(dF(t)/dA(t))/dt = Acceleration [Eq 17]

Rearranging and simplifying the variables of dC(t)/dt x dP(t)/dt yields:

d<sup>2</sup>V(t)/dt<sup>2</sup> = (cm<sup>3</sup>⋅cm⋅s<sup>2</sup> / g)/s x (g⋅cm)/s<sup>2</sup>⋅cm<sup>2</sup>)/s = mL / s<sup>2</sup> = Acceleration [Eq 18]

