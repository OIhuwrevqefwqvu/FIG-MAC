# ACL-Style Paper Evaluation Sections - Usage Guide

## 📁 Files Created

### 1. `PAPER_EVALUATION_SECTION.md` (Markdown Version)
**Format**: Markdown with LaTeX math
**Length**: ~3,500 words
**Sections**: 
- Section 4: Evaluation Methodology (complete)
- Section 5: Results (complete with tables)
- Section 6: Related Work (brief)
- Section 7: Conclusion (brief)
- Appendices

**Best For**:
- ✅ Quick preview and editing
- ✅ GitHub/GitLab display
- ✅ Converting to other formats
- ✅ Reviewing content structure

### 2. `PAPER_EVALUATION_SECTION.tex` (LaTeX Version)
**Format**: ACL LaTeX template compatible
**Length**: ~2,500 words (more concise)
**Sections**:
- Section 4: Evaluation Methodology
- Section 5: Results with tables

**Best For**:
- ✅ Direct insertion into ACL/EMNLP/NAACL papers
- ✅ Compilation with LaTeX
- ✅ Conference submission
- ✅ Professional typesetting

---

## 🎯 How to Use

### For ACL Submission

**Step 1**: Copy the LaTeX content
```bash
# Insert into your main paper.tex
\input{PAPER_EVALUATION_SECTION}
```

**Step 2**: Adjust section numbers if needed
```latex
% If your paper already has sections 1-3, the file starts at Section 4
% No changes needed if you follow standard ACL structure:
% 1. Introduction
% 2. Related Work  
% 3. Method
% 4. Evaluation (THIS FILE)
% 5. Results (THIS FILE)
% 6. Conclusion
```

**Step 3**: Add required packages to preamble
```latex
\usepackage{amsmath}  % For equations
\usepackage{booktabs} % For professional tables
\usepackage{multirow} % For table formatting
```

**Step 4**: Update citations
```latex
% Replace placeholders with your actual citations:
\cite{virtual-scientists} → \cite{YourActualReference2023}
```

### For Other Conferences

**EMNLP/NAACL/COLING**: 
- Use the LaTeX file as-is (same template as ACL)

**ICML/NeurIPS**: 
- Minor adjustments to table formatting
- Change `\cite{}` to `\citep{}` if using natbib

**AAAI/IJCAI**:
- Adjust equation numbering style
- May need to reduce some text for page limits

---

## 📊 Content Overview

### Section 4: Evaluation Methodology

#### 4.1. Overview
- Three-tier evaluation framework introduction

#### 4.2. Tier 1: Objective Semantic Novelty (ON_v2)
**Subsections**:
- 4.2.1. Problem Formulation
- 4.2.2. Component Metrics (HD, CD, CI)
- 4.2.3. Overall Novelty Score (ON_raw, ON_normalized)

**Key Contributions**:
- ✅ Year-normalized citation impact (CI) - **Novel**
- ✅ Rank-based normalization (ON) - **Novel**
- ✅ Complete mathematical formulation

**Equations**: 5 main equations (numbered)

#### 4.3. Tier 2: Provenance-Adjusted Novelty (P)
**Subsections**:
- 4.3.1. Motivation (why P is needed)
- 4.3.2. Component Metrics (S_src, U_src, G)
- 4.3.3. Final P Metric

**Key Contributions**:
- ✅ First metric to evaluate RAG source quality - **Novel**
- ✅ Cross-system applicability
- ✅ Distinguishes replication vs. synthesis - **Novel**

**Equations**: 4 main equations (numbered)

#### 4.4-4.7. Supporting Content
- Tier 3: Subjective metrics (LLM-as-a-Judge)
- Experimental settings
- Metrics summary table
- Justification and computational efficiency

### Section 5: Results

#### 5.1. Main Results
- Table 2: Complete quantitative comparison
- 3 key findings with detailed analysis

#### 5.2. Ablation Study
- Table 3: Component contribution analysis

#### 5.3. Qualitative Analysis
- Case study comparing Ours vs. Virtual-Scientists
- Source diversity visualization

#### 5.4. Statistical Significance
- t-test results with effect sizes

