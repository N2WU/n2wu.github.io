---
title: "Coffee Shop Psuedo: Choosing a Distinct Mocha Moniker"
date: "2026-12-02"
categories:
  - "technical"
tags:
  - "math"
  - "electrical engineering"

coverImage: ""
use_math: true
---

I have a barely unique name. Everyone has heard my combination of consonants, but not everyone has heard it as a typical first name. Combined with the morning melancholy of a caffeine-deprived dearth and an auditorially audacious acoustic environment, it is very rare (I'm assuming) that my barista will actually get my name right on the first time. At this point I'm wasting precious pre-coffee phonetics to repeat my name, insist yes, it's a real name, and even then hope the judicious barista transcribes it correctly onto my paper cup. 

Luckily we can mathematically select a finely-crafted Coffee Shop Psuedo (nay, a Mocha Moniker, an Iced Latte Icognito, a Flat White Fake White Guy, a London... you get the idea) that is, colloquially, **distinct** from other names. Keep reading.

## Statistical Approach

I have a set of the 100 most common U.S. English names pulled from the [Census Bureau](https://www.ssa.gov/OACT/babynames/decades/century.html) over the last century. I made it 101 by adding my own to the start. With each name $i$, I want to compare each name against each other name and find the single name that is the most acoustically distinct. In more mathematical terms, I'm finding the name that minimizes the mean _pairwise correlation_:

$i^* = \underset{i\in S}{\operatorname{argmin}}
\left[
\frac{1}{N-1}
\sum_{\substack{j\in S}}
\rho_{ij}
\right]$

Here, $\rho_{ij}$ is the [Pearson Correlation Coefficient](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient), defined as:

$\rho_{ij} = \frac{\operatorname{cov}(x_i,x_j)}{\sigma_{i}\sigma_{j}}$

I'll talk here about mutual coherence, then about how I'm actually measuring my names.

### Background: Mutual Coherence

To find the pairwise mutual coherence, we have to take a step back and form each name into discrete samples - just like typical digital signal processing methods.

Each word is represented by a discrete-time signal containing M samples:

$\mathbf{x}_i =
[x_i[0],x_i[1],\ldots,x_i[M-1]]^T$

All signal vectors (each name) can be arranged into a matrix:

$\mathbf{X} =
\begin{bmatrix}
\mathbf{x}_1 & \mathbf{x}_2 & \cdots & \mathbf{x}_N
\end{bmatrix}$

Next, we calculate the inner product for signals at indicies $i$ and $j$:

$\langle \mathbf{x}_i,\mathbf{x}_j\rangle = \mathbf{x}_i^T \mathbf{x}_j$


Expanded:

$\langle \mathbf{x}_i,\mathbf{x}_j\rangle$

equals (I cannot tell you how much I tried to get this to work, but latex was losing its mind)

$\sum_{n=0}^{M-1}x_i[n]$

We'll normalize these signals so that a higher amplitude signal doesn't have more of an effect than a lower amplitude signal:

$\|\|\mathbf{x}_i \|\|_2$

equals (same thing)

$\sqrt{\sum_{n=0}^{M-1} x_i[n]^2}$

Or:

$\hat{\mathbf{x}}_i = \frac{\mathbf{x}_i}{\vert\mathbf{x}_i\vert^2}$

The number of unique pairwise comparisons for a vocabulary of $N$ words is given by the binomial coefficient:

$P = \binom{N}{2}$

Expanding:

$P = \frac{N(N-1)}{2}$

For a vocabulary containing 101 words:

$P = \frac{101(100)}{2}$

$P = 5050$

Therefore, you only need 5,050 unique pairwise coherence calculations to determine the order of best-performing names.

This approach would probably work with speech signals (just using a discrete-sampled audio signal), but there are some speech-specific processing approaches I'm using to optimize the vocal characteristics. Generally I am still taking the discrete matrix and finding pairwise Pearson coefficients.

## Background: Speech Processing Basics (What's in a name?)

Speech processing is a fascinating field of linguistics, sociology, transmission line modeling, thermal fluid dynamics, and computer science (no, really). Stanford recently updated a [speech processing textbook](https://web.stanford.edu/~jurafsky/slp3/ed3book.pdf) that is helpful at highlighting important aspects of speech vs normal audio processing - especially chapter 15. 

### Mels and MFCC

Obviously we will take the fourier transform of the speech signal to analyze its spectral components. However, speech isn't processed by humans on a linear axis - it's actually a logarthmic scale called a _mel_:

$\operatorname{mel}(f) = 1127 \ln\left(1 + \frac{f}{700}\right)$

The stanford textbook accomplishes this by using filterbanks. Therefore, I can take filter coeffecients as (generally) power-channel measurements over wide bands of my received frequency. We are concerned with the **MFCC** or Mel Frequency Cepstral Coefficients.

Copying from the Stanford book, the MFCC, mel frequency cepstral coefficients, is a useful representation of the MFCC waveform that emphasizes aspects of the signal that are relevant for detection of
phonetic units. The MFCC is a 39-dimensional feature vector consisting of:

| Cepstral Coefficients | Energy Coefficient |
|:---|:---|
| 12 cepstral coefficients | 1 energy coefficient |
| 12 delta cepstral coefficients | 1 delta energy coefficient |
| 12 double delta cepstral coefficients | 1 double delta energy coefficient |

Still cherry-picking important parts of the text:

MFCC coefficients are based on the cepstrum. One way to think about the cepstrum (named after an inversion of _spectrum_! ) is as a useful way of separating the source and filter - I'm moreso concerned with the phones (sort of like syllables) produced in these words. The cepstrum can be thought of as the spectrum of the log of the
spectrum.

In signal processing terms, the cepstrum is more formally defined as the inverse DFT of the log magnitude of the DFT of a signal; hence, for a windowed frame of speech x[n]:

$c[n] = \sum_{k=0}^{N-1}\log\left(\lvert\sum_{m=0}^{N-1}x[m]e^{-j\frac{2\pi}{N}km}\rvert\right)e^{j\frac{2\pi}{N}kn}$

For the energy, I simply take the sum over time of the power of the signal:

$\operatorname{Energy} = \sum_{t=t_1}^{t_2} x^2[t]$

The MFCC also includes the delta terms, which describe changes in pitch, acceleration, and energy. 

Here's a visual representation of the signal processing occuring:

![Signal](/assets/img/coffee_psuedo/audio_recording.png)

### Phone Count

I am also trying to minimize the phones spoken in a name I select - I'm sure a very exotic and long name could be very distinct, but the shorter the better. To do this, I just referenced an alphabet database (CMUdict) to get the phone-sounds in a word and add it as a data field on a csv for each word.

## Experimental Approach

So, I'm optimizing for the mean minimum mutual coherence based on specially-designed acoustic speech paramters. I'm then choosing the value with the lower relative phone count. A block diagram can be shown as:

![Flow](/assets/img/coffee_psuedo/flow.png)

In my [code](https://github.com/N2WU/coffee_stats), I had the following steps:

1. record.py - uses words.txt to prompt you to record each name in order
2. whiten.py - truncates the signal and saves the MFCC
3. phone.py - uses an alphabet to count the phone
4. optimize.py - actually calculates the order for mutual coherence and saves as a csv
5. analysis.py - matplotlib visualization

Below you can see the comparisons for two names, Jacob and Jack. They sound similar so you should expect to see more red (higher correlations) in the MFCC and a higher average correlation on the bottom. Method A does 39 (number of MFCC coefficients) -by-5050 pairwise calculations; Method B takes the average of the 39 values before doing the 5050 calculations.

![example 1](/assets/img/coffee_psuedo/test_W030_W046.png)

And if we try for two other names (Bryan and Vincent):

![example 2](/assets/img/coffee_psuedo/test_W076_W094.png)

It seems like Method A is giving me a higher variance in values for correlation, so I'll use that method.

## Results

So, what shakes out? Here's the big visualization of the cross-correlation across names:

![Correlation](/assets/img/coffee_psuedo/correlation_heatmap.png)

Blue is better - it means less correlation. You can note some easy similarities that are intuitive - Jerry sounds a little like Terry, Bryan and Brian are basically identical, etc etc.

Turns out result 000 (withheld for security purposes) has the lowest mean coherence at 0.19!

I'm not necessarily sold on this one being the most unique. The next two, Walter and Patrick, have similarly low coherences at 0.21 and 0.23, which I can buy. 

## Next Steps

It's one thing to get the word conveyed correctly. It's another thing to get it spelled correctly. Shannon famously had plenty of ideas on [entropy in the english language](https://www.princeton.edu/~wbialek/rome/refs/shannon_51.pdf) - I imagine a spellchecker with hamming distances could prove some good results.

Curious if I'm looking at the right results here or if my math checks out. Let me know if there's any suggested improvements.

And yes, a version for the ladies will be coming soon!
