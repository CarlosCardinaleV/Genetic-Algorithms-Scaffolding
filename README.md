# Evolution Studio: Genetic Image Lab

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Evolution Studio is a small, dependency-free browser experiment that uses a **genetic algorithm** to approximate a target image with a stack of translucent geometric shapes. It displays the current best candidate, the strongest members of the current population, and the evolution of the best error over time.

The project is intended as an interactive introduction to evolutionary optimization: a population of imperfect images is repeatedly scored, selected, recombined, and mutated, so that later generations tend to resemble the target more closely than earlier ones.

## Run the project

Open [`src/GeneticAlgorithmsScaffolding.html`](src/GeneticAlgorithmsScaffolding.html) in a modern browser.

There is no install step, build process, server, or network request. The page starts with a built-in target image, so it also works offline.

Choose one of the built-in **Orbit**, **Sunset**, or **Garden** scenes under **Target scene**, or load a local file under **Target image**. Uploaded images are center-cropped to fill the $128 \times 128$ canvas. Transparent pixels are composited over white. Images remain in your browser; they are not uploaded anywhere.

## Use the controls

| Control | Symbol | Meaning |
| --- | --- | --- |
| **Population** | $N$ | Number of candidate images scored in each generation, from 4 to 100 |
| **Mutation rate** | $p_m$ | Probability that an individual gene field is mutated, from 0 to 1; default 0.02 |
| **Fitness** | $F$ | Error function used to compare a candidate with the target |
| **Random seed** |  | Text used to initialize the pseudorandom number generator |
| **Start evolving / Pause** |  | Starts or pauses the generation loop without discarding the population |
| **New run** |  | Creates a fresh random population for the current target and settings |

Changing the target, fitness mode, population, mutation rate, or seed starts a fresh run. Population is rounded to an integer and clamped to 4–100. Mutation is clamped to 0–1. Blank settings use their defaults.

The **fitness history** chart plots the best error found so far. Lower is better. The **gene pool** shows up to six of the lowest-error candidates from the latest scored generation, together with each candidate's rank and error.

### Compare settings and targets

Choose a target scene, fitness mode, and baseline population and mutation settings, then select **Compare settings**.

The comparison runs three independently seeded trials for each available setting:

1. The selected baseline settings $(N, p_m)$.
2. Half the baseline population.
3. Double the baseline population.
4. A higher mutation rate, or a lower one when the baseline mutation rate is already high.

Population variants are clamped to 4–100 and duplicate configurations are omitted. Each setting receives approximately the same candidate-evaluation budget, based on 12 generations at the baseline population size. The table reports the mean and standard deviation of final best error over three seeds. To compare target images, select another scene or upload an image and repeat. The comparison pauses an active run, then resumes it after the trials finish. This is useful for exploration, but three repeats are not enough for a strong statistical conclusion.

## How the genetic algorithm works

### Notation

| Symbol | Meaning |
| --- | --- |
| $H, W$ | Image height and width; here $H = W = 128$ |
| $T$ | Target image |
| $K$ | Number of genes in one individual; here $K = 24$ |
| $N$ | Population size |
| $P_t$ | Population at generation $t$ |
| $G$ | Genotype of one candidate |
| $I = \mathcal{R}(G)$ | Rendered image, or phenotype, produced from genotype $G$ |
| $F(I,T)$ | Error of candidate $I$ relative to target $T$; lower is better |
| $p_m$ | Mutation probability for each gene field |

In much of the genetic algorithms literature, fitness is maximized. Here it is more convenient to minimize an error or cost function $F$. Maximizing $-F$ or $1/(1+F)$ would express the same preference ordering.

### 1. Encode a candidate as DNA

An individual, or **genotype**, contains an RGB background and an ordered list of $K = 24$ shape genes:

$$
G = (g_1, g_2, \ldots, g_K).
$$

Each gene describes one drawable shape:

$$
g_i =
(s_i, x_i, y_i, w_i, h_i, \phi_i, n_i, q_i, \mathbf{c}_i, \alpha_i).
$$

