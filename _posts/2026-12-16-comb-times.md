---
title: How many times do you need to comb your hair?
date: 2026-12-16 19:25:30 -0800
categories:
  - math
tags:
  - combinatorics
  - probability
layout: post
excerpt: >
  In this crude model of combing hair, each operation done at a place in a permutation
  eliminates each inversion on separate sides of the place.
  Doing this operation at random places eventually makes the permutation an identity.
  With simple calculations, one can get the expectaion value of inversion number
  after $k$ operations,
  and one can get the expected number of operations for the permutation to become identity.
---

## Introduction

If you do not get a [haircut]({% post_url 2023-01-18-hair-growth %}) for a long time,
your hair will grow very long, and you will probably comb it often.
Then one may wonder how many times one needs to comb one's hair to make it neat.
Here I present a crude model for it.

## Model

In this article, interval notations $\b{a,b}$, $\left[a,b\right)$, etc. only contain integers.

<!--
#!/usr/bin/env ruby

c = ARGV.shift.to_i
a = ARGV.map &:to_i
n = a.length
abort 'Invalid permutation' unless a.sort == (0...n).to_a
abort 'Invalid threshold' unless (0..n).cover? c

SPACING = 64
MARGIN = 64
DURATION = 1.5
INTER_CYCLE = 1.0
WIDTH = MARGIN * 2 + SPACING * [n - 1, 0].max
HEIGHT = 256

def x(j) = MARGIN + SPACING * j
def curve(x1, x2) = "M #{x1} #{MARGIN} C #{x1} #{HEIGHT/2}, #{x2} #{HEIGHT/2}, #{x2} #{HEIGHT - MARGIN}"
def animate(attribute, from, to) = <<~SVG
	<animate attributeName="#{attribute}"
		values="#{from};#{from};#{to};#{to}"
		dur="#{DURATION + INTER_CYCLE}s"
		calcMode="spline"
		keyTimes="0;#{1.0 / (DURATION+INTER_CYCLE)};#{(DURATION+INTER_CYCLE/2) / (DURATION+INTER_CYCLE)};1"
		keySplines="0 0 1 1;0.4 0 0.6 1;0 0 1 1"
		repeatCount="indefinite" />
SVG

old_pos = a.each_with_index.to_h
new_pos = a.partition { it < c }.flatten.each_with_index.to_h

puts <<~SVG
	<svg xmlns="http://www.w3.org/2000/svg"
		width="#{WIDTH}" height="#{HEIGHT}"
		viewBox="0 0 #{WIDTH} #{HEIGHT}">
		<style>
			text {
				font-family: monospace;
				font-size: #{MARGIN / 2}px;
				text-anchor: middle;
				fill: black;
			}
			path, line {
				fill: none;
				stroke: black;
				stroke-width: 2;
				stroke-linecap: round;
			}
		</style>
SVG
cx = x c - 0.5
puts <<~SVG
	<line x1="#{cx}" y1="0"
		x2="#{cx}" y2="#{MARGIN}"
		stroke-dasharray="4">
		#{animate 'y2', MARGIN, HEIGHT}
	</line>