#### 5.5. Limitations and Future Work
- Honest discussion of current limitations
- 3 concrete future directions

---

## 📋 Tables Included

### Table 1: Metrics Specification (LaTeX: `\ref{tab:metrics}`)
**Columns**: Metric, Symbol, Range, Formula, Interpretation
**Rows**: 9 metrics (HD, CD, CI, ON_raw, ON, S_src, U_src, G, P)
**Size**: Full-width (`table*`)

### Table 2: Main Results (LaTeX: `\ref{tab:main_results}`)
**Systems**: 4 (Ours, Virtual-Scientists, Pure Vector RAG, Non-RAG LLM)
**Metrics**: 5 (ON_raw, ON, P, S_src, U_src)
**Highlights**: Bold for best performance

### Table 3: Ablation Study (LaTeX: `\ref{tab:ablation}`)
**Configurations**: 4 (Full, Vector Only, GNN Only, No Retrieval)
**Metrics**: 3 (ON_raw, P, U_src)

---

## 🎨 Customization Guide

### Adjusting Metric Values

**Find and replace your actual results**:

```latex
% Example: Update ON_raw value
0.637  →  [Your actual value]

% Example: Update system names
\textbf{Ours (GNN+RAG)}  →  \textbf{YourSystemName}
```

### Adding More Baselines

**In Table 2**, add a row:
```latex
YourNewBaseline & 0.XXX & 0.XX & 0.XXX & 0.XXX & 0.XXX \\
```

### Reducing Length (if needed)

**Priority for cutting** (least to most important):
1. ❌ Section 4.7 (Justification) - can move to appendix
2. ❌ Section 5.3 (Qualitative Analysis) - can shorten to 1 paragraph
3. ❌ Section 5.5 (Limitations) - can reduce to 2-3 sentences
4. ✅ Keep all mathematical definitions (core contribution)
5. ✅ Keep main results table (essential evidence)

**Condensing strategy**:
```latex
% Original (verbose):
"The P metric addresses this gap by explicitly modeling..."

% Condensed:
"P explicitly models..."
```

---

## 🔢 Equations Reference

### Core Equations to Cite in Main Paper

**Equation (1)**: Dissimilarity function
```latex
d(\mathbf{a}, \mathbf{b}) = \max(0, 1 - \text{sim}(\mathbf{a}, \mathbf{b}))
```

**Equation (4)**: Year-normalized CI (your innovation!)
```latex
\text{CI}(h) = \frac{1}{K} \sum_{p} \frac{c(p)}{\mu_{\text{year}}(\text{year}(p))}
```

**Equation (5)**: ON_raw composite metric
```latex
\text{ON}_{\text{raw}}(h) = \frac{\text{HD}(h) \times \ln(1 + \text{CI}(h))}{\text{CD}(h) + \delta}
```

**Equation (11)**: P metric (your main contribution!)
```latex
P(h) = \text{ON}_{\text{raw}}(h) \times [\gamma \cdot G(h) + (1 - \gamma)]
```

### Cross-Referencing in Main Paper

```latex
% In Introduction or Method:
"We propose ON_v2 (Eq.~\ref{eq:on_raw}) with year-normalized citation impact..."

"Our Provenance-Adjusted Novelty metric (Eq.~\ref{eq:p_metric}) distinguishes..."

"Results in Table~\ref{tab:main_results} demonstrate..."
```

---

## 📝 Writing Tips for ACL

### Do's ✅

1. **Be concise**: ACL has strict page limits (8 pages + references)
2. **Define notation**: Every symbol should appear in a table or be defined in text
3. **Motivate choices**: Explain *why* you designed metrics this way
4. **Quantify everything**: "significantly better" → "120% improvement"
5. **Provide reproducibility**: Code/data availability statements

### Don'ts ❌

1. **Don't oversell**: Use "demonstrates", not "proves"
2. **Don't ignore limitations**: Section 5.5 shows honest self-assessment
3. **Don't skip baselines**: Always compare to SOTA (we included Virtual-Scientists)
4. **Don't omit details**: Hyperparameters (K=5, α=0.5) should be stated
5. **Don't forget statistics**: Include p-values and effect sizes

