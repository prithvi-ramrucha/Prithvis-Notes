---
title: The Chi-Squared Test (Hypothesis Testing)
parent: Statistics Foundations
layout: home
nav_order: 5
---

# The Chi-Squared Test (Hypothesis Testing)
Last Edited: 07/12/2026

### 1. The Chi-Squared Test

In the last chapter, we investiged whether we can confidently say there was a _change_ in our distribution of data or not using hypothesis testing. The main question we also briefly asked was; _does the data match this distribution with these parameters?_ This is precisely the question the **chi-squared test** attempts to answer. More formally, we ask if given that data $X_i$, how plausible is it that it follows the distribution $f(X \vert \hat{\theta})$ where $\hat{\theta}$ are our parameter estimations. The test is based on the following test statistic $\tilde{\chi}^2$ (random variable),

$$
\tilde{\chi}^2=\sum_{k=1}^{M} \frac{(O_k - E_k)^2}{E_k}
$$

where $O_k$ and $E_k$ are random variables that represent the observed measurements and their expected values derived from the selected distribution respectively. Often, $O_k$ is an observed count of the number of instances an event has occurred. This will be made more apparent in the case study provided. $M$ is the number of bins while $d$ denotes the degrees of freedom of the chi-squared distribution. Our test statistic $\tilde{\chi}^2$ tends to the chi-squared distribution such that $\tilde{\chi}^2 \sim \chi^2(d)$. Using $M$ and the number of parameters in our distribution $f(x \mid \hat{\theta})$, denoted as $N_p$, we can find the degrees of freedom $d = M - N_p - 1$.

Applying this to hypothesis testing, our null hypothesis $H_0$ is that our data $X_i$ follows the distribution $f(X)$. Conversely, our alternate hypothesis $H_\alpha$ is that it does not follow $f(X)$ but some other distribution. For a particular set of observations $o_k$, we calculate the statistic $\tilde{\chi}_t^2$,

$$
\tilde{\chi}_t^2 = \sum_{k=1}^{M} \frac{(o_k - E_k)^2}{E_k}
$$

Larger values allude to a worse fit and provide increasing support for the alternate hypothesis. There exists some critical value $\tilde{\chi_c}$ for which $P(\tilde{\chi}^2 \geq \tilde{\chi_c}^2) = \alpha$. This defines a rejection region on the PDF of $\tilde{\chi}^2$. Hence, if $\tilde{\chi_t}^2 < \tilde{\chi_c}^2$ (less than the critical value), we fail to reject the null hypothesis. In this outcome, the data statistically matches that of the distribution $f(X \mid \hat{\theta})$. In the opposite case where $\tilde{\chi_t}^2 \geq \tilde{\chi_c}^2$ (greater than or equal to the critical value), there is enough of a statistical difference to reject the null hypothesis and instead opt for the alternate one $H_\alpha$.


### 2. Example: Alpha Decay

In the 1910s, it was first shown by Rutherford, Geiger and Bateman that alpha decay was Poissonian. More specifically, the number of alpha particles $n \in \mathbb{Z}^+$ that would be emitted from a radioactive source over a short fixed time period was Poission distributed. They showed that experimentally,

$$
P(n) = \frac{\mu^ne^{-\mu}}{n!}
$$

which confirmed theoretical derivations from physics theory. Note that $\mu = \lambda \Delta t$ where $\lambda$ is the emission rate and $\Delta t$ is the length of the time interval. To fit this distribution 


### References

https://jhanley.biostat.mcgill.ca/Rutherford/RutherfordGeigerBateman1910.pdf