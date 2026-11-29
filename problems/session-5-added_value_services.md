# Exercises: Added-value services

## Applying orbit and clock corrections

For the correction conventions shown in the session slides, at $t-t_0=20\ \mathrm{s}$, take the satellite-frame-to-ECEF rotation
$\mathbf{E}$ to be the identity. The broadcast position at $t$ is
$(20\,000\,000,\ 14\,000\,000,\ 21\,000\,000)\ \mathrm{m}$. The orbit
correction at $t_0$ is $(0.60,-0.40,0.20)\ \mathrm{m}$ and its rate is
$(0.01,0.02,-0.005)\ \mathrm{m/s}$. The broadcast clock is
$10\ \mu\mathrm{s}$, with coefficients $\delta C_0=1.5\ \mathrm{m}$,
$\delta C_1=0.02\ \mathrm{m/s}$ and $\delta C_2=0.001\ \mathrm{m/s^2}$.

1. Calculate the propagated orbit correction and corrected ECEF position.
2. Calculate the clock correction in metres and the corrected clock in
   microseconds.

$$
\pagebreak
$$

### Answer

1. The propagated correction is
   $(0.60,-0.40,0.20)+20(0.01,0.02,-0.005)=(0.80,0.00,0.10)\ \mathrm{m}$.
   The corrected position is
   $(19\,999\,999.20,\ 14\,000\,000.00,\ 20\,999\,999.90)\ \mathrm{m}$.
2. $\delta C=1.5+0.02(20)+0.001(20)^2=2.3\ \mathrm{m}$.
   The clock offset is $2.3/c=7.67\times10^{-9}\ \mathrm{s}=
   0.00767\ \mu\mathrm{s}$, so the corrected clock is
   $9.99233\ \mu\mathrm{s}$.

$$
\pagebreak
$$

## Interpolating an atmospheric correction

A regional provider estimates residual zenith delays relative to a background
model at two reference stations $40\ \mathrm{km}$ apart. At one epoch, the
residuals are $0.12\ \mathrm{m}$ and $0.20\ \mathrm{m}$. For this simplified
example, assume the residual varies linearly between the stations and use a
slant mapping factor of 2.0.

1. Calculate the zenith and slant residual delays for a user $10\ \mathrm{km}$
   from the first station.


$$
\pagebreak
$$

### Answer

1. The user is one quarter of the way between stations. The zenith residual is
   $0.12+0.25(0.20-0.12)=0.14\ \mathrm{m}$; the slant residual is
   $2(0.14)=0.28\ \mathrm{m}$.


$$
\pagebreak
$$


## Integrity protection level and alert limit

An airborne application uses a vertical alert limit of $40\ \mathrm{m}$. For a
simple calculation, it allocates a nominal error multiplier $K_{\rm nom}=5.0$
and a fault-mode multiplier $K_{\rm fault}=4.5$. The nominal vertical standard
deviation is $5\ \mathrm{m}$. A monitored fault has a maximum bias of
$8\ \mathrm{m}$ and standard deviation $6\ \mathrm{m}$.

1. Calculate $V_{\rm nom}$, $V_{\rm fault}$ and the vertical protection level
   (VPL). Is the service available under the rule $VPL\le VAL$?
2. A change in geometry increases the nominal standard deviation to
   $8\ \mathrm{m}$, with the fault terms unchanged. Recalculate VPL and the
   difference $VPL-VAL$.

$$
\pagebreak
$$

### Answer

1. $V_{\rm nom}=5(5)=25\ \mathrm{m}$. $V_{\rm fault}=8+4.5(6)=35\ \mathrm{m}$.
   Thus $VPL=35\ \mathrm{m}$, which is below $VAL=40\ \mathrm{m}$; the service
   is available under this simplified rule.
2. The new nominal bound is $5(8)=40\ \mathrm{m}$. The fault bound remains
   $35\ \mathrm{m}$, so $VPL=40\ \mathrm{m}$ and $VPL-VAL=0\ \mathrm{m}$.
   The service remains available under the stated inclusive rule.


$$
\pagebreak
$$

## A-GPS Assistance Time Accuracy

