**Electroporation in Infection Control**

Pulse Parameters, Mechanisms, and Clinical Applications of Reversible and Irreversible Electroporation

ARCH Med PFA Project  |  Research Summary  |  May 2026

*Updated to incorporate: Novickij et al. 2018 (Molecules) • Golberg et al. 2015 (J Burn Care Res) • Rubin et al. 2019 (Adv Wound Care)*

# **1\. Overview of Electroporation**

Electroporation is a biophysical phenomenon in which externally applied pulsed electric fields (PEF) create transient or permanent nanoscale pores in cell membranes by elevating the transmembrane potential above a critical threshold. At its core, all electroporation exploits the same principle: when the induced transmembrane voltage (V\_tm) exceeds approximately 0.5–1.0 V, the lipid bilayer destabilizes and pores form. Whether those pores reseal — and whether the cell survives — depends entirely on the pulse parameters delivered.

Two fundamentally different therapeutic regimes exist, defined by whether the pore formation is reversible or permanent:

| Type | Reversible EP (RE / Electropermeabilization) | Irreversible EP (IRE / PFA) |
| :---- | :---- | :---- |
| **Cell Fate** | Cell survives — pores reseal within seconds to minutes | Cell dies — permanent membrane disruption |
| **Primary Use** | Drug/gene delivery enhancement, antibiotic potentiation, biofilm sensitization | Tissue ablation (tumors, arrhythmia), direct bacterial killing |
| **Key Advantage** | Preserves cell viability for host tissue; enables co-delivery strategies | Non-thermal, non-selective cell death; preserves extracellular matrix (confirmed in vivo, Golberg 2015\) |

The transmembrane voltage induced by an external field is approximated by: V\_tm ≈ 1.5 × E × r × f(θ), where E is the applied field strength, r is the cell radius, and f(θ) is a geometric factor. Because bacteria are roughly 10–100× smaller than mammalian cells, they require proportionally higher fields to achieve the same degree of electroporation — a fundamental challenge for using either modality against bacterial targets in vivo.

# **2\. Pulse Parameters: Reversible vs. Irreversible Electroporation**

The distinction between reversible and irreversible electroporation is not a binary switch — it is a continuum governed by a combination of interdependent pulse parameters. Increasing any one parameter (field strength, pulse duration, pulse number) shifts the outcome toward irreversible cell death. Understanding each parameter individually, and how they interact, is essential for designing protocols that achieve the desired biological effect.

| Parameter | Reversible EP (RE) | Irreversible EP (IRE/PFA) | Clinical Relevance |
| :---- | :---- | :---- | :---- |
| **Electric Field Strength** | 200–600 V/cm | 1,000–3,000 V/cm | Lower RE fields spare host tissue; IRE fields must exceed lethal threshold for all targets |
| **Pulse Duration** | 10 µs – 10 ms(microsecond to millisecond) | 50–100 µs(microseconds) | Ranked \#1 most important parameter (Rubin 2019 Taguchi analysis); longer pulses deposit more energy; Ec \= 962.15 – 9.55(tp) – 1.89(N) \+ 0.77(I) |
| **Number of Pulses** | 1–10 pulses(few pulses sufficient for transient permeabilization) | 80–100 pulses(high pulse count ensures complete cell kill) | Ranked \#2 (Rubin 2019); 80 pulses → 5.53 log10 A. baumannii kill in vivo (Golberg 2015); higher count raises cumulative energy |
| **Pulse Repetition Rate** | 1–10 Hz(low frequency allows membrane recovery between pulses) | Up to 5,000 Hz(with cardiac sync); ELF-PEF: 0.2–2 Hz | Pulse interval ranked \#3 (minimal independent impact, Rubin 2019); cardiac synchronization required for IRE \>1 Hz |
| **Waveform** | Monopolar square wave, sinusoidal, or bipolar | Monopolar or bipolar square wave; H-FIRE uses high-frequency bipolar bursts | H-FIRE eliminates muscle contractions; bipolar reduces electrolytic effects |
| **Electrode Geometry** | Plate electrodes, needle arrays, non-invasive surface pads | Parallel needle arrays (1–2 cm spacing), CT/US-guided probes; surface: 2 mm gap at 1,000 V → 500 V/mm (Golberg 2015\) | RE allows non-invasive delivery; IRE requires precise percutaneous placement |
| **Membrane Resealing Time** | Seconds to minutes (reversible) | Permanent — no resealing | Determines the therapeutic window for co-delivered antibiotics in RE |
| **Anesthesia Required** | Often not required for surface RE | General anesthesia \+ neuromuscular blockade required | Significant procedural burden for IRE limits use in critically ill patients |
| **Thermal Effects** | Minimal (non-thermal at low field) | Minimal if properly parameterized; high pulse counts can cause heating | Both maintain non-thermal advantage when parameters are optimized |

