# Universal Formulas & Distributions in Nature

A collection of the most prevalent mathematical patterns found in the universe and nature. These formulas are simplified for 2D plotting ($y = f(x)$), accepting one main variable ($x$) and optionally one static parameter.

## 1. Normal Distribution (Gaussian)
**"The Bell Curve"**

*   **Context:** Found in natural variations where many small, independent factors contribute to a result. Examples include IQ scores, human height, measurement errors, and blood pressure.
*   **Formula:**
    $$y = e^{-\frac{x^2}{2s^2}}$$
*   **Variables:**
    *   $x$: Deviation from the average (mean).
    *   $s$ (static): Standard deviation (controls the width of the bell).

## 2. Power Law (Pareto Distribution)
**"The Long Tail" / "Fractal Geometry"**

*   **Context:** Describes systems where a small number of items account for a large proportion of the impact. Examples include leaf venation structures, city populations (Zipf's Law), wealth distribution, earthquake magnitudes, and moon craters.
*   **Formula:**
    $$y = x^{-k}$$
*   **Variables:**
    *   $x$: Rank or size.
    *   $k$ (static): Scaling exponent (typically between 1 and 3).

## 3. Exponential Decay
**"The Natural Decline"**

*   **Context:** Describes processes that reduce at a rate proportional to their current value. Examples include radioactive decay, atmospheric pressure at altitude, capacitor discharge, and Newton's law of cooling.
*   **Formula:**
    $$y = e^{-kx}$$
*   **Variables:**
    *   $x$: Time or distance.
    *   $k$ (static): Decay constant (rate of decline).

## 4. Logistic Growth (Sigmoid)
**"The S-Curve"**

*   **Context:** Describes growth that accelerates initially but slows down as it approaches a limit (carrying capacity). Examples include population growth in a finite environment, spread of rumors/viruses, and enzyme kinetics.
*   **Formula:**
    $$y = \frac{1}{1 + e^{-kx}}$$
*   **Variables:**
    *   $x$: Time.
    *   $k$ (static): Steepness of the curve (growth rate).

## 5. Inverse Square Law
**"Field Intensity"**

*   **Context:** Fundamental physics law describing how radiation or forces spread out from a point source. Examples include gravity, electrostatic force, light intensity, and sound intensity.
*   **Formula:**
    $$y = \frac{1}{x^2}$$
*   **Variables:**
    *   $x$: Distance from the source.
    *   *(No static variable required, though a source strength constant $C$ can be added as a multiplier).*

## 6. Surface-to-Volume Scaling
**"The Boundary Bottleneck"**

*   **Context:** Anything that exchanges with its surroundings across its boundary — heat, nutrients, waste, signal — is limited by a surface that grows more slowly than the volume it serves. Examples include animal heat loss, the maximum size of a cell, cooking time by thickness rather than weight, chip cooling, and reactor scaling. It is why nothing large can be a smooth sphere and stay alive.
*   **Formula:**
    $$y = x^{\frac{D-1}{D}}$$
*   **Variables:**
    *   $x$: Volume, or mass at constant density.
    *   $D$ (static): Number of spatial dimensions. $D=3$ gives the familiar $2/3$; $D=2$ gives $1/2$.
*   **Why:** Volume grows as length$^D$ while boundary grows as length$^{D-1}$, so the ratio is fixed by geometry alone. It therefore binds any entity of any composition anywhere — this is arithmetic, not biology.

## 7. Allometric Scaling
**"Quarter Powers"**

*   **Context:** Body mass alone predicts most physiological rates and proportions across life, from bacteria to whales. Doubling an animal's mass raises its energy use by about 68%, not 100% — bigger organisms are cheaper to run per unit of mass. Because the exponent is rarely 1, quantities that seem to scale with size (drug dose, food, heat, waste) do not. Assuming linearity here is a classic and sometimes fatal error.
*   **Formula:**
    $$y = x^{k}$$
*   **Variables:**
    *   $x$: Body mass.
    *   $k$ (static): Allometric exponent, usually a small multiple of $1/4$ — or of $1/(D+1)$ in $D$ dimensions.
*   **Why the quarters:** A supply network that must reach every part of a $D$-dimensional body while ending in terminal units of fixed size (a capillary is the same width in a mouse and a whale) predicts throughput $\propto M^{D/(D+1)}$, giving $3/4$ in three dimensions. Note the degeneracy: $D/(D+1) \equiv ((D+1)-1)/(D+1)$, so a network exponent in $D$ dimensions equals the surface exponent in $D+1$. A measured $2/3$ is therefore consistent with both a boundary-limited 3D body and a 2D network; an exponent never identifies an architecture on its own.

| Quantity vs body mass | Predicted | Measured | Status |
| --- | --- | --- | --- |
| Metabolic rate | 3/4 | 0.67–0.75 | Disputed; nearer 2/3 below 10 kg, 3/4 above |
| Heart rate, breathing rate | −1/4 | −0.25, −0.26 | Holds |
| Circulation time | 1/4 | 0.25 | Holds |
| Cardiac output | 3/4 | 0.74 | Holds |
| Aorta radius | 3/8 | 0.36 | Holds |
| Lung area | 11/12 | 0.95 | Holds |
| Capillary density | −1/12 | −0.095 | Holds |
| Blood volume, stroke volume | 1 | 1.00, 1.03 | Near-trivial (mass proportionality) |
| Brain mass | 3/4 | 0.57–0.75 | Method-dependent; ~0.57 once shared ancestry is controlled |
| Lifespan | 1/4 | 0.15–0.20 | **Fails.** 1/4 is theory, not measurement |
| Lifetime heartbeats | 0 | ≈ −0.07 | Loose; ~10x spread across mammals |

*   **Scope:** The geometry is universal; the exponent depends on contested premises about how mass relates to network volume; the constants (a mammal's ~10⁹ heartbeats, the capillary width, the warm-blooded offset) are Earth chemistry and would differ elsewhere. The same power law fits collectives: city infrastructure scales sublinearly (roads 0.83, cables 0.87, fuel stations 0.77 — sharing) while output scales superlinearly (wages 1.12, GDP 1.13–1.26, patents 1.27 — interaction).

## 8. Reciprocal Coupling
**"The Fixed Allowance"**

*   **Context:** When a rate and a duration are inversely coupled, their product is a budget that no longer depends on size. Small mammals live fast and briefly, large ones slowly and long, and both spend roughly the same ~10⁹ heartbeats and ~3,200 somatic mutations per cell. The same shape governs any wear-limited system: cycles to failure, charge cycles, read-write endurance.
*   **Formula:**
    $$y = \frac{c}{x}$$
*   **Variables:**
    *   $x$: Rate of the process (events per unit time).
    *   $c$ (static): Total budget consumed over the lifetime.
*   **Why:** This is an identity, not a prediction. If lifespan is *defined* as the time to accumulate a fixed amount of damage at a rate proportional to throughput, then rate x lifespan is constant automatically — for any exponent, in any number of dimensions. All the content sits in the coupling assumption (death at a fixed cumulative dose), none in the algebra. Its value is as a testable claim: measured across mammals the mutation budget is tight (±32%) while the heartbeat budget is loose (±77%), which says damage, not mechanical wear, is the quantity actually being spent.

## Perfect Form: Measurable, and Felt as Beautiful by Entities

Each formula below states an optimum. An entity is perfect on that measure when its distance to the optimum is zero; the optimum may be a middle value rather than a maximum. Perceiving entities feel such perfection as beauty. The formulas depend on geometry, physics and perception only, not on one planet, star or species.

## 9. Perfect Packing (Golden Angle)
**"The Sunflower Packing"**

*   **Context:** An organism that adds each new unit (seed, leaf, scale, spine) at a fixed turn from the last one packs the units most evenly, without radial gaps, when that turn is the golden angle. It is the irrational turn that is hardest to approximate by a fraction, so no two units line up. Examples include sunflower and daisy heads, pine cones, cacti and leaf arrangements.
*   **Formula (Vogel 1979):**
    $$\theta = x \cdot \frac{360^\circ}{\varphi^2} \approx x \cdot 137.508^\circ, \qquad r = c\sqrt{x}, \qquad \varphi = \frac{1+\sqrt{5}}{2}$$
*   **Variables:**
    *   $x$: Index of the unit.
    *   $c$ (static): Spacing scale; $r \propto \sqrt{x}$ keeps the area per unit constant.
*   **Optimum:** Divergence angle $137.508^\circ$; perfect when the angle between successive units differs from it by zero.
*   **Applies to:** Any growing system that adds units around a centre, and any even placement of many points on a disc or surface: in rendering and generation, scattering pores, scales, spots, follicles or bristles evenly without a visible grid or clumps.
*   **Sources:** [MathWorld: Vogel spiral](https://mathworld.wolfram.com/VogelSpiral.html); [Prusinkiewicz & Lindenmayer, Algorithmic Beauty of Plants ch. 4](https://www.algorithmicbotany.org/papers/abop/abop-ch4.pdf).

## 10. Perfect Prototype (Category Average)
**"The Best Example of Its Kind"**

*   **Context:** Within any category, the members closest to the category's average are judged the most attractive: faces, dogs, birds, fish, wristwatches and automobiles all show it, and the more average a member, the more familiar and attractive it is rated. An average built from more examples is rated higher. The mechanism is processing fluency: a prototype is recognised fastest, and easy processing feels pleasant.
*   **Formula:** distance of an entity from its category prototype (Mahalanobis distance over its measured features), and the distance of a composite of $n$ averaged examples from the prototype
    $$y = \sqrt{(\vec x - \vec\mu)^{\mathsf T}\, \Sigma^{-1}\, (\vec x - \vec\mu)}, \qquad y_n = \frac{s}{\sqrt{n}}$$
*   **Variables:**
    *   $\vec x$: Feature vector of the entity (landmark distances, angles, proportions).
    *   $\vec\mu$ (static): Mean of the category (the prototype); $\Sigma$: covariance of its members; $s$: spread of one feature.
*   **Optimum:** $y = 0$, the category mean.
*   **Applies to:** Any category of living or made things judged by a perceiver that learns categories: organisms, objects, vehicles, buildings, characters. In generation it fixes the starting shape: the mean of many real examples of the same kind.
*   **Sources:** [Langlois & Roggman 1990](https://digitalcommons.usu.edu/fchd_facpub/237); [Halberstadt & Rhodes 2000](https://www.psychologicalscience.org/journals/psychological-science/1467-9280.00257/); [Winkielman, Halberstadt, Fazendeiro & Catty 2006](https://pages.ucsd.edu/~pwinkiel/winkielman-halberstadt-fazendeiro-catty_Prototypes-PS-2006.pdf).

## 11. Perfect Symmetry (Natural Axis)
**"The Mirror and the Wheel"**

*   **Context:** Symmetry is the strongest single predictor of beauty ratings for novel graphic patterns, and it is one of the figural properties that raise processing fluency. Each kind has its own natural symmetry: bilateral (one mirror plane) for most mobile organisms, vehicles and buildings; radial $n$-fold for sessile or floating organisms, wheels and domes.
*   **Formula:** symmetry error, the mean distance between each point and the transformed image of its partner, relative to the entity's size
    $$y = \frac{1}{N L} \sum_{i=1}^{N} \left\lVert \vec v_i - T\!\left(\vec v_{\pi(i)}\right) \right\rVert$$
*   **Variables:**
    *   $\vec v_i$: Points of the shape; $\pi(i)$: the partner point (mirror twin, or the next point round the axis).
    *   $T$ (static): Mirror through the symmetry plane (bilateral), or rotation by $360^\circ/n$ about the axis (radial).
    *   $L$: Size of the entity, so $y$ is scale-free. Blending a shape with its transformed copy, $\tfrac12(\vec v + T\vec v)$, sets $y$ to zero.
*   **Optimum:** $y = 0$ about the kind's natural axis.
*   **Applies to:** Shapes of organisms, objects, buildings, characters and graphic patterns.
*   **Sources:** [Jacobsen & Höfel 2002](https://home.uni-leipzig.de/biocog/archived-20210701/index.php@page=abstract&signature=jacobsen_t2002perceptmotskills95_755.html); [Reber, Schwarz & Winkielman 2004](https://pages.ucsd.edu/~pwinkielman/reber-schwarz-winkielman-beauty-PSPR-2004.pdf).

## 12. Perfect Contour (Continuous Curvature)
**"No Sharp Corners"**

*   **Context:** Objects with curved contours are liked more than the same objects with sharp angles. Part of the reason is threat assessment: a sharp point or edge is a shape that can injure the perceiver, and sharp-cornered versions of everyday objects raise activity in the brain's threat-detection centre (the amygdala) compared with their rounded twins, which is why rounded corners make tools and interfaces feel safe. Curves are also pleasant in their own right, apart from threat or complexity. A sharp corner is a point where the curvature of the outline jumps to infinity.
*   **Formula:** curvature of a contour $(x(t), y(t))$, sharpness as the entity's size over its smallest radius of curvature, and the curvature-variation energy along the arc length $s$
    $$\kappa = \frac{|x' y'' - y' x''|}{\left(x'^2 + y'^2\right)^{3/2}}, \qquad \sigma = \frac{L}{r_{\min}} = L\,\kappa_{\max}, \qquad E = \int \left(\frac{d\kappa}{ds}\right)^{2} ds$$
*   **Variables:**
    *   $x(t), y(t)$: Points of the outline; primes are derivatives along $t$.
    *   $\kappa$: Curvature ($1/\text{radius}$); a corner has $\kappa \to \infty$, a rounded corner of radius $r$ has $\kappa = 1/r$.
    *   $\sigma$: Sharpness; $L$ is the entity's size and $r_{\min}$ its smallest radius of curvature, so a point or knife edge has $\sigma \to \infty$.
    *   $E$: Curvature-variation energy.
*   **Optimum:** $\sigma$ low (no point that could injure, $\kappa$ finite everywhere) and $E$ at its minimum for the shape's required extent, so the curvature changes gradually.
*   **Applies to:** Outlines and silhouettes of organisms, objects, furniture, buildings, vehicles, characters, logos and interface shapes. In generation: round every corner to a finite radius, then smooth the outline by minimising $E$.
*   **Sources:** [Bar & Neta 2006](https://pubmed.ncbi.nlm.nih.gov/16913943/); [Bar & Neta 2007](https://www.nmr.mgh.harvard.edu/publications/journal_articles/882); [Bertamini et al. 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4975689).

## 13. Perfect Detail (Fractal Dimension)
**"Natural Complexity"**

*   **Context:** Many natural patterns repeat their structure at every scale: clouds, coastlines, branching growth, river networks, mountain ridges. Their complexity is measured by the fractal dimension $D$, between 1 (a smooth line) and 2 (a filled plane). Natural-type (statistical) fractal patterns are preferred at moderately low dimensions; clouds and waves sit near $D = 1.3$.
*   **Formula (box counting):**
    $$D = \lim_{x \to 0} \frac{\log N(x)}{\log(1/x)}$$
*   **Variables:**
    *   $x$: Side of the grid boxes laid over the pattern.
    *   $N(x)$: Number of boxes that contain part of the pattern; $D$ is the slope of $\log N$ against $\log(1/x)$.
*   **Optimum:** $D$ = 1.3–1.5, a middle value; perfect when $D$ lies inside that band.
*   **Applies to:** Natural-type patterns and textures: branching growth, terrain, clouds, bark, stone, liquid surfaces, and ornament or fills drawn in their style. In generation it sets how much detail a pattern carries.
*   **Sources:** [Spehar, Clifford, Newell & Taylor 2003](https://dblp.uni-trier.de/rec/journals/cg/SpeharCNT03.html); [Street et al. 2016](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2016.00213/full).

## 14. Perfect Visibility (Figure-Ground Contrast)
**"Easy to See"**

*   **Context:** A figure that stands out clearly from its background is processed more fluently and is liked more; the same holds for clarity and for repeated exposure. It is the same fluency mechanism as Sections 10 and 11.
*   **Formula (Michelson contrast):**
    $$y = \frac{L_{\max} - L_{\min}}{L_{\max} + L_{\min}}$$
*   **Variables:**
    *   $L_{\max}, L_{\min}$: Luminance of the brighter and the darker of figure and background, in the perceiver's visible band.
*   **Optimum:** High contrast between the figure and its background.
*   **Applies to:** Any entity seen against a background: characters in a scene, products, logos, signs, icons and interface elements.
*   **Sources:** [Reber, Schwarz & Winkielman 2004](https://pages.ucsd.edu/~pwinkielman/reber-schwarz-winkielman-beauty-PSPR-2004.pdf).

## 15. Perfect Covering (Protection and Health Signal)
**"The Balanced Skin"**

*   **Context:** The outer covering of an organism (skin, cuticle, scales, plumage, bark) stands between its genetic material and the radiation of its star. Protective pigment absorbs the damaging part of the spectrum, but some of the same radiation is needed for a body process, so the pigment density settles where both demands are met: on Earth, human skin darkens with ultraviolet intensity as a compromise between protecting folate and allowing vitamin D synthesis. The covering also displays condition: an even, undamaged surface, the colour of the circulating fluid showing through, and diet-derived pigment are read as health; uneven tone alone adds about a decade to perceived human age, and converted dietary pigment in plumage tracks individual quality.
*   **Formula:** light passing a pigment layer (Beer–Lambert), the damaging and the useful dose it lets through, and the defect fraction of the surface
    $$T(\lambda) = 10^{-\varepsilon(\lambda)\, c\, d}, \qquad D(c) = \int S(\lambda)\, A_d(\lambda)\, T(\lambda)\, d\lambda, \qquad U(c) = \int S(\lambda)\, A_u(\lambda)\, T(\lambda)\, d\lambda, \qquad f = \frac{A_{\text{defect}}}{A_{\text{total}}}$$
*   **Variables:**
    *   $S(\lambda)$: Spectrum of the local star at the surface; $\varepsilon(\lambda)$: absorption of the protective pigment; $c$: its concentration; $d$: layer thickness.
    *   $A_d(\lambda)$: Action spectrum of damage to the genetic material; $A_u(\lambda)$: action spectrum of the process that needs the radiation.
    *   $f$: Fraction of the visible surface with defects (spots, lesions, uneven patches).
*   **Optimum:** Pigment $c$ inside the window $[c_{\min}, c_{\max}]$ where $D(c_{\min}) = D_{\text{tolerable}}$ and $U(c_{\max}) = U_{\text{needed}}$, so denser under a stronger star; $f = 0$; circulating-fluid colour and dietary pigment at the level a healthy, well-fed member of the population shows.
*   **Applies to:** The covering of any organism under any star; in generation, choosing covering colour from the star's spectrum, keeping it even, and showing health through it.
*   **Sources:** [Jablonski & Chaplin 2000](https://pubmed.ncbi.nlm.nih.gov/10896812/); [Jablonski & Chaplin 2010](https://pmc.ncbi.nlm.nih.gov/articles/pmid/20445093); [Matts et al. 2007](https://psych.uni-goettingen.de/de/biopers/publications_department/mattsetal2007); [Stephen et al. 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2780675); [Weaver et al. 2018, plumage](https://link.springer.com/10.1038/s41467-017-02649-z).

## Applying the Formulas: Generating a Perfect Entity

1.  **Entity kind.** Name the category (a species, a tree, a chair, an office building, a character) and collect many real examples of it.
2.  **Prototype** (Section 10). Measure the same features on every example and take their mean as the starting shape.
3.  **Axis** (Section 11). Choose the kind's natural symmetry (bilateral or radial $n$-fold) and blend the shape with its transformed copy until the symmetry error is zero.
4.  **Line smoothing** (Section 12). Round every corner to a finite radius and smooth each outline by minimising curvature variation; give natural-type textures a fractal dimension of 1.3–1.5 (Section 13), scatter small surface units by the golden angle (Section 9), and keep the figure in clear contrast with its background (Section 14).
5.  **Covering** (Section 15). Set the protective pigment inside the window for the local star, keep the defect fraction at zero, and show circulating-fluid and dietary colour at their healthy level.
6.  **Variation.** Draw each feature from a Gaussian around the prototype (Section 1), with $s$ = 0.5–1.0 of the category's SD and correlated features together, so every entity is unique and stays inside its kind's range; keep each new entity at least about 1 SD (Mahalanobis distance) from the others.
