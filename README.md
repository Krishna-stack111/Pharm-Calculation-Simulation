 #PharmCalc | Pharmaceutical Calculations Simulator

🔗 **[Try the live app →](https://krishna-stack111.github.io/Pharm-Calculation-Simulation/)**

An interactive web app for pharmacy students, educators and formulation scientists. Every result is shown with its **equation and the numbers used**, so each answer can be checked at a glance, not just trusted.

No install, no sign-up, no backend. Open the link and start calculating.

---

## About the Project

Pharmaceutical calculations are a core skill in pharmacy education and in formulation work, yet most calculators only return a number. When a student gets a different answer from the textbook, there is no way to see where the working diverged.

PharmCalc is built around a different idea: **the working is part of the answer.** Each calculation displays:

1. The formula used
2. The inputs substituted into it
3. The final result with units

This makes it useful as a learning aid, a quick-check tool in the lab, and a way for educators to demonstrate how concentration units relate to each other.

### Who it is for

| User | How it helps |
| --- | --- |
| Pharmacy students (D.Pharm / B.Pharm) | Verify homework and exam practice, and see the method behind each answer |
| Educators | Demonstrate unit conversions live in class |
| Formulation scientists and lab staff | Quick stock-dilution and concentration checks at the bench |
| Chemistry and chemical engineering students | Cross-check solution preparation calculations |

---

## Features

- **Molarity, molality, normality** from mass, molecular weight, volume and solvent mass
- **Percentage concentrations**: % w/v, % w/w and % v/v
- **Conversions** between % w/v, % w/w, molarity, molality and normality
- **Stock strength and dilution**: molarity of a concentrated stock (e.g. an acid sold as % w/w) and the volume to measure for a target solution (C₁V₁ = C₂V₂)
- **Mass, volume and density** solver
- **Real-time results** that update as you type
- **Equation shown with every result**
- **Responsive design**, works on mobile, with light and dark mode

---

## Core Equations Used

| Quantity | Equation |
| --- | --- |
| Molarity (M) | moles of solute ÷ volume of solution (L) |
| Molality (m) | moles of solute ÷ mass of solvent (kg) |
| Normality (N) | gram equivalents ÷ volume of solution (L) |
| % w/v | (mass of solute in g ÷ volume of solution in mL) × 100 |
| % w/w | (mass of solute ÷ mass of solution) × 100 |
| % v/v | (volume of solute ÷ volume of solution) × 100 |
| Density | mass ÷ volume |
| Dilution | C₁V₁ = C₂V₂ |
| Molarity of a stock from % w/w | (% w/w × density × 10) ÷ molecular weight |

---

## Worked Example

**Problem:** Prepare 500 mL of 0.1 M HCl from concentrated HCl (37 % w/w, density 1.18 g/mL, MW 36.46 g/mol).

1. Stock molarity = (37 × 1.18 × 10) ÷ 36.46 ≈ **11.98 M**
2. Volume of stock needed: V₁ = (C₂V₂) ÷ C₁ = (0.1 × 500) ÷ 11.98 ≈ **4.17 mL**
3. Measure 4.17 mL of stock and make up to 500 mL with water (add acid to water).

PharmCalc performs these steps and shows each equation as it goes.

---

## Skills Demonstrated

**Domain knowledge**
- Pharmaceutical calculations and solution chemistry
- Concentration units and their interconversion
- Stock preparation and dilution
- Pharmacy and chemical engineering fundamentals applied to a real tool

**Software and design**
- Front-end web development (HTML, CSS, JavaScript)
- Translating scientific formulas into correct, testable code
- Responsive, mobile-first interface design with light and dark themes
- User-centred design: showing the working, not only the answer
- Deployment on GitHub Pages

---

## Run It

**Online:** open the [live app](https://krishna-stack111.github.io/Pharm-Calculation-Simulation/).

**Locally:**

```bash
git clone https://github.com/Krishna-stack111/Pharm-Calculation-Simulation.git
cd Pharm-Calculation-Simulation
# open index.html in any modern browser
```

---

## Roadmap

- [ ] Osmolarity and isotonicity (sodium chloride equivalents)
- [ ] Alligation (mixing of strengths)
- [ ] Dose calculations by body weight and body surface area
- [ ] Reconstitution of powders and displacement values
- [ ] Parts per million / billion and ratio strengths (1 in 1000)
- [ ] Copy and print the working for lab notebooks
- [ ] Unit tests for every calculation

---

## Disclaimer

PharmCalc is an educational and checking tool. It is not a substitute for professional judgement. Always verify critical calculations independently before preparing or dispensing any medicine.

---

## Author

**Krishna Shivaji Malode (K2)**
B.Tech Chemical Engineering, K.K. Wagh Institute of Engineering Education and Research, Nashik. Diploma in Pharmacy.

[GitHub](https://github.com/Krishna-stack111)

## Contributing

Suggestions and bug reports are welcome. Open an [issue](https://github.com/Krishna-stack111/Pharm-Calculation-Simulation/issues) describing the calculation or fix.