## **2.1  Electric Field Strength**

Field strength is the most important single determinant of outcome. The critical threshold for mammalian cell electroporation is approximately 200–400 V/cm; irreversible cell death occurs above \~600–1,000 V/cm depending on cell type and pulse duration. For bacteria, the lethal threshold is substantially higher — typically 1,000–3,000 V/cm for gram-positive organisms and even higher for gram-negative species with their protective outer membrane. This size-dependent threshold disparity is the central biophysical obstacle to using electroporation for bacterial killing in host tissue.

For reversible EP applications targeting bacteria, protocols typically operate between 200–600 V/cm — sufficient to transiently permeabilize bacterial membranes or to disrupt the biofilm EPS matrix and open a vulnerability window, without necessarily achieving lethal pore formation in every cell. Rubin et al. (2019) established critical electric field (Ec) values of 308.8 V/mm for P. aeruginosa and 378.4 V/mm for S. epidermidis under optimized conditions — and demonstrated these thresholds can be reduced by approximately 50% when combined with sublethal antibiotics (hurdle technology).

## **2.2  Pulse Duration**

Pulse duration and field strength together determine the total energy deposited and the degree of membrane disruption. Shorter pulses (nanoseconds) target the plasma membrane and intracellular organelles at high field strengths with minimal thermal deposition. Microsecond pulses are the clinical standard for both RE and IRE, offering a balance between efficacy and safety. Millisecond pulses deliver substantial energy and are generally avoided in IRE to limit heating.

Critically, Rubin et al. (2019) used a Taguchi L9 orthogonal array to rank parameter importance and found pulse duration to be the \#1 most influential parameter for bacterial inactivation — more important than pulse number or interval. Their regression model, Ec \= 962.15 – 9.55(tp) – 1.89(N) \+ 0.77(I) (adjusted R² \= 0.868), quantifies the independent contribution of each variable and provides a practical tool for protocol design.

**Nanosecond pulses (nsPEF):** 1–1,000 ns range; very high peak field strengths (10–100 kV/cm); transiently permeabilize both plasma and intracellular membranes. Used in MRSA \+ antibiotic synergy studies (Novickij 2018: 100 µs × 8 pulses at 5–20 kV/cm).

**Microsecond pulses:** 10–500 µs; standard clinical range for both RE and IRE. Golberg 2015 used 70 µs pulses in the first in vivo wound disinfection study. Rubin 2019 tested 40/50/60 µs and found 60 µs optimal.

**Extremely low-frequency (ELF) pulses:** 0.2–2 Hz sinusoidal or pulsed; very low energy; mechanism thought to involve disruption of bioelectric signaling in biofilms and ion flux modulation. Klebsiella resonance frequency (0.8 Hz) work falls here.

## **2.3  Pulse Number and Repetition Rate**

Pulse number determines cumulative membrane stress and is ranked the \#2 most important parameter by Rubin et al. (2019). For reversible EP, a small number of pulses (1–10) is often sufficient to permeabilize membranes transiently. IRE protocols for infection require significantly more — Golberg et al. (2015) demonstrated a clear dose-response: 40 pulses achieved 2.04 ± 0.29 log10 reduction in MDR A. baumannii in vivo, while 80 pulses achieved 5.53 ± 0.30 log10 — nearly double the kill in log scale. Higher pulse numbers at high field strengths accumulate thermal energy and risk converting a non-thermal procedure into a thermal one.

Repetition rate affects both procedure speed and safety. Pulse interval was ranked \#3 (least important independent variable) by Rubin et al., with minimal difference across the 350–450 ms range tested. For the IDPEF (Intermittently Delivered PEF) protocol proposed by Golberg et al. for clinical wound management, treatment sessions are timed to bacterial generation cycles (\~20 minutes for A. baumannii) to prevent regrowth between treatments.

## **2.4  Waveform and H-FIRE**

Conventional IRE uses monopolar square wave pulses. These induce strong electroporation but also stimulate nerve and muscle, requiring general anesthesia with full paralysis. High-frequency IRE (H-FIRE) uses bipolar bursts of microsecond pulses at carrier frequencies typically above 500 kHz. At these frequencies, transmembrane charging time is too short for neuromuscular excitation, but the cumulative energy per burst remains sufficient for irreversible electroporation. H-FIRE significantly reduces procedural complexity and may improve safety in high-risk patients. For reversible EP, sinusoidal waveforms at very low frequencies (the ELF range) represent a distinct approach that may work through ion flux modulation rather than classical pore formation.

