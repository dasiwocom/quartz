1. Definition

The impulse function $\delta(t)$ is not an ordinary function but a limit. Take a rectangle of width $\varepsilon$ and height $1/\varepsilon$, so that its area is always 1, and let $\varepsilon\to0$. The rectangle becomes infinitely narrow and infinitely tall while keeping unit area; this limit is $\delta(t)$. For this reason $\delta$ is understood through its area, not through the value it takes at a point.

Two properties follow at once. First, $\delta(t)=0$ for $t\neq0$. Second,

$$
\int_{-\infty}^{+\infty}\delta(t)\,\mathrm{d}t=1
$$

2. The sifting property

Inside an integral the impulse picks out the value of a function at one point:

$$
\int_{-\infty}^{+\infty}f(t)\,\delta(t-t_0)\,\mathrm{d}t=f(t_0)
$$

For instance

$$
\int_{-\infty}^{+\infty}(3t+1)\,\delta(t-2)\,\mathrm{d}t=3\times2+1=7
$$

No antiderivative is needed; the value of $f$ at $t_0=2$ is the whole answer. Every integral containing $\delta$ should be read this way, as an evaluation rather than an integration.

3. The scaling property

Let $a\neq0$ and set $u=at$, so that $\mathrm{d}u=a\,\mathrm{d}t$. For $a>0$,

$$
\int_{-\infty}^{+\infty}\delta(at)\,\mathrm{d}t=\frac{1}{a}\int_{-\infty}^{+\infty}\delta(u)\,\mathrm{d}u=\frac{1}{a}
$$

The integral equals $1/a$ rather than 1, which gives

$$
\delta(at)=\frac{1}{\left|a\right|}\delta(t)
$$

With $a=6$ this reads $\delta(6t)=\delta(t)/6$. The factor appears because multiplying the argument by $a$ compresses the time axis $a$ times; the spike becomes narrower and its area shrinks to $1/\left|a\right|$, so the coefficient $1/\left|a\right|$ is needed to restore unit area. For negative $a$ the limits of integration exchange and the absolute value takes care of the sign.

4. A general argument $g(t)$

When the argument is a function $g(t)$, three steps are required.

First solve $g(t)=0$ and list all zeros $t_i$. The impulses stand only where the argument vanishes, so the zeros are their locations and their number is the number of impulses.

Next evaluate $\left|g'(t_i)\right|$ at every zero. This quantity is the rate at which $g$ crosses zero, that is, the local compression factor of the time axis.

Finally write each impulse as $\delta(t-t_i)/\left|g'(t_i)\right|$ and add:

$$
\delta\big(g(t)\big)=\sum_i\frac{\delta(t-t_i)}{\left|g'(t_i)\right|}
$$

The formula comes from a tangent-line approximation near each zero, $g(t)\approx g'(t_i)(t-t_i)$. For $g(t)=t^2-9$ near $t=3$, taking $t=3.001$ gives $g=0.006001$ while $g'(3)=6$ and $6\times0.001=0.006$, so the approximation is accurate. Substituting it into the scaling property with $a=g'(t_i)$ yields

$$
\delta\big(g(t)\big)\approx\delta\big(g'(t_i)(t-t_i)\big)=\frac{1}{\left|g'(t_i)\right|}\delta(t-t_i)
$$

Each impulse therefore has area $1/\left|g'(t_i)\right|$, not 1. The derivation requires the zeros to be simple, that is, $g'(t_i)\neq0$.

5. A worked example

Evaluate

$$
\int_{-\infty}^{+\infty}\delta(t^2-9)\,\mathrm{d}t
$$

Here $g(t)=t^2-9$. The zeros satisfy $t^2-9=0$, giving $t=-3$ and $t=3$, so there are two impulses. Since $g'(t)=2t$,

$$
\left|g'(-3)\right|=6,\qquad\left|g'(3)\right|=6
$$

Hence

$$
\delta(t^2-9)=\frac{1}{6}\delta(t+3)+\frac{1}{6}\delta(t-3)
$$

and the integral is

$$
\int_{-\infty}^{+\infty}\delta(t^2-9)\,\mathrm{d}t=\frac{1}{6}+\frac{1}{6}=\frac{1}{3}
$$

A frequent mistake is to count the two zeros and write $1+1=2$. That answer treats $\left|g'\right|$ as 1, or equivalently assumes $\delta(t^2-9)=\delta(t+3)+\delta(t-3)$, and it differs from the correct value by a factor of six. The coefficient is exactly what the count alone misses.

6. Checking the result

For any $f(t)$,

$$
\int_{-\infty}^{+\infty}f(t)\,\delta(t^2-9)\,\mathrm{d}t=\frac{f(-3)+f(3)}{6}
$$

With $f(t)\equiv1$ the right side is $(1+1)/6=1/3$, matching the result above. With $f(t)=t^2$ it is $(9+9)/6=3$, which the left side must also give when computed directly. Such a check tests both the zeros and the coefficients at the same time.

7. Points that go wrong in practice

The coefficient is an absolute value, so at $t=-3$, where $g'=-6$, the factor is $1/6$ and not $-1/6$; an area cannot be negative. An expression such as $\delta(t^2-9)\big|_{t=3}$ has no meaning, because $\delta$ is not a function that can be evaluated at a point; only after the argument is reduced to $\delta(t-t_i)$ may a value be substituted. Zeros lying outside the interval of integration must be excluded, and a zero exactly on an endpoint counts as one half. If $g'$ also vanishes at a zero, the tangent approximation fails and the coefficient cannot be obtained by division. When a function multiplies the impulse, two factors are needed, the one from the derivative and the one from the function itself:

$$
\int_{-\infty}^{+\infty}f(t)\,\delta\big(g(t)\big)\,\mathrm{d}t=\sum_i\frac{f(t_i)}{\left|g'(t_i)\right|}
$$

For example $\displaystyle\int_{-\infty}^{+\infty}(t+2)\,\delta(t^2-1)\,\mathrm{d}t=\frac{(-1+2)+(1+2)}{2}=2$.

In short: solve the argument for its zeros, weight each impulse by $1/\left|g'(t_i)\right|$, and read an integral containing $\delta$ as a sum of areas at the impulse locations rather than as an antiderivative problem.
