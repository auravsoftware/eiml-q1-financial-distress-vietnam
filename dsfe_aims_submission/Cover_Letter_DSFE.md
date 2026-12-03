# Cover Letter — Data Science in Finance and Economics (AIMS Press)

**Date:** December 2026

**To:**  
Editor-in-Chief  
*Data Science in Finance and Economics* (AIMS Press)

**Subject:** Submission of Research Article: *"Economically-Informed Machine Learning for Corporate Financial Distress Prediction: Embeddable Structural Constraints and Out-of-Time Evidence from Vietnam"*

Dear Editor-in-Chief,

We are pleased to submit our original research article entitled **"Economically-Informed Machine Learning for Corporate Financial Distress Prediction: Embeddable Structural Constraints and Out-of-Time Evidence from Vietnam"** for consideration for publication in *Data Science in Finance and Economics* (DSFE).

### Scope and Relevance to *Data Science in Finance and Economics*
This paper directly aligns with the mission of *Data Science in Finance and Economics* to bridge modern machine learning methodology with rigorous financial and economic theory. Specifically, we address two critical challenges in empirical corporate credit risk modeling: (1) unconstrained non-linear machine learning models frequently violate foundational economic comparative statics (e.g., predicting lower default probability when leverage increases) and structural solvency boundaries, and (2) empirical corporate distress studies often suffer from look-ahead bias, pre-IPO backfilling contamination, tautological ratio construction, and delisting survivorship bias.

### Key Contributions
1. **Economically-Informed Machine Learning (EIML) Framework:** We propose a dual-track architecture combining a **Monotonic GBDT** (with split-level directional sign constraints) and a differentiable **Economically-Informed Neural Network (EINN)** that embeds partial monotonicity via softplus weight reparameterization alongside Merton and Altman structural boundary regularization.
2. **Forensic Panel Hygiene & Zero-Look-Ahead Validation:** We audit a 15-year panel of 11,455 firm-year records (692 Vietnamese non-financial listed firms on HOSE, HNX, and UPCOM, 2008–2022), reconstructing Operating EBIT to eliminate ratio tautologies, isolating pre-IPO backfills, capturing regulatory delisting defaults, and evaluating strictly out-of-time across the 2021–2022 Vietnamese corporate bond crisis ($N_{\text{test}} = 2,083$).
3. **Empirical & Supervisory Impact:** Under strict 1-year-ahead forward distress transitions, Monotonic GBDT achieves ROC-AUC of $0.8021$ and PR-AUC of $0.3793$ with $99.97\%$ economic consistency, while Proposed EINN improves PR-AUC by $+4.96\%$ over an unconstrained MLP ($0.3517$ vs. $0.3021$) and elevates Economic Consistency Score (ECS) from $29.00\%$ to $100.00\%$ ($0.00\%$ gradient sign reversals). Both tracks provide 1-year-ahead early-warning signals for major 2022 crisis defaulters (`FLC`, `HAI`, `BII`, `AMD`, `GAB`, and `VKC`).

### Author Declarations
- **Originality:** This manuscript is original, has not been published previously, and is not under consideration for publication elsewhere.
- **Open Access & Licensing:** We understand that *Data Science in Finance and Economics* is an Open Access journal published under the CC BY 4.0 license.
- **Conflict of Interest:** All authors declare no conflicts of interest in this paper.
- **Funding:** This research did not receive any specific grant from funding agencies in the public, commercial, or not-for-profit sectors.
- **AI Tools Disclosure:** Any use of AI tools for language editing and formatting is transparently disclosed in the manuscript in accordance with AIMS Press and COPE guidelines.

Thank you very much for considering our manuscript. We look forward to your editorial assessment.

Sincerely,

**[First Author Name]** *(Corresponding Author)*  
[Department / Faculty Name]  
[University Name, City, Vietnam]  
Email: [corresponding.author@university.edu.vn]