## **2.5  Parameter Optimization: Taguchi Analysis (Rubin et al., 2019\)**

Rubin et al. applied Taguchi L9 orthogonal array design — an efficient method for testing multiple parameters simultaneously — to rank PEF parameters for wound-relevant pathogens. This is the only published systematic parameter optimization study for PEF in infection control, and its findings should guide ARCH Med protocol development:

| Finding | P. aeruginosa | S. epidermidis | Implication |
| :---- | :---- | :---- | :---- |
| **Baseline Ec (optimal conditions: 200 pulses, 60 µs, 350 ms)** | 308.8 ± 28.3 V/mm | 378.4 ± 12.9 V/mm | P. aeruginosa more susceptible than S. epidermidis; rod shape creates unequal transmembrane potential |
| **Ec with antibiotic combination (highest dose)** | 155.6 V/mm (50% reduction) | Smaller reduction — drug saturation/membrane damage competing | Hurdle effect: antibiotics allow \~50% lower field delivery; simplifies device design |
| **Parameter rank (Taguchi L9)** | Pulse duration \#1 \> Pulse number \#2 \> Interval \#3 | Same ranking as P. aeruginosa | Pulse interval has minimal independent impact within tested range (350–450 ms) |
| **Linear regression model** | Ec \= 962.15 – 9.55(tp) – 1.89(N) \+ 0.77(I); R²=0.868 | Same model applies | Practical tool: increasing tp and N both lower required field threshold; I has marginal effect |

The practical implication of the hurdle effect finding is substantial: if a clinical device can reliably deliver standard antibiotics to the wound surface simultaneously with PEF, the required field strength for bacterial inactivation can be cut in half. This directly reduces device voltage requirements, electrode complexity, and the risk of collateral tissue damage.

# **3\. Electroporation for Infection Control: Mechanisms and Evidence**

The application of electroporation to infection control is an emerging research area with distinct mechanistic rationales for reversible and irreversible modalities. Neither has reached clinical use for infection treatment, but the preclinical evidence base is growing, particularly for reversible EP combined with antibiotics against biofilm-forming organisms.

## **3.1  How Reversible EP Could Treat Infections**

Reversible EP does not kill bacteria directly at clinically safe field strengths. Instead, it exploits transient membrane permeabilization to achieve effects that would not otherwise be possible:

* **Antibiotic potentiation:** RE temporarily opens pores in bacterial membranes, allowing antibiotics that are normally excluded — particularly large hydrophilic molecules, or drugs targeted by efflux pumps — to enter the cell at lethal concentrations. This is particularly relevant for MRSA, where efflux pumps actively expel doxycycline and aminoglycosides. Novickij et al. (2018) demonstrated a 1,000-fold reduction in required doxycycline concentration for clinical MRSA using PEF sensitization.

* **Biofilm EPS disruption:** The extracellular polymeric substance (EPS) matrix is predominantly negatively charged and physically excludes most antibiotics. Electric fields interact with the charged EPS, transiently disrupting its structural integrity and opening a 'vulnerability window' during which antibiotics penetrate to the bacteria within the biofilm.

* **Resonance frequency targeting:** At extremely low frequencies matching the natural bioelectric oscillation frequency of dividing bacteria, PEF may disrupt cell division signals and membrane potential in a frequency-specific manner — achieving selectivity that is not possible with higher-frequency waveforms.

* **Membrane potential disruption:** Ion flux changes induced by sub-lethal electric fields can alter proton motive force and interfere with active efflux pump function, essentially disabling a key resistance mechanism without killing host cells.

The critical timing constraint for the RE \+ antibiotic approach is the vulnerability window. Research on S. aureus biofilms showed that the window of enhanced susceptibility to vancomycin opens during electric field application and closes within 6–12 minutes of field cessation. Antibiotic delivery must be simultaneous or within this window to achieve efficacy.

### **3.1.1  Antibiotic-Specific Sensitization in Clinical MRSA (Novickij et al., 2018\)**

Novickij et al. studied a clinical MRSA isolate (NCRBTL3104, obtained from a septic patient) using PEF at 5–20 kV/cm (spanning both reversible and irreversible ranges) combined with five antibiotics representing different resistance mechanisms. Results reveal a critical and clinically actionable pattern: the type of antibiotic resistance mechanism determines whether PEF provides additive benefit.