| Gene field | Symbol | Interpretation |
| --- | --- | --- |
| Shape type | $s_i$ | Circle, rectangle, line, triangle, or regular polygon |
| Position | $(x_i, y_i)$ | Center of the shape; centers may move partly beyond the canvas |
| Dimensions | $(w_i, h_i)$ | Ellipse and rectangle diameters; line length; for polygons, the smaller dimension sets the diameter |
| Rotation | $\phi_i$ | Orientation, including line direction |
| Side count | $n_i$ | 3–9 sides for a regular polygon; triangles always have 3 |
| Line thickness | $q_i$ | Stroke width when the gene is a line |
| Color | $\mathbf{c}_i$ | Red, green, and blue color values |
| Opacity | $\alpha_i$ | Alpha value in $[0,1]$, including fully transparent shapes |

Not every field affects every shape. For example, the side count $n_i$ matters for a polygon but not for a circle. Such temporarily inactive fields can still be inherited and mutated. They may become relevant later if the shape type changes.

The order of the genes is part of the encoding. Gene $g_1$ is drawn first and gene $g_K$ is drawn last, so the genotype represents a layered image rather than an unordered collection of shapes. A swap mutation can exchange two layer positions. Lines are centered, rotatable segments; regular polygons use one radius and therefore are not stretched.

### 2. Render the phenotype

Rendering converts a genotype $G$ into an image $I$:

$$
I = \mathcal{R}(G).
$$

Let $I^{(0)}$ be the canvas filled with the individual's evolved background color and $I^{(i)}$ be the canvas after drawing the first $i$ genes. If $S_i$ is the set of pixels covered by shape $i$, then alpha compositing gives, for each pixel $p$,

$$
I^{(i)}(p)
=
\left(1 - \alpha_i \mathbf{1}_{p \in S_i}\right) I^{(i-1)}(p)
+
\alpha_i \mathbf{1}_{p \in S_i} \mathbf{c}_i,
$$

where $\mathbf{1}_{p \in S_i}$ equals 1 when pixel $p$ lies inside shape $i$ and 0 otherwise.

The final phenotype is

$$
I = I^{(K)}.
$$

This equation explains why gene order matters. Because later shapes are composited over earlier shapes, exchanging two genes can produce a different image even when the same 24 shapes are present. The genes therefore interact with one another; the quality of one shape depends on which shapes are underneath and above it.

### 3. Measure fitness as image error

Every candidate is rendered to an off-screen canvas and compared with the target $T$.

#### RGB pixel error

The default fitness function is the **mean squared error** over all pixels and color channels:

$$
F_{\mathrm{RGB}}(I,T)
=
\frac{1}{3HW}
\sum_{i=1}^{H}
\sum_{j=1}^{W}
\sum_{c \in \{R,G,B\}}
\left(I_{ijc} - T_{ijc}\right)^2.
$$

Here $I_{ijc}$ and $T_{ijc}$ are the values of color channel $c$ at pixel $(i,j)$ in the candidate and target images.

Squaring has two effects:

- positive and negative differences do not cancel;
- large errors are penalized disproportionately compared with small errors.

The square root of this quantity is the root mean squared error:

$$
\mathrm{RMSE} = \sqrt{F_{\mathrm{RGB}}(I,T)}.
$$

RMSE is measured in ordinary intensity units. For example, an RMSE of 25 means that the typical channel error is roughly 25 intensity levels on a 0 to 255 scale.

Mean squared RGB error is simple, deterministic, and easy to compute. Its limitation is perceptual: it treats every pixel independently and equally. It does not directly know whether an error occurs on an important boundary, inside a uniform region, or in a visually insignificant detail.

#### Edge-aware error

The edge-aware mode adds information about image boundaries.

Let $\mathcal{Y}(I)$ denote a grayscale version of image $I$, and let $\Phi(I)$ contain signed horizontal and vertical brightness differences. Keeping both signed components preserves edge orientation and whether brightness rises or falls. Conceptually,

$$
(\nabla_x Y)_{ij} = Y_{i,j+1} - Y_{ij},
\qquad
(\nabla_y Y)_{ij} = Y_{i+1,j} - Y_{ij}.
$$

Large values of these differences indicate rapid brightness changes, which often occur at object boundaries.

At the image border, the implementation uses the available one-sided difference. If $F_{\mathrm{edge}}(I,T)$ is the mean squared difference across both signed components of edge maps $\Phi(I)$ and $\Phi(T)$, the combined score is

$$
F_{\mathrm{edge\text{-}aware}}(I,T)
=
0.65\,F_{\mathrm{RGB}}(I,T)
+
0.35\,F_{\mathrm{edge}}(I,T).
$$

Thus, a candidate is rewarded both for matching pixel colors and for placing brightness transitions in approximately the correct locations.

