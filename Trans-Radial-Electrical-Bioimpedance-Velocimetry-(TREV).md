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

![image](https://user-images.githubusercontent.com/39175662/226059266-0d948d41-f535-4dc6-8fea-a7feec43cef2.png)

**2: Acceleration.** A key idea behind TREV is that a pressure wave related to cardiac stroke velocity at the opening of the aortic valve can lead to a rapid change in red blood cell orientation and drop in impedance in the forearm. To better characterize the rate of change in impedance, we take the derivative dZ/dt, which we will refer to as acceleration (Acc). The sign of Acc has been flipped to aid visualization in channel 4. (Increased Acc = Increased pressure wave).

![image](https://user-images.githubusercontent.com/39175662/226059525-f8fb3291-279f-4d3c-8b4a-9316cd18721d.png)

We can use the acceleration curve to tag several time points. The first flag in the figure above is the initiation of the pressure wave that reaches the arteries in the arm and influences red blood cell orientation and impedance. The second flag corresponds to the time when a change in stroke velocity is at a maximum: dZ(t)/dt-max. We can use the second time point to synchronize multiple heart beats rather than the R peak of the ECG. The third flag is when impedance has returned to baseline (the end of the pressure or flow change). The duration from the first to the third time point defines the systolic flow time (SFT), analogous to LVET.

**3: Contractility.** We can also take the derivative of acceleration (known in engineering as the jerk) to define when peak acceleration occurs dZ2(t)/dt2 in units of Ohms/sec<sup>3</sup> as shown in channel 3. This can be interpreted as the strength with which the acceleration is generated. Since this is occurring at the moment the valve is opening, it will be determined mainly by the magnitude of intraventricular pressure that was generated during isovolumic systolic contraction. That is, the jerk is an excellent index of left ventricle contractility (Con). In the derivation sections to follow, it can be shown that this relative estimate of contractility is uninfluenced by vascular compliance, arterial flow effects etc. Notice how the height of the Con wave can be used as the measure of contractility.

![image](https://user-images.githubusercontent.com/39175662/226065458-0c184abd-a28e-4e52-8c9d-ac472498be65.png)

### Contractility - Example 1: What happens with exercise?

Immediately after exercising we would predict increased heart rate and contractility due to increased sympathetic drive. In this example, the participant was recorded at rest and after riding a stationary bicycle.

_Before exercise:_  
![image](https://user-images.githubusercontent.com/39175662/226065458-0c184abd-a28e-4e52-8c9d-ac472498be65.png)

_After exercise:_  
![image](https://user-images.githubusercontent.com/39175662/225742794-550ab827-4a4e-481b-8019-6e8d5f4b76a4.png)

Heart rate has increased from 65.1 to 96.9 BPM (48%). Contractility (measured from the jerk) increased from to 9.75 to 18.92 ohms/sec<sup>3</sup> (94%). There is also a shortening of the SFT (38%).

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
_Exercise example_ ACI: (Acceleration pk) x (Contractility pk) - before and after exercise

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

**Relationship to TREV:** The 2nd time-derivative, d<sup>2</sup>Z(t)/dt<sup>2</sup> max (ohm/s<sup>3</sup>) is an index of Contractility. This Contractility Index occurs at the instant of aortic valve opening, before any volume changes occur. In essence, this Contractility Index is the ohmic image of isovolumic dP(t)/dt max and the rate of change of dP(t)/dt max, which is, d<sup>2</sup>P(t)/dt<sup>2</sup> max.   This Contractility Index is a valid alternative to historical isovolumic contractility indexes.

# V. Principal Equations 
Because the arterial system is compliant and not made of rigid pipes, the relationship between changes of pressure distal to the aortic valve and left ventricular pressure are not 1:1. Here, we develop analytical methods for the assessment of Isovolumic Rate of Change of Left Ventricular Pressure (<sub>LV</sub>dP(t)/dt), Ejection Rate of Change of Radial Artery Pressure (<sub>RA</sub>dP(t)/dt), and Dynamic Compliance of the vasculature.

**Derivation of <sub>LV</sub>dP(t)/dt<sub>max</sub>**

Pressure P=F/A [Eq 1]  
Where F = force and A = surface area = cm<sup>2</sup>

Further,  F = mass x acceleration = ma = dv/dt in units g x cm/s<sup>2</sup> [Eq 2]

Where the adynamic or static change in pressure ΔP = dF/dA [Eq 3]

The dynamic change in Pressure with respect to time is ΔP(t) = dF(t) / dA(t) [Eq 4]

During the isovolumic phase of cardiac contraction, dA = 0, is a constant; hence, the left ventricular isovolumic rate of change of Pressure, <sub>LV</sub>dP(t)/dt = d(F(t)/A)/dt [Eq 5]

This quotient (Eq 5) represents the force of contraction of the myocardial muscle fibers accelerating against a bolus of non-compressible blood (F = ma).  During the isovolumic phase of LV systole, the internal surface area and volume of the LV does not change; A is thus a constant which is non-differentiable . Rearranging:

<sub>LV</sub>dP(t)/dt = (1/A)x(dF(t)/dt) [Eq 6]

At the instant prior to opening of the aortic valve, dF(t)/dt is at maximum dF(t)/dt<sub>max</sub>, generating the maximum isovolumic rate of change of pressure during left ventricular systole

<sub>LV</sub>dP(t)/dt<sub>max</sub> = (1/A)x(dF(t)/dt<sub>max</sub>) [Eq 7]

<sub>LV</sub>dP/dt<sub>max</sub> is generated in the time domain of isovolumic contraction (IVCT, isovolumic contraction time). The onset of IVCT begins with closure of the mitral valve (MVC) and terminates at an instant prior to aortic valve opening (AVO) as shown in Figure 1. <sub>LV</sub>dP(t)/d<sub>tmax</sub> and IVCT are equivalently reciprocal to each other. That is, the shorter of the IVCT inversely implies a greater magnitude of dP(t)/dt<sub>max</sub>. Thus, IVCT and dP(t)/dt<sub>max</sub> are inversely equivalent to one another with respect to LV contractility.

**Influences of Preload and Afterload**

As an index of contractility, which implies insensitivity to preload and afterload, in actuality, dP(t)/dt<sub>max</sub> is moderately sensitive to preload, which by magnitude is the left ventricular diastolic volume (LVEDV). To compensate for this sensitivity, dP(t)/dt<sub>max</sub> must be divided by the LVEDV to yield a robust index of contractility. Even then, trivial sensitivity to preload exists. This measurement is highly invasive and difficult to measure in clinical practice. In contrast to the sensitivity of <sub>LV</sub>dP(t)/dt<sub>max</sub> to preload, it is virtually insensitive to afterload, which causes the impediment to ventricular ejection. While several measurements of afterload have been proposed, it is now generally accepted that aortic end-systolic pressure fits the optimal description.  Inspection of the diagram (figure 2 and 3) of the left ventricular end-systolic pressure volume relationship, shows that the maximum slope intersects the left ventricular end-systolic pressure, which is equivalent in magnitude to aortic end-systolic pressure.

**Determinants of Arterial dP(t)/dt-max**

Unlike the ventricular internal surface area and ventricular volume in isovolumic systole, where dA = 0, and dV = 0, the change in the internal surface area of arterial vessels during ejection is a time-dependent, non-linear function of blood pressure. Differentiating the determinants of dP(t)/dt for arteries by parts implements the quotient rule. For dP(t)/dt of the arterial vessel walls, disregarding compliance change over distance from the LV yields the following:

dP(t)<sub>art</sub>/dt = d(dF(t)/dA(t))/dt = (1/A)x(dF(t)/dt)-(F/A<sup>2</sup>)x(dA(t)/dt) [Eq 8]

Clearly, radial artery dP/dt<sub>max</sub> will, at all times, be less than isovolumic <sub>LV</sub>dP/dt<sub>max</sub>, due to the subtraction of the right hand side (rhs) of the differential. The magnitude of decrease is determined by the peripheral force applied to the vessel walls, as well as the continual tapering (narrowing) of the internal surface and cross-sectional area down the arterial tree. In conjunction with tapering of the distal arterial tree, the relative increase in thickness and reduction in intraluminal diameter causes progressive stiffness (elastance, ΔP/ΔV) of the distal vessels, namely the radial and ulnar arteries. The relative increase in thickness and reduction of the intraluminal internal surface and cross-sectional area can be represented by the ratio, h/r, where h = thickness and r = intraluminal radius. That is, functional stiffness, Ep is related to structural stiffness, Y, by the approximation, 

E<sub>p</sub> ≈ Y x h/r [Eq 9]

The structural stiffness Y is related to the thickness h, radius r and material composition of the vessel wall (more collagen, less elastin), which increases as the arteries progressively taper downstream. Upon onset of aortic blood flow, the thin-walled viscoelastic proximal aorta expands easily as compared to the stiffer non-elastic peripheral arteries, such as the radial artery. As blood is ejected into the proximal aorta, a portion of the stroke volume is stored radially as potential energy in the expanded (distended) lumen. Simultaneously, the residual stroke volume is ejected axially to the periphery. Expulsion of stored blood, representing potential energy, occurs, temporally, as ventricular pressure falls below aortic pressure during mid systolic ejection (fig. 1, fig. 4). Due to recoil of the proximal aorta, stored blood as potential energy is expelled as kinetic energy. The continuous forward flow of blood during systole and diastole is a function of two hemodynamic phenomena; 1) the axial flow of blood, which diminishes in mid- systole, and ceases with aortic valve closure and 2), simultaneous recoil unloading of the stored blood in the proximal aorta as aortic pressure exceeds ventricular pressure in mid systole. Thus, as forward axial blood flow during systole diminishes and then ceases, the stored blood is expelled from the distended aorta as kinetic energy. Flow out of the distended proximal aorta extends throughout diastole exhibiting mono-exponential pressure decay (fig. 4). This is the genesis of continuous, rather than pulsatile blood flow. A stiff, non-compliant proximal aorta, especially in the elderly, can be deduced when cannulating the radial artery and observing the flow out of the cannula. In the stiff proximal aorta, blood flow can be observed to have both a pulsatile (AC) and a continuous (DC) component. In this case there is no potential energy to be expelled as kinetic energy, therefore mono-exponential pressure decay in diastole has a very steep down-slope to end-diastole (fig. 5). In the case of a compliant proximal aorta, as axial flow diminishes before closure of the aortic valve, the potential energy stored is expelled as kinetic energy well into the end of diastole. In this case, the slope of the mono-exponential pressure decay is of lesser slope as compared to stiff arteries (fig. 5).

![image](https://user-images.githubusercontent.com/39175662/225768778-cb68b8df-0134-4ee5-badf-9e298221986d.png)  
Figure 4

Thus, in the young, compliant aorta, flow appears to be continuous and non-pulsatile. Thus, phenomenologically, the heart and arteries mimic and function similarly to a Windkessel. Physiologically, this is known as ventricular-arterial or ventricular-vascular coupling.

![image](https://user-images.githubusercontent.com/39175662/225768879-4d8a164a-d001-48dd-984b-c482fce6be68.png)  
Figure 5

Numerous studies have shown that the magnitude of isovolumic <sub>LV</sub>dP(t)/dt<sub>max</sub> is, by magnitude, between two (2) to three (3) times greater than radial (R) artery (RA) dP(t)/dt<sub>max</sub> (i.e. <sub>RA</sub>dP(t)/dt<sub>max</sub>). This relationship holds over the full gamut of preload, afterload, and contractility changes. Inspection and interpretation of differential equation 7 shows that isovolumic (<sub>LV</sub>dP(t)/dt<sub>max</sub>)is affected only by the maximum rate of change of force, dF(t)/dt<sub>max</sub>, whereas peripheral arterial dP(t)/dt<sub>max</sub> (i.e. <sub>RA</sub>dP(t)/dt<sub>max</sub>) is affected by locally applied force (F), the rate of change of force (dF(t)/dt) to the radial artery, the change of internal surface area (dA(t)) and the rate of change of the cross-sectional and internal surface area of the radial artery (dA(t)/dt). Clearly, the reduction of force (F) and the rate of change of force (dF(t)/dt) in the radial artery during ejection are less than that of the left ventricle during isovolumic systole. Additionally, subtraction of the rhs of the differential of peripheral arteries further reduces <sub>RA</sub>dP(t)/dt<sub>max</sub>. Inspection of the rhs of the differential can be interpreted as follows: dA(t)/dt<sub>max</sub> is of trivial consequence as a function of stiff arterial walls resisting change in radial artery internal and cross-sectional area A (i.e. dA→0). However, while the magnitude of force F applied to the radial arterial wall is somewhat diminished, by percentage, the internal surface area A decreases more than the reduction in force.     Therefore, the ratio of F/A2 in the RA is undoubtedly greater than F/A2 in the proximal aorta. This predicts that proximal aortic maximum dP(t)/dt would be greater than <sub>RA</sub>dP(t)/dt<sub>max</sub>, which is true.  However, due to the much greater rate of change of proximal aortic dA(t)/dt<sub>max</sub>, versus the radial artery <sub>RA</sub>dA(t)/dt<sub>max</sub>, this somewhat attenuates the difference. Thus, even if the maximum rate of change of force in the radial artery (<sub>RA</sub>dF(t)/dt<sub>max</sub>) were equivalent to the maximum rate of change of force in the left ventricle during isovolumic systole (<sub>LV</sub>dP(t)/dt<sub>max</sub>) (which it isn’t), the subtraction of the rhs of the differential would still render <sub>RA</sub>dP/dt<sub>max</sub> less than <sub>LV</sub>dP(t)/dt<sub>max</sub>. Recent studies have shown that, while diminished, in many clinical scenarios, relative change in <sub>RA</sub>dP(t)/dt<sub>max</sub> is a valid surrogate for changes in isovolumic <sub>LV</sub>dP(t)/dt<sub>max</sub>. It is interesting to note that, pulse pressure (ΔP, SBP-DBP) progressively increases as the arteries monotonically taper down the arterial tree. As force F decreases, A decreases by percentage even more. Thus, the ratio of ΔA/ΔF decreases as arterial vessels continue to taper down the arterial tree. It is interesting to note that, increased pulse pressure ΔP is associated with increased systolic pressure and decreased diastolic pressure. The magnitude of ΔP is important in the diagnosis and treatment of increased systemic arterial pressure (hypertension).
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

As concerns the magnitude of the rate of change of compliance dC(t)/dt of the proximal aorta versus the peripheral arteries, such as the radial artery (RA), it is quite apparent that, since the magnitude and rate of expansion of the proximal aorta is much greater than the RA, the rate of change of volume of the proximal aorta is, by many magnitudes, greater than the RA (<sub>RA</sub>dV(t)/dt→0). Thus, for the proximal aorta, the left hand side (lhs) of the differential of eq 13 would be much greater than the rhs. Additionally, and referring to Eq 12, since the volume V of the radial artery is much less than that in the proximal aorta, and the pressure P being larger, the ratio of V/P2 of the RA is much less than that of the proximal aorta. While dP(t)/dt<sub>max</sub> of the proximal aorta is perhaps twice to three times the magnitude of the radial artery, the net reduction of RA compliance and rate of change of compliance is, by magnitude, much less than the highly compliant proximal aorta.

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

The information provided in this document represents an analytical unpublished and novel approach to the better understanding of the peak rate of change of pressure of the left ventricular isovolumic phase of systole, <sub>LV</sub>dP(t)/dt<sub>max</sub>, and in the ejection phase, proximal aortic dP(t)/dt<sub>max</sub>, and radial artery dP(t)/dt<sub>max</sub>, (<sub>RA</sub>dP(t)/dt<sub>max</sub>). In contrast to an analytical approach to this subject, using concrete mathematical theory, which is universally understood, most discussions that approach this subject explain these phenomena solely in subjective verbal explanations. In conclusion, it can be reliably stated that, by differentiating isovolumic <sub>LV</sub>dP(t)/dt<sub>max</sub>, it clearly demonstrates that this parameter is solely a function of the rate of change of force dF(t)/dt. By contrast, reduced peripheral systemic arterial dP(t)/dt<sub>max</sub> is multifactorial, and not only a function of reduced downstream dF(t)/dt<sub>max</sub>. It is also affected by the downstream tapering of the peripheral arteries, where the increased pulse pressure entails reduction in vessel compliance C, ΔV/ΔP, and time varying increased elastance ΔP/ΔV, which are caused by progressive thickening h and reduction of luminal radius r, internal and cross-sectional area A, and reduced intraluminal volume V.

**Detailed Explanation of Contractility**

![image](https://user-images.githubusercontent.com/39175662/225771296-f32475af-17fe-44ef-8e13-3e7e47b587d0.png)  
Figure 6

The pressure volume loop in Figure 6 shows that increased Stroke Volume (SV) is a consequence of increased dP/dt<sub>max</sub>. The salient aspects of TREV:

* Stroke Contractility:  the derivative of Acceleration (ohms/sec<sup>3</sup>)
* Stroke Acceleration: dZ/dt (ohms/sec<sup>2</sup>)
* Stroke Velocity: the integral of Acceleration (ohms/sec)
* Stroke Distance: the integral of Stroke Velocity (ohms)
* Stroke Cardiac Output: Stroke Distance x Heart Rate

Regarding the slope of the LV end-systolic pressure-volume relationship (LVESPVR), consider point 4, which represents LVESP, the greater this value implies that, the greater the intrinsic contractility of the LV. This generates the highest isovolumic pressure (point 2 to point 3) and rate of change of pressure (dP(t)/dt<sub>max</sub>) (point 2 to point 3). The longer the ejection phase of LV systole (point 3 to point 4) at the greatest ejection rate of LV volume, will generate the smallest end-systolic volume (point 1).

![image](https://user-images.githubusercontent.com/39175662/225771561-961f12ec-fc14-4188-9903-a14ce28fe94f.png)  
Figure 7

In Figure 7, note that, at aortic valve closure (point 4 on Figure 6) the  higher pressure at aortic valve closure at the dicrotic notch, LVEDV(blue line) is inversely related to the ventricular end-systolic pressure (red line). This is precisely the relationship of point 4 and point 1 on figure 6. Specifically, as point 4 moves up and to the left, left ventricular end-systolic volume (point 1) moves the left as well. At a constant LVEDV, with the end-systolic volume moving to the left, produces increased SV. That is, the arrow in the middle of the ESPVR increases in breadth. The smaller the LVESV simply means that a greater percentage of the LVEDV has been ejected. Putting this description in clinical context, the smaller the LVESV, the higher the ejection fraction (EF). The EF is given mathematically as, (LVEDV-LVESV/LVEDV). This means that, the larger the numerator, the higher the quotient, which represents a higher EF. Since SV = LVEDV-LVESV, the EF can be expressed as, SV/LVEDV. The greater the slope of the ESPVR, the greater the EF. Clearly, the highest LV pressure, attained in the shortest period of time from closure of the mitral valve to aortic valve opening (points 2 to 3 on the ESPVR), and generating the greatest volume of blood ejected during the ejection phase of LV systole, represents the power of the heart considered as a reciprocating mechanical pump. Thus, the higher the LV-ESP, in conjunction with the smallest LV-ESV generates a greater slope (pressure increases on the y-axis, as ESV decreases on the x-axis).

**Frank-Starling Mechanism**

The hemodynamic consequences of optimizing Left Ventricular End Diastolic Volume (LVEDV), according to the Frank-Starling mechanism, increases Stroke Volume (SV) by increasing dP/dt max as a consequence of stretch of the LV myocardial fibers.  The most important parameter to optimize is dP/dt max, which increases SV.  Starling’s mechanism is not directly associated with homeometric autoregulation , which depends on afterload. Starling’s mechanism depends on heterometric autoregulation, which is associated with increased preload. Increasing preload causes increased stretch of the ventricular myocardium, and by heterometric mechanisms generates increased force of contraction (i.e. increased Left Ventricular Isovolumic dP(t)/dt<sub>max</sub>).

Ventilation modulates the TREV base impedance.  Inspiration reduces SV and expiration increases SV. During inspiration, the induced negative intrathoracic pressure causes right ventricular volume to decrease. This also causes pulmonary artery flow to decrease, as well as pulmonary venous flow into the left atrium. These events result in reduced left ventricular end-diastolic volume, which is, in effect, reduction in preload. The reduced preload results in reduced SV. Upon expiration, the negative intrathoracic pressure decreases, effectively allowing greater flow into the right ventricle. Increased right ventricular preload results in increased right ventricular SV. Increased blood flow in the pulmonary artery results in increased pulmonary venous flow to the left atrium, resulting in increased left atrial volume. Upon passive flow from the left atrium, in addition to active contraction of the left atrium, results in increased left ventricular end-diastolic volume (LVEDV). Increased LVEDV effectively increases LV preload. Additionally, stretch of the left ventricular myocardium increases the force of contraction by means of heterometric autoregulation. This form of increasing contractility by myocardial stretch is known as the Frank-Starling Mechanism, otherwise known as Starling's Law of the heart. Because the peaks of dZ/dt (i.e. dZ(t)/dt<sub><sub>max</sub></sub>) do not follow the respiratory variations, two mechanisms are operative in this clinical scenario. First, respiratory variation affects the base impedance. When transradial Zo increases, dZ/dt<sub>max</sub> increases. When transradial Zo decreases, dZ/dt<sub>max</sub> decreases. The second method operative with ventilatory oscillations is discussed above. In other words, dZ/dt<sub>max</sub> is affected by 1) ventilatory variations in Zo, and 2) SV variations due to variations in LV preload with ventilatory oscillations.  The asynchronous undulations show with the magnitude of dZ/dt<sub>max</sub>, are of dual origin, as discussed above. This is mechanically-induced ventilatory modulated hemodynamics.

# Further Reading:

Antonini L, Auriti A, Pasceri V, et al. “Optimization of the atrioventricular delay in sequential biventricular pacing: physiologic bases, critical review, and new purposes,”  Europace 2012; 14:929-938

Bernstein DP et al. “Apparatus and Method for determining an approximation of the stroke volume and cardiac output of the heart,” Patent No.: US 6,5111,438 B2. Date of Patent: 28 Jan 2003

Bernstein DP. “Apparatus for determination of stroke volume using the brachial artery,” Patent No.: US 7,261,697. Date of patent: 28 Aug 2007.

Bernstein DP. “Apparatus and method for determination of stroke volume using the brachial artery,”  Patent No.: US 7,806,830 B2. Date of Patent: 5 Oct 2010.

Bernstein DP. “Method and Apparatus for determination of left ventricular stroke volume and cardiac output using the arteries of the forearm,” Patent No.: US 9,451,888 B1. Date of patent: 27 Sept 2016.

Bernstein DP. “Method and Apparatus for determination of left ventricular stroke volume and cardiac output using the arteries of the forearm by means of integration technique,” Patent No.: US 10,524,668 B2. Date of patent: 7 January 2020.

D.P. Bernstein, “Impedance cardiography: pulsatile blood flow and the biophysical and electrodynamic basis for the stroke volume equations,” J. Electr. Bioimp., vol. 1, pp. 2-17, Dec. 2010.

D.P. Bernstein, and H.J. Lemmens, “Stroke volume equation for impedance cardiography,” Med. Biol. Eng. Comput., vol. 43, pp. 443- 450, Jul. 2005.

Bernstein DP.  “Oxygen transport and utilization in trauma: with special reference to hemorrhagic  shock and the rationale for transfusion,” In Capan LM, Miller SM, Turndorf H (Eds). Trauma Anesthesia and Intensive Care. J.B. Lippincott, Philadelphia. 1991: pp. 115-166

Bernstein DP et al. “Validation of stroke volume and cardiac output by electrical interrogation of the brachial artery in normals: assessment of strengths, limitations, and sources of error,”  J Clin Monit Comput. 2015; 29:789-800.

Bernstein DP. Cardiovascular Physiology.  In Alvarez A. Brodsky JB, Lemmens H. (Eds.). “Morbid Obesity: Perioperative Management,” 2nd edition. Cambridge University Press. 2010. pp. 1-18.

Bernstein DP. Impedance Cardiography. “Pulsatile blood flow and the biophysical and electrodynamic basis of the stroke volume equations,”  J Electr Bioimp. 2010; 1:2-17

Bernstein, D.P., Henry, I.C., Banet, M.J., & Dittrich, T. (2012). Stroke volume obtained by electrical interrogation of the brachial artery: transbrachial electrical bioimpedance velocimetry. Physiological Measurement, 33, 629-649.

Bertini M, Delgado V, Bax JJ, et al. “Why, how and when do we need to optimize the setting of cardiac resynchronization therapy?” Europace 2009; 11:v46-v57

J.M. Bland, and D.G. Altman, “Statistical methods for assessing agreement between two methods of clinical measurement,” Lancet, vol. 1, pp. 307-310, Feb. 1986.

Brabham WW, Gold MR. “The role of AV and VV optimization for CRT,” J Arrhythmia 2013; 29:153-161

Braun MU, Schnabel A, Rauwolf T, et al. “Impedance cardiography as a noninvasive technique for atrioventricular interval optimization in cardiac resynchronization therapy,”  J Interventional Card Electrophysiol. 2005; 13:223-229

D. Chemla, P. Demolis, M. Thyrault, D. Annane, Y. LeCarpentier, and J.F. Giudicelli, “Blood flow acceleration in the carotid and brachial arteries of healthy volunteers: respective contributions of cardiac performance and local resistance,” Fundam. Clin. Pharmacol., vol. 10, pp. 393-399, Feb. 1996.

D. Chemla, J. Levenson, P.Valensi, Y. LeCarpentier, J.C. Pourny, I.P. Merli, and A. Simon, “Effect of Beta adrenoceptors and thyroid hormones on velocity and acceleration of peripheral arterial flow in hyperthyroidism,” Am. J. Cardiol., vol. 65, pp. 494-500, Feb. 1990.

Chin KL, Skiba M, Tonkin A, et al. “The treatment gap in patients with chronic systolic heart failure: a systematic review of evidence-based prescribing in practice,” Heart Fail Rev 2016; 21:675-697

L.A. Critchley, R.M. Calcroft, P.Y. Tan, J. Kew, and J.A. Critchley, “The effect of lung injury and excessive lung fluid, on impedance cardiac output measurements, in the critically ill,” Intensive Care Med., vol. 26, pp. 679-685.

L.A. Critchley, and J.A. Critchley, “A meta-analysis of studies using bias and precision statistics to compare cardiac output measurement techniques,” J. Clin. Monit. Comput., vol. 15, pp. 85-91, Feb. 1999.

Daubert C, Behar N, Martins RP, et al. “Avoiding non-responders to cardiac resynchronization therapy: a practical guide,” Eur Heart J 2017; 38:1463-1472

Desai AS. “Heart failure with preserved ejection fraction,”  J Am Coll Cardiol 2013; 62:272-274

DE Vecchis R, Ariano C. “Aldosterone receptor antagonists decrease mortality and cardiovascular hospitalizations in chronic heart failure with reduced ejection fraction, but not in chronic heart failure with preserved ejection fraction: a meta-analysis of randomized controlled trials,” Minerva Cardioangiol 2017; 65:427-442

Dillier R, Kobza R, Erne s, et al. “Noninvasive detection of left-ventricular systolic dysfunction by acoustic cardiography in atrial fibrillation,” Cardiol Res Pract. 2011; article ID 173102. 7 pages. 

Dupuis JM, Kobeissi A, Vitali L, et al. “Programming optimal atrioventricular delay in dual chamber pacing using peak endocardial acceleration: comparison with a standard echocardiographic procedure,” Pacing Clin Electrophysiol 2003; 26:210-213

Figueroa ML, Peters JI. “Congestive heart failure: diagnosis, pathophysiology, therapy, and implications for respiratory care,” Respir Care 2006; 51:403-412

R.L. Gaw, B.H. Cornish, and B.J. Thomas, “The electrical impedance of blood flowing through rigid tubes: a theoretical investigation,” IEEE Trans. Biomed. Eng., vol. 55, pp. 721-727, Feb. 2008.

Gold MR, Yu Y, Singh JP, et al. “Effect of interventricular electrical delay on atrioventricular optimization for cardiac resynchronization therapy,” Circ Arrhythm Electrophysiol 2018 (August); 11:1-9

Goldhaber JI, Hamilton MA. “Role of inotropic agents in the treatment of heart failure,” Circulation 2010; 121:1655-1660

Hasan A, Abraham WT, Quinn-Tate L, et al. “Optimization of cardiac resynchronization devices using acoustic cardiography: a comparison with echocardiography,” CHF 2006; 12:25-31

Heinroth KM, Elster M, Nuding S, et al. “Impedance cardiography: a useful and reliable tool in optimization of cardiac resynchronization devices,” Europace 2007; 9:744-750

Houthuizen P, Bracke FL. “Atrioventricular and interventricular delay optimization in cardiac resynchronization therapy: physiologic principles and overview of available methods,” Heart Fail Rev 2011; 16:263-276

Inamdar AA, Inamdar AC. “Heart failure: diagnosis, management and utilization,”  J Clin Med 2016; 5: 7-28

Katz SD. “Pathophysiology of chronic systolic heart failure: a review from the periphery,” Ann Am Thorac Soc 2018; 15:S38-S41

Khan FZ, Virdee MS, Hutchinson J, et al. “Cardiac resynchronization therapy using noninvasive cardiac output measurement,” Pacing Clin Electrophysiol 2011; 34:1527-1536

A.J. Lee, J.H. Cohn, and J.S. Ranasinghe, “Cardiac output assessed by invasive and minimally invasive techniques,” Anesthesiol. Res. Pract., vol. 2011, pp. 1-15, ID 475151, Jul. 2011.

Lim SH, Lip GY, Sanderson JE. “Ventricular optimization of biventricular pacing: a systematic review,” Europace 2008; 10:901-906

Lorne E, Mahjoub Y, Diouf M, et al. “Accuracy of impedance cardiography for evaluating trends in cardiac output: a comparison with oesophageal Doppler,” Br J Anaesth 2014; 113:596-602

McKinley LM, Bernstein DP, Bravo R. “Optic function monitoring process and apparatus,” Patent no.:  US  8,862,217 B2. Date of patent: 14 Oct 2014.

Melzer C, Borges AC, Knebel F, et al. “Echocardiographic AV-interval optimization in patients with reduced left ventricular function,” Cardiovasc Ultrasound 2004; 2:30

Nazario LR, Silva PM, Pocinho RM, et al. “Good agreement between echocardiography and impedance cardiography in the assessment of left ventricular performance in hypertensive patients,” Clin Exp Hypertens 2018; 40:461-467

Normand C, Linde C, Singh J, et al. “Indications for cardiac resynchronization: a comparison of the major international guidelines,” JACC Heart Fail 2018; 6:308-316

Ovsyshcher I, Zimlichman R, Katz A, et al. “Measurements of cardiac output by impedance cardiography in pacemaker patients at rest: effects of various atrioventricular delays,” J Am Coll Cardiol 1993; 21:761-767

Owen JS, Khatib S, Morin DP. “Cardiac resynchronization therapy,” The Ochsner Journal 2009; 9:248-256

Osypka M. “Method and apparatus for automatic determination of hemodynamically optimal cardiac pacing parameter values,” US Patent No. US 8,219,195 B2. Date of Patent: Jul 10, 2012

C.M. Otto, “Textbook of Clinical Echocardiography,” 4th ed, Philadelphia, PA: Saunders Elsevier, 2009, pp. 1-23.

Parmley WW. “Pathophysiology of congestive heart failure,” Am J Cardiol 1985; 56:7A-11pp

P.J. Peyton, and S.W. Chong, “Minimally invasive measurement of cardiac output during surgery and critical care: a meta-analysis of accuracy and precision,” Anesthesiology, vol. 113, pp. 1220-1235, Nov. 2010.

E. Raaijmakers, T.J. Faes, P.W. Kunst, J. Bakker, J.H. Rommes, H.G. Goovaerts, and R.M. Heethaar, “The influence of extravascular lung water on cardiac output measurements using thoracic impedance cardiography,” Physiol. Meas., vol. 19, pp. 491-499, Feb. 1995.

Santangeli P, Di Biase L, Pelargonio G, et al. “Cardiac resynchronization therapy in patients with mild heart failure: a systematic review and meta-analysis,”  J Interv Card Electrophysiol 2011; 32:125-135

Sawhney NS, Waggoner AD, Garhwal S, et al. “Randomized prospective trial of atrioventricular delay programming for cardiac resynchronization therapy,” Heart Rhythm 2004; 1:562-567

Strickberger SA, Conti J, Daoud EG, et al. “Patient Selection for cardiac resynchronization therapy. Circulation,” 2005; 111:2146-2150

Turcott RG, Witteles RM, Wang PJ, et al. “Measurement precision in the optimization of cardiac resynchronization therapy,” Circ Heart Fail. 2010; 3:395-404

Turley AJ, Raja SG, Salhiyyah K, et al. “Does cardiac resynchronization therapy improve survival and quality of life in patients with end-stage heart failure?” Interactive CardioVascular and Thoracic Surgery. 2008; 7:1141-1147

Urbanek B, Chudzik M, Klimczak A, et al. “Whether noninvasive optimization of AV and VV delays improves the response to cardiac resynchronization therapy,” Cardiology J 2013; 4:411-417

Urbanek B, Kaczmarek K, Klinczak A, et al. “Potential benefit of optimizing atrioventricular and interventricular delays in patients with cardiac resynchronization therapy,” Indian J Med Res 2017; 146:71-77

Vijayvergiya R, Gupta A. “Comparison of echocardiography and device based algorithm for atrio-ventricular delay optimization in heart block patients,” World J Cardiol 2015; 26:801-807

Waggoner AD, de las Fuentes L, Davila-Roman VG. “Doppler echocardiographic methods for optimization of the atrioventricular delay during cardiac resynchronization therapy,” Echocardiography 2008; 25:1047-1055

Wang JJ, Wang PW, Liu CP, et al. “Evaluation of changes in cardiac output from the electrical impedance waveform in the forearm,” Physiol Meas 2007; 28:989-999

Wang L., “Cardiac resynchronization therapy in congestive heart failure - The state of the art and future perspectives,” Exp Clin Cardiol 2003; 7:212-215

Wang L., and R. Patterson, “Multiple sources of the impedance cardiogram based on 3-D finite difference human thorax models,” IEEE Trans. Biomed. Eng., vol. 42, pp. 141-148. Feb. 1995.

Whinnett ZI, Davies JE, Wilson K, et al., “Determination of optimal atrioventricular delay for cardiac resynchronization using acute non-invasive blood pressure,”  Europace 2006; 8:358-366