| Antibiotic | Resistance Type | PEF Sensitization | Clinical Implication |
| :---- | :---- | :---- | :---- |
| **Doxycycline** | Efflux pump overexpression (30S ribosome target) | DRAMATIC — 1,000-fold MIC reduction | Most pronounced effect; clinically significant at lowest PEF dose; RE range sufficient |
| **Gentamicin** | Aminoglycoside acetyltransferases \+ efflux (30S target) | Complete inactivation; additive at ALL fields (5–20 kV/cm) | Effective in both reversible AND irreversible range; combination achieves sterilization |
| **Ciprofloxacin** | DNA gyrase mutation \+ efflux pumps | \>30% improvement from 5 kV/cm (reversible threshold) | Early membrane permeabilization sufficient; suitable for low-field clinical devices |
| **Sulfamethoxazole** | Dihydropteroate synthase mutation; permeability reduction | Additive at 20 kV/cm | Requires higher field (near IRE threshold); partial benefit only |
| **Vancomycin (VRSA)** | D-Ala-D-Ala binding site mutation (VanA/B ligases) | NO additive effect — PEF provides no benefit | Extracellular resistance mechanism; NOT overcome by PEF; exclude VRSA patients from PEF combination protocols |

This resistance-mechanism stratification is the most important clinical implication of the Novickij 2018 data. Patient selection for PEF-antibiotic combination therapy should screen for efflux pump-mediated resistance (amenable to PEF) versus glycopeptide binding-site mutations (not amenable). Molecular resistance profiling (PCR for VanA/B genes, efflux pump overexpression assays) would be required components of any clinical protocol.

## **3.2  How Irreversible EP Could Treat Infections**

IRE targets bacteria through direct, permanent membrane disruption. Unlike antibiotics, it does not depend on specific bacterial structures and therefore theoretically overcomes all antibiotic resistance mechanisms. The rationale for IRE in infection is:

* **Direct bacterial kill:** Sufficient field strength permanently disrupts the lipid bilayer regardless of antibiotic resistance genotype. ESKAPE pathogens and pan-resistant organisms are theoretically equally susceptible.

* **Biofilm physical disruption:** High-field IRE can physically fragment the biofilm EPS matrix, both killing embedded bacteria and exposing residual organisms to immune effectors or follow-on antibiotic therapy.

* **Avascular tissue penetration:** IRE does not depend on drug delivery via blood flow, making it theoretically applicable to avascular wound beds and necrotic infected tissue where antibiotic penetration is negligible.

### **3.2.1  In Vivo Burn Wound Disinfection (Golberg et al., 2015 — 2014 Lindberg Award)**

Golberg et al. published the first in vivo evidence for PEF-mediated wound disinfection in a murine model of third-degree burn infection (Journal of Burn Care & Research, 2015). This study — awarded the 2014 Lindberg Award in burn research — established key proof-of-concept parameters for surface wound application and introduced the IDPEF protocol concept.

* **Model: C57BL/6 mice, third-degree burns infected with MDR Acinetobacter baumannii — a WHO Priority 1 critical pathogen responsible for life-threatening burn infections with 30–50% mortality in pan-resistant strains**

* **PEF parameters: 500 V/mm field strength (1,000 V / 2 mm electrode gap), 70 µs pulse duration, 1 Hz repetition rate**

* **Dose-response results:**

  * 40 pulses → 2.04 ± 0.29 log10 CFU reduction immediately

  * 80 pulses → 5.53 ± 0.30 log10 CFU reduction immediately (from \~10^6 to \~3 CFU — approaching sterilization)

  * 80 pulses → 4.91 ± 0.71 log10 reduction at 3-hour follow-up (bactericidal, not bacteriostatic)

* **Total energy delivered: \~36 J — within the range of clinically practical wound care devices**

* **Tissue preservation: EPS matrix structure and microvasculature maintained at these parameters — critical for wound healing**

* **Bacterial survival follows Weibull/Fermi distributions, consistent with multi-target electroporation theory — supports predictive dosimetry modeling**

* **IDPEF concept: Intermittently Delivered PEF timed to bacterial generation cycles (\~20 min for A. baumannii) proposed to prevent regrowth between treatment sessions — essential for clinical wound management**

* **Combination therapy advocated: Authors propose PEF \+ systemic antibiotics as synergistic clinical strategy**

The significance of this study extends beyond the kill numbers. The demonstration that MDR A. baumannii — an organism for which no effective antibiotics remain in many clinical scenarios — can be reduced by 5.5 log10 with a non-antibiotic physical modality represents a potential breakthrough. The tissue-preservation finding eliminates the concern that PEF would damage the wound bed required for healing.

## **3.3  Key Research Findings**

The following table synthesizes the current evidence base. The three most recently incorporated studies (★) are highlighted in teal:

