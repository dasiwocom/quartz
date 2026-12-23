---
title: Sampling Function
aliases:
description:
tags:
cssclasses:
permalink:
---

## Definition

The sampling function is defined for $t\neq 0$ by

$$
\mathrm{sinc}(t)=\frac{\sin \pi t}{\pi t}
$$

and at $t=0$ by its limit, $\mathrm{sinc}(0)=1$. The value at the origin follows from $\sin \pi t\approx \pi t$ for small $t$, so the quotient tends to 1 and the function is continuous everywhere.

The $\pi$ in the argument is a convention, not a detail. Many texts write $\mathrm{Sa}(t)=\sin t/t$, in which case $\mathrm{sinc}(t)=\mathrm{Sa}(\pi t)$. Every formula below uses the $\pi$-normalized form; under the other convention each occurrence of $t$ must be replaced by $\pi t$, and statements such as "zeros at the integers" become "zeros at the integer multiples of $\pi$".

## Shape and zeros

The function is even, $\mathrm{sinc}(-t)=\mathrm{sinc}(t)$, and bounded by 1, with its maximum at the origin. Its zeros are the non-zero integers:

$$
\mathrm{sinc}(n)=0,\qquad n=\pm1,\pm2,\pm3,\dots
$$

Between consecutive integers it oscillates once, and the amplitude of the oscillation decays as $1/(\pi|t|)$, so the lobes shrink slowly. This slow decay is the reason the function is not absolutely integrable: $\int_{-\infty}^{+\infty}\left|\mathrm{sinc}(t)\right|\mathrm{d}t$ diverges like a harmonic series, and the integral of $\mathrm{sinc}$ itself exists only as an improper integral.

## The two standard integrals

Both are finite and both are read off from the spectrum rather than computed by finding an antiderivative:

$$
\int_{-\infty}^{+\infty}\mathrm{sinc}(t)\,\mathrm{d}t=1,
\qquad
\int_{-\infty}^{+\infty}\mathrm{sinc}^{2}(t)\,\mathrm{d}t=1
$$

The first is the transform of $\mathrm{sinc}$ evaluated at zero frequency. The second is Parseval's theorem applied to the same pair: the transform is a rectangle of unit height and unit width, whose energy is also 1.

## Fourier transform pair with the rectangle

Let $\mathrm{rect}(t)=1$ for $|t|<1/2$ and $0$ for $|t|>1/2$. Its transform is

$$
\int_{-1/2}^{1/2}e^{-j2\pi ft}\,\mathrm{d}t
=\frac{\sin \pi f}{\pi f}
=\mathrm{sinc}(f)
$$

so $\mathrm{rect}(t)\leftrightarrow\mathrm{sinc}(f)$. By duality the roles exchange, and the inverse transform gives the representation used everywhere below:

$$
\mathrm{sinc}(t)=\int_{-1/2}^{1/2}e^{j2\pi ft}\,\mathrm{d}f
$$

In words: the sampling function is the impulse response of an ideal low-pass filter whose pass band is $|f|<1/2$ and whose gain is 1. Setting $t=0$ recovers the unit integral above.

Scaling carries through directly. For $T>0$ and $W>0$,

$$
\mathrm{rect}\!\left(\frac{t}{T}\right)\leftrightarrow T\,\mathrm{sinc}(Tf),
\qquad
\mathrm{sinc}(Wt)\leftrightarrow \frac{1}{W}\,\mathrm{rect}\!\left(\frac{f}{W}\right)
$$

A wider rectangle means a narrower sampling function, the same time–bandwidth trade that governs every transform pair.

## Values at the integers

The single most useful numerical fact is

$$
\mathrm{sinc}(n)=\begin{cases}1,& n=0\\ 0,& n=\pm1,\pm2,\dots\end{cases}
$$

Consequently the shifted kernel $\mathrm{sinc}(t-n)$ equals 1 at $t=n$ and 0 at every other integer. Given any sequence of numbers $x(n)$, the sum

$$
x(t)=\sum_{n=-\infty}^{+\infty}x(n)\,\mathrm{sinc}(t-n)
$$

therefore passes exactly through those numbers at the integer instants, whatever they are. This is the cardinal property: interpolation built from $\mathrm{sinc}$ does not disturb the data it interpolates.

## Sampling and the spectrum

Sampling a signal $x(t)$ at the rate $f_s=1/T_s$ multiplies it by a train of impulses:

$$
x_s(t)=x(t)\sum_{n=-\infty}^{+\infty}\delta(t-nT_s)
=\sum_{n=-\infty}^{+\infty}x(nT_s)\,\delta(t-nT_s)
$$

Multiplication by the impulse train convolves the spectrum with the train's own spectrum, so the result is a replication of $X(f)$ at every multiple of $f_s$:

$$
X_s(f)=f_s\sum_{k=-\infty}^{+\infty}X(f-kf_s)
$$

If $X(f)$ vanishes for $|f|\ge f_s/2$, the replicas are separated by empty gaps, and passing $x_s$ through the ideal low-pass filter above, with cutoff $f_s/2$, leaves only the original copy. Recovering the signal in the time domain gives the interpolation formula

$$
x(t)=\sum_{n=-\infty}^{+\infty}x(nT_s)\,\mathrm{sinc}\!\left(\frac{t-nT_s}{T_s}\right)
=\sum_{n=-\infty}^{+\infty}x(nT_s)\,\mathrm{sinc}(f_s t-n)
$$

The condition that there is no energy at or above half the sampling rate is the sampling theorem. It is a statement about the signal's spectrum, not about how fast the converter runs.

## Aliasing

When the condition fails, neighbouring replicas overlap and frequencies above $f_s/2$ reappear below it. A single sinusoid at $f_0$ sampled at $f_s$ is indistinguishable from a sinusoid at

$$
f_{\text{alias}}=\left|f_0-kf_s\right|,
\qquad k \text{ the integer nearest } f_0/f_s
$$

For example, $\cos(2\pi\cdot3t)$ sampled at $f_s=5$ gives the samples $\cos(6\pi n/5)$. Since $\cos(6\pi n/5)=\cos(2\pi n-6\pi n/5)=\cos(4\pi n/5)=\cos(2\pi\cdot2\cdot n/5)$, the sample sequence is exactly that of $\cos(2\pi\cdot2t)$: the 3 Hz tone has become a 2 Hz tone, and no filter applied afterwards can tell them apart.

Aliasing is not restricted to a single component. Take

$$
x(t)=\cos(2\pi\cdot3t)+0.5\cos(2\pi\cdot7t)
$$

sampled at $f_s=10$. The first term lies below $f_s/2=5$ and survives; the second folds to $|7-10|=3$. Both contributions now sit at 3 Hz, and the reconstruction is $\cos(2\pi\cdot3t)$ with amplitude $1.5$ instead of $1$. The error is not noise added to the signal; it is a different signal that is fully consistent with the samples.

## Where the theorem is easy to misuse

The case $f_0=f_s/2$ is degenerate. A cosine at exactly half the sampling rate survives, since $\cos(\pi n)=(-1)^n$, but a sine at the same frequency does not: $\sin(\pi n)=0$ for every $n$, and the samples carry no information about its amplitude or phase. Equality in $|f|<f_s/2$ is excluded from the theorem for good reason.

The reconstruction sum is not a smoothing or averaging step. Its terms extend over all integers, the coefficients are the samples themselves, and each kernel has infinite support. The sum converges for band-limited signals, but it cannot be truncated without introducing error, and the ideal filter it represents is not realizable: its impulse response begins before $t=0$ and never ends.

The theorem says nothing about signals that are merely "mostly" band-limited. A signal with a small component above $f_s/2$ is still aliased, and the error is not proportional to that component's size in the way a filter's stop-band attenuation would suggest, because folding places it directly inside the band of interest. Anti-alias filtering before sampling is a requirement of the theorem's hypotheses, not an optional refinement.

Two smaller traps. The transform of $\mathrm{sinc}(at)$ is not $\mathrm{rect}(f/a)$ but $\frac{1}{|a|}\mathrm{rect}(f/a)$, by the scaling rule above. And $\mathrm{sinc}(t)=0$ at every non-zero integer does not mean the function is zero except at isolated points; it decays as $1/(\pi|t|)$ and has non-zero area over every interval, which is why it can interpolate rather than merely mark the sample positions.

## Summary

The sampling function is the inverse transform of a unit rectangle, equals 1 at the origin and 0 at every other integer, and has unit energy and unit integral. Sampling a signal replicates its spectrum at multiples of the sampling rate; when the spectrum fits below half that rate, the copies separate and the signal is recovered by the sinc interpolation sum. When it does not fit, the overlapping copies carry high frequencies into the low band, and the samples describe a different signal exactly.