#### Multi-scale color error

The multi-scale mode compares the full-resolution image with a reduced-resolution RGB version.

Let $\mathcal{D}$ be a downsampling operator that reduces a $128 \times 128$ RGB image to $32 \times 32$ by averaging each $4 \times 4$ block independently in each color channel:

$$
(\mathcal{D}Y)_{ab}
=
\frac{1}{16}
\sum_{u=0}^{3}
\sum_{v=0}^{3}
Y_{4a+u,\,4b+v},
\qquad a,b \in \{0,\ldots,31\}.
$$

Block averaging acts as a simple low-pass filter: fine detail is suppressed, while broad color regions remain visible.

If $F_{\mathrm{low}}(I,T)$ is the mean squared RGB error after downsampling, the combined score is

$$
F_{\mathrm{multi\text{-}scale}}(I,T)
=
0.60\,F_{\mathrm{RGB}}(I,T)
+
0.40\,F_{\mathrm{low}}(I,T).
$$

This gives additional credit for matching the target's broad layout and large-scale color structure, even before fine details are correct.

The coefficients above are literal multipliers; they do not guarantee that each component contributes the same fraction of the final score, because component errors can have different magnitudes. The three fitness modes also measure different properties. Compare scores only within the same mode.

### 4. Select parents and preserve elites

At generation $t$, the population is

$$
P_t = \{G^{(1)}, G^{(2)}, \ldots, G^{(N)}\}.
$$

Each individual is rendered and scored. The population is then sorted by increasing error, so the first individual is the best:

$$
F(\mathcal{R}(G^{(1)}),T)
\le
F(\mathcal{R}(G^{(2)}),T)
\le
\cdots
\le
F(\mathcal{R}(G^{(N)}),T).
$$

The best 10% of the population (at least one individual) are copied unchanged into the next generation. This is called **elitism**. If $\mathcal{E}_t$ denotes the elite set, then

$$
\mathcal{E}_t = \{G^{(1)}, \ldots, G^{(\max(1,\lfloor 0.1N \rfloor))}\}.
$$

Elitism gives an important guarantee. If

$$
F_t^* = \min_{G \in P_t} F(\mathcal{R}(G),T)
$$

is the best error in generation $t$, then

$$
F_{t+1}^* \le F_t^*.
$$

In other words, the best error cannot become worse from one generation to the next, because the previous best individual survives unchanged. This is why the best-so-far history chart is non-increasing: it either stays flat or steps downward.

The remaining children are bred from the top quarter of the sorted population. If

$$
m = \max\left(2, \left\lceil \frac{N}{4} \right\rceil\right),
$$

then the breeding pool is

$$
\mathcal{B}_t = \{G^{(1)}, G^{(2)}, \ldots, G^{(m)}\}.
$$

This is a form of **truncation selection**: only the highest-ranked fraction of the population may reproduce, with at least two possible parents. Every eligible parent has equal chance of selection, and the two parents are distinct. It creates selection pressure toward lower error, but it can also reduce diversity if a few similar individuals dominate the breeding pool.

### 5. Crossover: combine two parents

To create a child, two parents $A$ and $B$ are sampled from the breeding pool. A random cut point $k$ is chosen in the gene list, and the child inherits the first part from one parent and the remainder from the other:

$$
\tilde{C}_i =
\begin{cases}
A_i, & i < k, \\
B_i, & i \ge k.
\end{cases}
$$

This is **one-point crossover**.

Because the gene list is ordered by drawing layer, crossover often combines a background layer stack from one parent with a foreground layer stack from the other. Crossover is useful when different parents have discovered different useful partial solutions. It is not guaranteed to improve the child: shapes that worked well in one parent may interact badly with shapes inherited from the other parent.

### 6. Mutation: introduce variation

After crossover, each shape gene field is mutated independently with probability $p_m$. Background color channels also mutate, and a separate swap mutation can exchange two genes to change their drawing order.

For a continuous field $\theta$, mutation has the form

$$
\theta' =
\begin{cases}
\operatorname{reflect}(\theta + \Delta), & \text{with probability } p_m, \\
\theta, & \text{with probability } 1 - p_m,
\end{cases}
$$

where $\Delta$ is a small random perturbation and reflection folds values back into the allowed range. Reflection avoids accumulating mutated values at a clipped boundary.