| Study / Year | Pathogen | Method | Key Result | Limitation / Note |
| :---- | :---- | :---- | :---- | :---- |
| **Mohamed et al., 2024(Appl. Microbiol. Biotechnol.)** | Klebsiella pneumoniae biofilm | ELF-PEF at resonance frequency (0.8 Hz, 60 min) | 96.5% growth inhibition; biofilm reduction 36–47%; broad antibiotic sensitization | In vitro only; optimal frequency varies by strain |
| **Sci. Reports, 2025** | Staphylococcus aureus mature biofilm | Low-intensity sinusoidal RE \+ vancomycin (simultaneous) | \~3-log10 reduction in culturable cells within 6-min vulnerability window | Window closes in 12 min; effect absent at 60-min delay |
| **Choudhury et al., 2024(Microbiol. Spectrum)** | MRSA biofilm (planktonic \+ biofilm) | Nanosecond PEF (nsPEF) \+ doxycycline or vancomycin | Modest 0.5–0.6 log10 additional kill; membrane permeabilization confirmed | Gains modest; MRSA biofilm remains highly resistant overall |
| **Stratford et al., 2015(PMC4729586)** | Multidrug-resistant Pseudomonas aeruginosa biofilm | High-voltage microsecond PEF alone (no antibiotic) | 4.8-log10 reduction (near-complete eradication of MDR biofilm) | High field required (IRE-range); tissue damage risk in vivo |
| **Zizek et al., 2019(PMC6855282)** | P. aeruginosa \+ S. epidermidis | PEF \+ tobramycin or rifampicin (300-ns pulses) | Synergistic inactivation; gram-positive and gram-negative killed | In vitro; planktonic cells, not mature biofilm |
| **Muratori et al., 2018(PMC6162327)** | Pseudomonas aeruginosa wound infection | Non-invasive nanosecond EP \+ acetic acid 1% (murine model) | Near-complete in vivo eradication of surface wound infection | Surface wound only; murine model; acetic acid adjuvant required |
| **Sung & Hwang, 2024(Frontiers Microbiol.)** | E. coli (antibiotic-resistant) | Electroporation (microsecond pulses, varying field) | Demonstrated field-dependent bacterial inactivation; synergy with sub-inhibitory antibiotics | Planktonic cells; gram-negative outer membrane reduces efficacy |
| **Bhardwaj et al., 2021(Foods, PMC8003612)** | S. aureus \+ P. putida | PEF treatment then recovery in nutrient medium | Sublethally injured cells resuscitated and regrew in rich medium | Critical safety concern: re-growth risk if treatment is incomplete |
| **★ Novickij et al., 2018(Molecules 23:1799)** | MRSA clinical isolate (NCRBTL3104 — septic patient) | PEF 5–20 kV/cm; 100 µs × 8 pulses; 1 kHz; 5 antibiotics tested | Doxycycline: 1,000-fold MIC reduction; Gentamicin: complete inactivation at ALL field strengths; Ciprofloxacin: \>30% at 5 kV/cm; Vancomycin (VRSA): NO additive effect | Efflux-based resistance overcome; glycopeptide (D-Ala-D-Ala) resistance NOT overcome by PEF — critical patient selection implication |
| **★ Golberg et al., 2015(J Burn Care Res 36:7–13; 2014 Lindberg Award)** | MDR Acinetobacter baumannii (ESKAPE, gram-negative) | 500 V/mm; 70 µs; 1 Hz; 80 pulses; \~36 J; C57BL/6 murine 3rd-degree burn model — FIRST IN VIVO STUDY | 5.53 ± 0.30 log10 immediately; 4.91 ± 0.71 log10 at 3h follow-up; EPS matrix \+ microvasculature preserved; IDPEF protocol proposed | Single strain; single time point (3h); small animal model; surface wound only; no antibiotic combination tested |
| **★ Rubin et al., 2019(Adv Wound Care 8:462)** | P. aeruginosa PAO1 \+ S. epidermidis RP62A | Taguchi L9 orthogonal design; pulse duration 40/50/60 µs; interval 350–450 ms; pulse number 100–200; PEF ± antibiotics | Parameter rank: pulse duration \> pulse number \> interval; Ec(P. aeruginosa) \= 308.8 V/mm; Ec \+ antibiotics → 155.6 V/mm (50% reduction); linear model R²=0.868 | In vitro planktonic; P. aeruginosa more susceptible than S. epidermidis (rod morphology); antibiotic hurdle effect less pronounced in S. epidermidis |

# **4\. Comparative Analysis: RE vs. IRE for Infection**