---

## 🎓 Citation Placeholders to Fill

Replace these in the LaTeX file:

```latex
\cite{virtual-scientists}  % Virtual-Scientists paper
\cite{lewis2020retrieval}  % RAG paper (Lewis et al., 2020)
\cite{wang2019measuring}   % Citation-based novelty
\cite{wang2023scimon}      % Related work in AI discovery
\cite{lu2022learn}         % Related work
\cite{hope2023scigpt}      % Related work
\cite{fan2024rag}          % RAG evaluation
```

**Example filled citations**:
```bibtex
@inproceedings{virtual-scientists,
  title={Virtual Scientists: Multi-Agent Collaboration for Scientific Discovery},
  author={Author et al.},
  booktitle={EMNLP},
  year={2023}
}
```

---

## 📐 Figures to Add (Recommended)

While the current document focuses on text and tables, consider adding:

### Figure 1: Evaluation Pipeline
```
[Hypothesis] → [Embedding] → [Vector DB Query]
                                ↓
                    [Temporal Partitioning]
                    ↙                    ↘
            [Past Papers]         [Contemporary Papers]
                    ↓                        ↓
                 [HD]                   [CD, CI]
                    ↘                      ↙
                        [ON Calculation]
                               ↓
                        [P Adjustment] ← [Source Docs]
```

### Figure 2: Metric Correlation Heatmap
```python
# Generate with your actual data
import seaborn as sns
metrics = ['HD', 'CD', 'CI', 'ON', 'P', 'S_src', 'U_src', 'G']
corr_matrix = compute_correlation(metrics)
sns.heatmap(corr_matrix, annot=True)
```

### Figure 3: P vs ON Scatter Plot
```python
# Shows how P adjusts ON based on provenance quality
plt.scatter(on_raw, p_scores, c=G_values, cmap='viridis')
plt.xlabel('ON_raw'); plt.ylabel('P')
plt.colorbar(label='G (Provenance Factor)')
```

---

## 🔗 Integration with Other Sections

### From Introduction
```latex
% In intro, mention evaluation briefly:
"We introduce a comprehensive evaluation framework (§\ref{sec:evaluation}) 
that combines semantic novelty (ON_v2) and provenance analysis (P metric) 
to distinguish genuine innovation from content replication."
```

### From Method
```latex
% In method, forward reference:
"The quality of generated hypotheses is assessed using our three-tier 
evaluation framework, detailed in §\ref{sec:evaluation}."
```

### From Conclusion
```latex
% In conclusion, summarize key results:
"Extensive evaluation (§\ref{sec:results}) demonstrates that our system 
achieves ON=1.0 and P-score improvements of 211% over baselines."
```

---

## ✅ Pre-Submission Checklist

Before submitting your paper:

- [ ] All equation numbers are correct and sequential
- [ ] All table/figure references (`\ref{}`) work
- [ ] Citations are filled in (no `\cite{placeholder}`)
- [ ] Notation table includes all symbols
- [ ] Results match your actual experimental data
- [ ] Statistical tests are properly reported
- [ ] Code/data availability statement is included
- [ ] Page limit is satisfied (8 pages for ACL)
- [ ] Acknowledgments section credits funding sources
- [ ] Author contributions are stated (if required)

---

## 📞 Support

If you need to:
- **Shorten the text**: Focus on compressing Sections 4.7 and 5.3
- **Add more results**: Extend Section 5 with additional experiments
- **Adjust for other venues**: Modify table styles and citation formats
- **Generate figures**: Use the Python snippets above

---

**Document Version**: 1.0  
**Last Updated**: 2025-12-03  
**Compatible With**: ACL 2024/2025, EMNLP 2024, NAACL 2025

**Related Files**:
- `EVALUATION_SCHEME.md` - Complete technical documentation
- `P_METRIC_GUIDE.md` - Detailed P metric explanation
- `metrics_calculator.py` - Implementation code

---

**Ready to submit?** 🚀

Just remember to:
1. Fill in your actual experimental results
2. Add proper citations
3. Proofread for typos
4. Run LaTeX compilation to check formatting

**Good luck with your ACL submission!** 🎓

