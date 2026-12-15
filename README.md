# Continuous Probability Distributions Explorer

[**Open the interactive explorer**](https://yuanshyong.github.io/probability-distributions-explorer/) · [Probability Theory course resources (線上互動學機統)](https://sites.google.com/view/curvetheory/home/probability)

How does the area under a density curve become a point on a cumulative distribution curve? This interactive companion to Yuan Shyong Ooi’s **幾率論 (Probability Theory)** course lets you move a cutoff and watch both graphs change together.

Choose from eight continuous distributions — uniform, normal, exponential, gamma, chi-square, Student’s *t*, *F*, and beta. Adjust the parameters to see how the shape, center, and spread change.

## Reading the graphs

Select **Split PDF / CDF** and drag the cutoff $x_0$ across the graph, or press **Sweep CDF** to animate it.

- The **probability density function (PDF)** gives the height $f(x_0)$ of the density curve. The shaded area to the left of the cutoff gives the probability.
- The **cumulative distribution function (CDF)** shows that same area as a height, $F(x_0) = P(X \leq x_0)$.
- The **upper tail** gives the remaining probability, $P(X > x_0) = 1 - F(x_0)$.

Watch where the CDF rises most steeply. What do you notice about the density there?

## Try it alongside the course

| Course topic | Experiment |
| --- | --- |
| Week 9 · Continuous random variables | Choose a uniform distribution on $[0,1]$. Move the cutoff from $0.25$ to $0.75$. The density stays at $1$ while the shaded area grows from $0.25$ to $0.75$. |
| Week 10 · Continuous distributions | Set the gamma shape to $\alpha = 1$ and scale to $\theta = 2$. Switch to an exponential distribution with the same scale. Why do the two curves match? |
| Week 11 · Normal distribution | Choose the standard normal distribution and press **Jump to Mean**. Predict the area on each side, then move the cutoff to $1$. The left area should be about $0.8413$. |

## Textbook conventions

The explorer follows Robert V. Hogg, Elliot A. Tanis, and Dale L. Zimmerman, *Probability and Statistical Inference*, 10th edition, Global Edition.

The exponential and gamma models use **scale** $\theta$. For the exponential distribution, $\theta$ is the mean waiting time and the rate is $\lambda = 1/\theta$. The **Hogg Textbook Construction** panels show connections between distributions, including how a gamma distribution with shape $r/2$ and scale $2$ gives a chi-square distribution with $r$ degrees of freedom.

## Offline use

Download [index.html](index.html) and open it in a modern browser. The graphs, controls, and calculations run locally in this single file.