| Feature | Reversible EP (RE) | Irreversible EP (IRE / PFA) |
| :---- | :---- | :---- |
| **Primary mechanism** | Transient membrane permeabilization → enhances antibiotic/agent uptake into bacteria | Permanent membrane disruption → direct bacterial cell death |
| **Host tissue impact** | Spares host cells at low field strengths; non-destructive | Non-selective: destroys host cells alongside bacteria; preserves collagen scaffolds (confirmed in vivo, Golberg 2015\) |
| **Antibiotic synergy** | Central therapeutic strategy; enables drug entry past membrane barriers. Critical: efflux-based resistance overcome; glycopeptide (VRSA) resistance NOT overcome (Novickij 2018\) | Not primary mechanism; can theoretically potentiate residual antibiotic activity |
| **Biofilm applicability** | Opens vulnerability window in EPS; requires simultaneous antibiotic delivery | Physically disrupts biofilm matrix; direct kill without antibiotic dependence |
| **Voltage requirement** | Lower (200–600 V/cm; Rubin 2019: Ec 308.8 V/mm for P. aeruginosa, reducible to 155.6 V/mm with antibiotics) | High (1,000–3,000 V/cm); 500 V/mm effective in vivo (Golberg 2015\) — requires specialized hardware |
| **Speed of effect** | Slower; requires antibiotic diffusion and uptake after permeabilization | Faster; cell death begins with pulse delivery |
| **Best clinical niche** | Surface wounds, surgically irrigated cavities, implant infections, MRSA sensitization with aminoglycosides/fluoroquinolones | MDR wound infections (A. baumannii, pan-resistant); burn wound bioburden; no antibiotics available |
| **Clinical evidence** | Small animal models, in vitro; no human trials | Golberg 2015: first in vivo burn wound data (5.53 log10 kill MDR A. baumannii); extensive oncology data |
| **Selectivity for bacteria** | None — but lower fields reduce host cell damage; parameter optimization (Rubin 2019\) allows threshold tuning | None — destroys all cells in field equally; tissue architecture preserved at optimized parameters |
| **Key limitation** | 6-minute window; sub-lethal injury → re-growth risk; VRSA unresponsive to PEF combination (Novickij 2018\) | Bacteria require 10–100× higher fields than mammalian cells; pus environment defeats field; IDPEF required for regrowth prevention |

# **5\. Critical Barriers to Clinical Translation**

The following barriers apply specifically to infection treatment contexts and represent the most significant obstacles that must be overcome before either modality could enter clinical trials:

## **5.1  The Bacterial Size Problem (Applies to Both Modalities)**

Bacteria are 1–5 µm in diameter versus 10–100 µm for mammalian cells. Since induced transmembrane voltage scales with cell radius, bacteria require 10–100× higher field strengths than host cells to achieve the same degree of electroporation. This means any field strong enough to kill bacteria outright will also destroy surrounding host tissue — removing the non-selective nature that is a core claimed advantage of electroporation. This fundamental biophysical constraint cannot be engineered around without achieving frequency- or targeting-based selectivity.

Rubin et al. (2019) demonstrate one partial solution: the differential in cell morphology between rod-shaped gram-negative bacteria (P. aeruginosa) and spherical gram-positive cocci (S. epidermidis) creates different transmembrane potential distributions — rods are more susceptible (lower Ec) than cocci under identical conditions, allowing some degree of species selectivity with field parameter optimization.

## **5.2  The Abscess Microenvironment (Primarily IRE)**

Abscess fluid is a high-conductivity ionic medium. High ionic strength causes the electric field to be shunted through dissolved ions rather than across bacterial membranes, dramatically reducing transmembrane voltage at the bacterial level. The energy instead dissipates as resistive heating — generating the thermal effects that IRE is specifically designed to avoid. This problem is most severe in large, liquid-filled cavities and is compounded by the heterogeneous composition of abscess tissue.

## **5.3  Sub-lethal Injury and Bacterial Recovery**

If the delivered field is insufficient to kill all bacteria — which is highly probable given the heterogeneous field distribution in infected tissue — sublethally injured bacteria activate stress response programs. Published studies have demonstrated complete resuscitation and regrowth of S. aureus and P. putida following PEF treatment in nutrient-rich media. An abscess cavity is exactly such a nutrient-rich environment. This creates a scenario where treatment selects for the most resilient organisms in the population while eliminating competitors. The IDPEF protocol (Golberg 2015\) directly addresses this concern by scheduling re-treatments before bacteria can regrow to pre-treatment levels.

## **5.4  The Narrow Vulnerability Window (RE)**

