# The Better, the Worse: How High-Frequency Software Releases Eat Software Quality Improvements

**Author:** [Christian Decker](christian.decker@reutlingen-university.de) | **Date:** January 2027

* Paper in markdown: [paper.md](paper.md)
* Paper in HTML: [paper.html](https://htmlpreview.github.io/?https://github.com/cdeck3r/agentic-coding-service-disruptions/blob/main/paper.html)

In agentic coding, although software quality improves, high frequency software deployments will show greater number of severe failures. These seemingly paradoxical effects will become increasingly visible as agentic software factories become mainstream.
This paper models the phenomenon and provides a mathematical reference framework for future empirical research. First, by analyzing service disruption intensity, it demonstrates that even when the expected number of bugs per release decreases, the high diversity of modifications ($\delta$) in high-frequency releases drastically shortens the latency time ($W$) until latent bugs take effect. Second, a variance analysis via the Fano factor ($F(t) $) explains why service disruptions manifest as high-variance bursts ($\sigma _{B}^{2}$) rather than evenly spaced events. Third, modeling failure mode diversity via the Coupon Collector's Problem shows that even when per-bug quality is high, the rapid uniform sampling of the set of failure modes probabilistically guarantees that very different types of failures appear in production systems at an accelerated rate. Finally, by deriving a break-even condition, we prove that per-release bugs must decrease disproportionately relative to deployment rates to maintain baseline system reliability.

## Key Contributions

* **Stochastic Disruption Modeling**: Models software releases and bug activations as a stochastic process, deriving the expected cumulative service disruptions $\mathbb{E}[N_{\text{Disrupt}}(T)]$ as a function of deployment rate ($\lambda_r$), per-release bug count ($b$), and activation probability ($p(t) $).
* **Accelerated Bug Activation**: Quantifies how high modification diversity ($\delta$) shortens the mean time-to-trigger ($\mathbb{E}[W] = (k\delta)^{-1}$) of latent bugs, causing a transient surge in service disruptions.
* **Disruption Bursts (Fano Factor)**: Shows that uneven bug generation across releases ($\sigma_B^2 \gg b$) combined with rapid bug activation produces overdispersion ($F(t) > 1$), resulting in service disruption bursts.
* **Failure Mode Diversity**: Formulates the emergence of distinct failure modes as a Coupon Collector's Problem, motivates a near-uniform failure distribution ($\mathbf{q}$), and shows how this distribution, combined with higher deployment rates ($\lambda_r$), accelerates the appearance of diverse production failures.
* **Break-Even Condition**: Derives the reliability break-even threshold and establishes engineering guardrails showing why per-release bug reduction must scale disproportionately relative to deployment rate.

## Running the Simulations

Code is available as Jupyther notebooks using python. It can be executed on Google Colab:

* Monte carlo simulation, burst visualizations: [mc_sim.ipynb](src/mc_sim.ipynb)
* Break-even sensitivity heatmaps: [sensitivity_break_even_analysis.ipynb](src/sensitivity_break_even_analysis.ipynb)

## Citation

If you use this work or build upon these findings in your research, please cite this work as follows:

```bibtex
@misc{author2027betterworse,
  author       = {Decker, Christian},
  title        = {The Better, the Worse: How High-Frequency Software Releases Eat Software Quality Improvements},
  year         = {2027},
  publisher    = {GitHub},
  journal      = {GitHub repository},
  howpublished = {\url{https://github.com/cdeck3r/agentic-coding-service-disruptions}}
}
```

## Declaration of AI-Assisted Work

See [AI Usage Card](AI_USAGE.md) for details.

## License

This project—including the paper, mathematical framework, and accompanying simulation code—is licensed under the MIT License. See the LICENSE file for details.