Discrete fields, such as shape type and polygon side count, can be resampled. Occasionally, an entire gene is replaced by a newly generated random shape.

Each shape gene has 12 nominal fields, and the background has three channels, so one child has approximately

$$
12K + 3 = 12 \times 24 + 3 = 291
$$

mutable fields. The expected number of mutated fields per child is therefore approximately

$$
\mathbb{E}[\text{mutated fields}] \approx 291p_m.
$$

For example:

| Mutation rate $p_m$ | Expected mutated fields per child |
| --- | --- |
| 0.01 | 2.91 |
| 0.02 | 5.82 |
| 0.05 | 14.55 |
| 0.20 | 58.2 |

A low mutation rate mostly makes small refinements to inherited solutions. The default 0.02 is a conservative starting point because there are many fields in an individual; it has not been established as universally optimal. A high mutation rate explores more aggressively, but it also destroys useful structure more often. This is one form of the **exploration-exploitation trade-off**:

- **Exploitation** refines solutions that are already good.
- **Exploration** searches new regions of the genotype space.

Elitism protects the best solutions from being lost, while mutation continues to generate alternatives.

### 7. The generational loop

The complete algorithm can be summarized as follows:

```text
Initialize population P0 using the seeded random generator

for generation t = 0, 1, 2, ...:
    render and score every individual in Pt that does not have a cached score
    sort Pt from lowest error to highest error
    record the best individual and its error

    copy the best max(1, floor(0.1N)) elites into P(t+1)

    while P(t+1) contains fewer than N individuals:
        sample two distinct parents from the top quarter of Pt
        create a child by one-point crossover
        mutate each field of the child with probability pm
        sometimes swap two gene positions
        add the child to P(t+1)
```

The display keeps the best candidate found across all generations, even while the population continues to evolve.

### Computational cost

For each candidate, rendering requires drawing $K$ shapes and scoring requires comparing $HW$ pixels. The dominant cost per generation is therefore approximately

$$
O(NHW),
$$

with an additional $O(NK)$ cost for creating and mutating children.

Here $HW = 128 \times 128 = 16{,}384$ pixels. Increasing the population size improves the amount of parallel exploration in each generation, but it increases the work per generation in direct proportion to $N$.

### Why the algorithm works, and where it struggles

The algorithm does not compute gradients and does not know what the shapes represent. It works because selection repeatedly biases reproduction toward genotypes whose rendered images happen to have lower error. Useful shapes, colors, positions, and layer combinations therefore become more common over time.

Several limitations remain:

- **Fixed expressivity:** With only 24 shapes, some target images cannot be represented accurately.
- **Many-to-one encoding:** Different genotypes can render nearly identical images, so there is usually no unique optimal DNA sequence.
- **Gene interaction:** Because of alpha compositing and drawing order, the value of a gene depends on the other genes around it.
- **Local optima:** The population may converge to a reasonably good arrangement that is difficult to improve through small mutations.
- **Perceptual mismatch:** Pixel error is not the same as human visual similarity. The edge-aware and multi-scale modes reduce this mismatch, but they are still simple mathematical proxies rather than trained perceptual models.
- **Loss of diversity:** Strong selection can make the population too similar, after which crossover produces little novelty and progress depends mainly on mutation.

## Reproducibility

The seed text is hashed into a 32-bit state and used to initialize a small seeded pseudorandom generator. That generator supplies the randomness for initial genes, parent selection, crossover points, and mutations.

A run is repeatable when the following are held fixed:

- target image;
- fitness mode;
- population size;
- mutation rate;
- random seed;
- browser rendering environment.

Changing any of these inputs resets the population and starts the random sequence over. Canvas rendering and antialiasing can vary slightly across browsers and platforms, so exact numerical equality is most reliable in the same browser and environment.

## Project structure

```text
src/GeneticAlgorithmsScaffolding.html  Complete standalone demo (HTML, CSS, and JavaScript)
README.md                              Project guide and algorithm notes
LICENSE                                MIT license
```

## Further reading

- Holland, J. H. (1975). *Adaptation in Natural and Artificial Systems*.
- Goldberg, D. E. (1989). *Genetic Algorithms in Search, Optimization, and Machine Learning*.
- Mitchell, M. (1996). *An Introduction to Genetic Algorithms*.
- Sims, K. (1991). *Artificial Evolution for Computer Graphics*.

## License

MIT. See [LICENSE](LICENSE).