Assisted GPS (A-GPS) provides the receiver with satellite navigation data and an estimate of the current time. This allows the receiver to compute the satellite positions without having to decode the complete navigation message.

However, if the assistance time is inaccurate, the satellite positions computed by the receiver will also be inaccurate. Since satellites move continuously along their orbits, even a small time error can introduce a significant satellite position error.

Consider the following scenario:

- Satellite velocity along track: $V_{SV} = 3860\ \text{m/s}$.
- Earth's radius: $R_E = 6370\ \text{km}$.
- Distance from the satellite to Earth's centre: $R_{SV} = 26560\ \text{km}$.
- Maximum acceptable pseudorange error: $\delta R < 10\ \text{m}$.

Assume a satellite at the user's horizon (zero elevation angle) and consider the worst-case projection of the satellite's along-track displacement onto the receiver-satellite line of sight.

**Questions**

1. How much is the satellite position error along track for a time error $\Delta T$?
2. Using the satellite-Earth-receiver geometry, derive the relationship between the satellite displacement and its projection onto the receiver-satellite line of sight.
3. Show that the resulting pseudorange error can be approximated by:

   $$
   \delta R \approx V_{SV}\Delta T
   \frac{R_E}{R_{SV}}
   $$

4. Determine the maximum allowable assistance time error $\Delta T$ to ensure that the pseudorange error remains below 10 m.
5. Explain the implications of this result for A-GPS assistance data delivery.

Note: Exercise extracted from Ex. 13-4 of Misra, P. and Enge, P. (2009). *Global Positioning System: Signals, Measurements, and Performance*. 2nd edition. Ganga-Jamuna Press.

$$
\pagebreak
$$

### Answer

#### 1. Satellite position error

If the assistance time has an error $\Delta T$, assuming constant satellite velocity over this short time interval, the along-track displacement is:

$$
\Delta s \approx V_{SV}\Delta T
$$

#### 2. Geometrical projection

Note that only the component of this displacement projected onto the receiver-satellite line of sight contributes to the pseudorange error.

Consider the satellite at the horizon. The line connecting the receiver to the satellite is tangent to the Earth.

Let:

- $O$: Earth's centre.
- $G$: Ground receiver.
- $S$: Satellite.

The triangle $OGS$ is right-angled at $G$, with:

$$
OG=R_E,\qquad OS=R_{SV}
$$

From the triangle geometry, the angle $\alpha$ between the inward radial direction and the satellite-to-receiver line of sight satisfies:

$$
\sin\alpha=\frac{R_E}{R_{SV}}
$$

For a circular orbit, the satellite velocity is perpendicular to its radial direction. In the worst-case along-track orientation, its projection onto the line of sight is therefore:

$$
V_{\mathrm{LOS}}=V_{SV}\sin\alpha
$$

Thus:

$$
V_{\mathrm{LOS}}=
V_{SV}\frac{R_E}{R_{SV}}
$$

#### 3. Pseudorange error

The pseudorange error is approximately the line-of-sight component of the satellite position error:

$$
\delta R\approx V_{\mathrm{LOS}}\Delta T
$$

Substituting the previous expression:

$$
\boxed{
\delta R\approx V_{SV}\Delta T
\frac{R_E}{R_{SV}}
}
$$

#### 4. Required time accuracy

The requirement is:

$$
\delta R<10\ \text{m}
$$

Therefore:

$$
V_{SV}\Delta T\frac{R_E}{R_{SV}}<10
$$

Solving for the maximum time error:

$$
\Delta T<
\frac{10R_{SV}}{V_{SV}R_E}
$$

Substituting the numerical values (using consistent units):

$$
\Delta T<
\frac{10\times 26\,560\,000}
{3860\times 6\,370\,000}
$$

The result is:

$$
\boxed{\Delta T<0.0108\ \text{s}\approx10.8\ \text{ms}}
$$

#### 5. Interpretation

The A-GPS assistance time must be accurate to approximately 11 ms or better to keep the pseudorange error below 10 m under the assumed worst-case geometry.

This illustrates why A-GPS assistance data must be sufficiently fresh: satellite motion translates time uncertainty into satellite position uncertainty, which ultimately affects the receiver's positioning solution.