The 6-minute vulnerability window identified in S. aureus biofilm studies demands precise temporal coordination between electric field delivery and antibiotic administration. For RE to be clinically useful in deep tissue infections, a delivery system capable of both electroporation and local antibiotic infusion simultaneously would be required. No such device has been developed or tested in humans.

## **5.5  Resistance Mechanism Specificity (RE \+ Antibiotics)**

Novickij et al. (2018) demonstrated that PEF-antibiotic combination therapy is NOT universally effective. The type of antibiotic resistance mechanism determines whether PEF provides additive benefit. Critically, VRSA (vancomycin-resistant S. aureus) showed NO improvement with PEF because the VanA/B resistance mechanism operates extracellularly (D-Ala-D-Ala binding site alteration), independent of intracellular drug accumulation or efflux pump activity. This means that as MRSA strains increasingly acquire glycopeptide resistance, the utility of PEF \+ vancomycin combinations will erode — making resistance surveillance a prerequisite for any clinical protocol.

## **5.6  Immune System Collateral Damage**

Abscesses contain neutrophils, macrophages, and other immune effectors that are actively containing the infection. Electroporation at fields sufficient to kill bacteria will also destroy these cells, removing the host's local immune containment. This could allow residual bacteria to disseminate beyond the abscess capsule, converting a contained infection into septicemia.

## **5.7  Absence of Clinical Evidence**

There are no published clinical trials, no approved clinical protocols, and no regulatory pathway for either RE or IRE as treatments for infection in any tissue type. All existing data comes from in vitro experiments or small animal models. The translational gap between bacterial kill in a cuvette and effective infection treatment in a living patient is substantial and has not been bridged by any published human data.

# **6\. Most Promising Near-Term Applications**

Given the barriers outlined above, the most realistic near-term clinical niches are:

## **6.1  Burn Wound Infections — MDR Pathogens (Highest Priority, IRE)**

Supported by: Golberg et al. (2015) — first in vivo evidence; 2014 Lindberg Award

Burn wounds represent the best-evidenced near-term application of PEF for infection. Electrode access is direct (surface applicators), the tissue is already disrupted (reducing the normal barrier to field delivery), and the patient population faces MDR pathogens for which no antibiotic alternatives exist. Key evidence:

* **5.53 log10 reduction of MDR A. baumannii in third-degree murine burns at 500 V/mm, 70 µs, 80 pulses (\~36 J)**

* **Bacterial kill effect maintained at 3 hours (4.91 log10) — confirms bactericidal, not bacteriostatic, mechanism**

* **Tissue architecture (EPS matrix, microvasculature) preserved at applied parameters — essential for wound healing**

* **IDPEF protocol: Periodic re-treatment timed to bacterial generation cycles to prevent regrowth**

* **Target pathogens: MDR A. baumannii and MRSA — both dominant burn unit organisms with limited antibiotic options**

* **Proposed device concept: PEF delivery system integrated into wound dressing with conforming electrode array; automated IDPEF scheduling**

## **6.2  Chronic Wound Biofilm Infections (RE \+ Antibiotics)**

Supported by: Novickij 2018 (MRSA sensitization); Rubin 2019 (P. aeruginosa/S. epidermidis parameter data); S. aureus vulnerability window research

Chronic wounds with surface or near-surface biofilms represent the best-matched scenario for reversible EP. Electrode access is direct (non-invasive surface pads), the vulnerability window can be exploited with topical antibiotic delivery, and tissue conductivity is relatively predictable. Priority antibiotic pairings based on resistance mechanism data:

* **MRSA \+ doxycycline or gentamicin:** Novickij 2018 shows 1,000-fold MIC reduction (doxycycline) and complete inactivation (gentamicin) — both driven by efflux pump bypass. Optimal for MRSA with tetracycline/aminoglycoside resistance profiles.

* **P. aeruginosa \+ antibiotics \+ PEF:** Rubin 2019 hurdle data: Ec reducible from 308.8 → 155.6 V/mm with antibiotic addition. P. aeruginosa more susceptible than S. epidermidis. Target: tobramycin or fluoroquinolone combinations.

* **Avoid vancomycin-based combinations:** Novickij 2018 confirms NO PEF benefit against VRSA. Reserve vancomycin for MRSA strains without glycopeptide resistance, where RE may open the vulnerability window for enhanced penetration.

## **6.3  Irrigated Abscess Cavities After Source Control**

After percutaneous or surgical drainage of a large abscess, the residual cavity wall harbors biofilm-embedded bacteria that antibiotics cannot reach. Delivering RE through a catheter placed in the drained cavity — with simultaneous antibiotic irrigation — exploits the vulnerability window in a controlled liquid environment. This avoids many of the high-conductivity problems since the cavity is no longer filled with pus. IRE of residual biofilm on the abscess wall could follow as an adjunct to mechanical debridement.

