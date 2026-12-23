# EMT 5203 – 2D Stress & Strain Rosette Analyzer

A browser-based interactive application for two-dimensional stress analysis and strain rosette analysis. The application runs in a modern browser and requires no separate installation or external library.

## Access the application
1. Open the working application link provided.
2. Select **2D Stress Analysis** or **Strain Rosette**.
3. Enter the required values and press **Calculate** to view the numerical results and diagrams.
4. Open the **Validation** section to review the reference test cases.

## Project materials
The public GitHub repository contains:
- `index.html` – the complete application, including its HTML, CSS, and JavaScript.
- `README.md` – project overview, equations, conventions, assumptions, and validation information.

The working application link opens the deployed application directly in a browser. The GitHub repository link provides access to the source code and project documentation.

## Equations and conventions

### 2D stress transformation
For θ measured counter-clockwise from +x to the outward normal of the plane:
- σn = (σx+σy)/2 + (σx−σy)/2 cos(2θ) + τxy sin(2θ)
- τnt = −(σx−σy)/2 sin(2θ) + τxy cos(2θ)
- σ1,2 = σavg ± R, where R = sqrt[((σx−σy)/2)^2 + τxy^2]
- θp = 0.5 atan2(2τxy, σx−σy); σ2 direction = θp+90°.
- Maximum in-plane shear magnitude = R.

Positive τxy acts on the +x face in the +y direction. Angles are reported in degrees; principal directions are modulo 180°.

### Strain rosettes
Gauge equation: εα = εx cos²α + εy sin²α + (γxy/2) sin(2α).
- Rectangular (0°,45°,90°): εx=εA, εy=εC, γxy=2εB−εA−εC.
- Delta (0°,60°,120°): εx=εA, εy=(2εB+2εC−εA)/3, γxy=2(εB−εC)/sqrt(3).
- ε1,2 = εavg ± sqrt[((εx−εy)/2)^2+(γxy/2)^2]
- θp = 0.5 atan2(γxy, εx−εy).

### Plane-stress isotropic elasticity
E is entered in GPa and converted to MPa:
- σx = E/(1−ν²)(εx+νεy)
- σy = E/(1−ν²)(εy+νεx)
- τxy = Gγxy, G=E/[2(1+ν)].

Strain inputs and outputs are microstrain (με), converted to dimensionless strain before stress calculation.

## Validation reference cases
1. **Stress A – uniaxial tension:** σx=100 MPa, σy=0, τxy=0. Expected σ1=100 MPa, σ2=0 MPa, θp=0° and τmax=50 MPa.
2. **Stress B – pure shear:** σx=0, σy=0, τxy=50 MPa. Expected σ1=50 MPa, σ2=−50 MPa, σavg=0 MPa and τmax=50 MPa. Principal direction is 45° (modulo 90°).
3. **Rectangular rosette:** εA=500 με, εB=200 με, εC=−100 με. Expected εx=500 με, εy=−100 με, γxy=0 με; principal strains are 500 and −100 με.
4. **Delta rosette:** εA=400 με, εB=250 με, εC=100 με. Expected εx=400 με, εy=100 με, γxy=100sqrt(3)≈173.205 με, ε1≈423.205 με and ε2≈76.795 με.

The validation section displays the four test cases and their reference results. Compare the application outputs with these values; differences should be checked for rounding, units, or calculation errors.

## Assumptions and limitations
- Homogeneous, isotropic, linearly elastic material and small strain.
- Plane stress for conversion from strain to stress.
- Three gauges are bonded in one plane and are oriented at the stated ideal angles.
- This is an educational calculator, not a certified design tool. Check units, sign convention, and calculations before using results in engineering design.