SVG
n.times { puts %(<text x="#{x it}" y="#{MARGIN * 3/4}">#{it}</text>) }
n.times do |v|
	top = x v
	from = x old_pos[v]
	to = x new_pos[v]
	puts <<~SVG
		<path d="#{curve top, from}">
			#{animate 'd', curve(top, from), curve(top, to)}
		</path>
		<text x="#{from}" y="#{HEIGHT - MARGIN/4}">#{v}#{animate 'x', from, to}</text>
	SVG
end
puts '</svg>'
-->

For a permutation $A$ of $\left[0,n\right)$, define the comb operation at a place $C\in\b{0,n}$ as follows:
if we represent permutations as sequences (the $j$th element of $A$ is $\fc Aj$),
then the permutation after the operation is the concatenation
of the subsequence of $A$ consisting of elements in $\left[0,C\right)$
and the subsequence of $A$ consisting of elements in $\left[C,n\right)$.

![An example of the comb operation at $C=3$ for $A=\p{1,5,3,0,2,4}$.]({{page.figure}}transition.svg){.dark-adaptive}

Now, suppose that we start with $A_0$ being a random permutation of $\left[0,n\right)$
(uniformly distributed over all $n!$ permutations).
For each $A_k$, we choose a random place $C_k$ uniformly and independently from $\b{0,n}$,
and then let $A_{k+1}$ be the permutation after the comb operation at $C_k$ for $A_k$.

You may think this model is too crude because there is more than only one tooth in a comb,
but after the first combing with multiple theeth,
the hair is separated into "buckets" with sizes determined by the spacing between teeth,
and then this model can be applied to each bucket separately.

## Number of comb operations before full sorting

Let
$$T\ceq\min\set{k\in\left[0,\infty\right)}{A_k=\mrm{id}_{\left[0,n\right)}}$$
be the number of comb operations before the permutation becomes identity,
i.e., the sequence becomes sorted.
A natural question to ask is what its distribution is.

For each $j\in\p{0,n}$, if $j$ occurs before $j-1$ in the sequence $A_0$
(i.e., $\fc{A_0^{-1}}j<\fc{A_0^{-1}}{j-1}$), then this inversion disappears precisely when a comb operation selects $C_k=j$.
Correcting every such inversion is sufficient to sort the entire sequence.
Denote
$$D\ceq\v{\set{j\in\p{0,n}}{\fc{A_0^{-1}}j<\fc{A_0^{-1}}{j-1}}}$$
be the number of such inversions.
Because $A_0^{-1}$ is a random permutation uniformly picked from all possible permutations,
by the combinatorial definition of [Eulerian numbers](https://en.wikipedia.org/wiki/Eulerian_number),
we have
$$\opc{Pr}{D=d}=\fr1{n!}\abinom nd,$$
where $\abinom nd$ denotes an Eulerian number.

For fixed $D=d$, the problem reduces to a problem similar to the
[coupon collector's problem](https://en.wikipedia.org/wiki/Coupon_collector%27s_problem),
but instead of requiring collecting all $n+1$ coupons, only $d$ of them are wanted.
We have ([Anceaume et al., 2015](https://doi.org/10.1239/jap/1437658606))
$$\opc{Pr}{T\le t\;\middle|\;D=d}=\sum_{j=0}^d\p{-1}^j\binom dj\p{1-\fr j{n+1}}^t.$$
Contract it with the distribution of $D$ to get
$$\opc{Pr}{T\le t}=\fr1{n!}\sum_{d=0}^n\abinom nd\sum_{j=0}^d\p{-1}^j\binom dj\p{1-\fr j{n+1}}^t.$$
Switching order for the nested sums and noticing the identity
$$\sum_{d=j}^n\abinom nd\binom dj=\p{n-j}!\Bbinom n{n-j},$$
we have
$$\opc{Pr}{T\le t}=\sum_{j=0}^n\fr{\p{-1}^j}{j!}\binom nj^{-1}\Bbinom n{n-j}\p{1-\fr j{n+1}}^t,$$
where $\Bbinom n{n-j}$ denotes
[Stirling numbers of the second kind](https://en.wikipedia.org/wiki/Stirling_numbers_of_the_second_kind).

<details><summary>Justification of the identity</summary>

The left-hand side counts permutations of $\left[0,n\right)$ with $j$ marked descents.
Each marked descent joins two adjacent elements into one strictly decreasing block,
so the marked $j$ descents divides the permutation into $n-j$ nonempty decreasing blocks.
Conversely, any partition of a permutation of $\left[0,n\right)$ into $n-j$ nonempty blocks
uniquely determines a permutation with $j$ marked descents by arranging each block in decreasing order.
By the comabintorial definition of Stirling numbers of the second kind,
there are $\Bbinom n{n-j}$ ways of partitioning $n$ elements into $n-j$ nonempty blocks,
and there are $\p{n-j}!$ ways to order those blocks.

</details>

We always have $\opc{Pr}{T=0}=1/n!$. For $t>0$, we have the following table for $\opc{Pr}{T=t}$:
$$\begin{array}{ll}
n&\opc{Pr}{T=t>0}\\
\hline
0&0\\
1&0\\
2&\fr14\p{\fr23}^t\\
3&-\fr16\p{\fr12}^t+\fr13\p{\fr34}^t\\
4&\fr1{16}\p{\fr25}^t-\fr7{18}\p{\fr35}^t+\fr38\p{\fr45}^t\\
5&-\fr1{60}\p{\fr13}^t+\fr14\p{\fr12}^t-\fr58\p{\fr23}^t+\fr25\p{\fr56}^t\\
&\vdots
\end{array}$$
For large $t$, it has a tail of geometric distribution.

If one is only interested in the expectation value $\bopc ET$, there is an easy way to get it.
In the generalized coupon collector's problem where only $d$ out of $n+1$ coupons are wanted,
the probability that a random coupon is desired is $d/\p{n+1}$ when no desired coupons have been gotten yet,
so the waiting time of the $0$th desired coupon is $\p{n+1}/d$.
Similarly, the waiting time of the $l$th desired coupon is $\p{n+1}/\p{d-l}$, so
$$\bopc E{T\;\middle|\;D=d}=\p{n+1}H_d,$$
where $H_d$ is the $d$th harmonic number.
Contract it with the distribution of $D$ to get
$$\bopc ET=\fr{n+1}{n!}\sum_{d=1}^n\abinom ndH_d.$$
Interestingly, as $n\to\infty$, we have $\bopc ET=\fc\Tht{n\ln n}$, matching the time complexity
of usual comparison-based sorting algorithms.

## Inversion number after $k$ comb operations

A quantitative indicator of how well a sequence is ordered is the
[inversion number](https://en.wikipedia.org/wiki/Inversion_(discrete_mathematics)#Inversion_number).
A natural question to ask is then what the expectation value of $\bopc E{\opn{inv}A_k}$ the inversion number is.

Let $0\le j_1<j_2<n$. If $\fc{A_k}{j_1}>\fc{A_k}{j_2}$,
then this inversion is corrected by the comb operation at $C_k$ if $j_1<C_k\le j_2$.
Therefore, the probability that this inversion survives $k$ comb operations is $\p{1-\p{j_2-j_1}/\p{n+1}}^k$.
The probability that they initially form an inversion in $A_0$ is $1/2$.
Therefore,
$$\bopc E{\opn{inv}A_k}=\fr12\sum_{0\le j_1<j_2<n}\p{1-\fr{j_2-j_1}{n+1}}^k.$$
Group the summands by $r\ceq j_2-j_1$, and there are $n-r$ of them for each $r$. Therefore,
$$\bopc E{\opn{inv}A_k}=\fr1{2\p{n+1}^k}\sum_{r=1}^{n-1}\p{n-r}\p{n+1-r}^k
=\fr1{2\p{n+1}^k}\sum_{s=1}^n\p{s^{k+1}-s^k}.$$
For large $k$, it decays geometrically.

One may also seed an expression for the probability distribution of $\opn{inv}A_k$,
but it cannot be expressed in a closed (enough) form to make it illuminating, so I omit it.