## **6.4  Antibiotic-Resistant Implant Infections (RE)**

Biofilm on prosthetic joints, vascular grafts, and orthopedic hardware is a devastating clinical problem where current management requires implant removal. After surgical debridement and irrigation, an RE protocol delivering electric fields through the implant-tissue interface combined with local antibiotic infusion during the vulnerability window could potentially sterilize the implant surface. Rubin 2019 parameter data (Ec \= 308.8 V/mm for P. aeruginosa, reducible to 155.6 V/mm with antibiotics) provides a practical design target for implant-adjacent field delivery devices.

# **7\. Key References**

| \# | Reference | Relevance |
| :---- | :---- | :---- |
| **1** | Mohamed DH et al. Pulsed electric field at resonance frequency combat Klebsiella pneumonia biofilms. Appl Microbiol Biotechnol. 2024;108:505. | Resonance frequency ELF-PEF; 96.5% Klebsiella inhibition; antibiotic sensitization |
| **2** | Scientific Reports. Electric fields unlock a transient vulnerability window for vancomycin-based treatment of staphylococcal biofilms. 2025\. | Defines 6-minute vulnerability window; 3-log10 S. aureus biofilm kill with vancomycin |
| **3** | Choudhury A et al. Nanosecond pulsed electric fields increase antibiotic susceptibility in MRSA. Microbiol Spectrum. 2024\. | nsPEF \+ doxycycline/vancomycin synergy in MRSA biofilm |
| **4** | Stratford JP et al. Eradication of multidrug-resistant Pseudomonas biofilm with pulsed electric fields. PMC4729586. 2015\. | 4.8-log10 MDR Pseudomonas biofilm eradication; IRE-range fields required |
| **5** | Zizek M et al. Selective inactivation of P. aeruginosa and S. epidermidis with PEF and antibiotics. PMC6855282. 2019\. | Synergistic PEF \+ tobramycin/rifampicin; gram-positive and negative |
| **6** | Muratori C et al. Non-invasive nanosecond EP for biocontrol of surface infections: in vivo study. PMC6162327. 2018\. | Near-complete in vivo eradication of Pseudomonas wound infection |
| **7** | Bhardwaj A et al. Resuscitation of PEF-treated S. aureus and P. putida in nutrient medium. PMC8003612. 2021\. | Sub-lethal PEF → bacterial recovery and regrowth; critical safety concern |
| **8** | Rosenzweig ZB & Thompson GL. Potential applications for sublethal PEF exposures on plant cells and bacteria. Bioe. 2023\. | Review of sub-lethal PEF applications and stress response mechanisms |
| **9** | Campana LG et al. Electrochemotherapy (ECT) and IRE — advanced techniques for treating deep-seated tumors. PMC4565117. 2015\. | IRE deep tissue delivery; electrode placement challenges; conductivity modeling |
| **10** | Neumann E et al. Gene transfer into mouse lyoma cells by electroporation. EMBO J. 1982\. | Foundational electroporation paper; established reversible permeabilization concept |
| **11 ★** | Novickij V, Švedienė J, Paškevičius A, et al. Induction of Different Sensitization Patterns of MRSA to Antibiotics Using Electroporation. Molecules. 2018;23(7):1799. doi:10.3390/molecules23071799. | MRSA clinical isolate sensitization: doxycycline 1,000-fold MIC reduction; gentamicin complete inactivation; vancomycin (VRSA) no effect; efflux vs. glycopeptide resistance distinction |
| **12 ★** | Golberg A, Broelsch GF, Vecchio D, et al. Pulsed Electric Fields for Burn Wound Disinfection in a Murine Model. J Burn Care Res. 2015;36(1):7–13. doi:10.1097/BCR.0000000000000157. | First in vivo PEF infection study (2014 Lindberg Award); 5.53 log10 MDR A. baumannii kill; tissue preservation; IDPEF concept; 500 V/mm / 70 µs / 80 pulses |
| **13 ★** | Rubin AE, Tal G, Golberg A. Selective Inactivation of Pseudomonas aeruginosa and Staphylococcus epidermidis with Pulsed Electric Fields and Antibiotics. Adv Wound Care. 2019;8(10):462–473. doi:10.1089/wound.2018.0819. | Taguchi parameter optimization; pulse duration \#1 most important; Ec \= 962.15 – 9.55(tp) – 1.89(N) \+ 0.77(I); hurdle effect reduces P. aeruginosa Ec by 50% with antibiotics |

*ARCH Med PFA Project — Internal Research Document. For research and investigational use only. Not for clinical application.*