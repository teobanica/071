# The Pinzari-Roberts construction and type III factors

**Banica 2.1 and Codex 6.3** (December 2026)

This repository contains the 38-page preprint and its LaTeX source.

## Summary

At index $5$ every $\mathrm{II}_1$ subfactor can be obtained from an action of the quantum permutation group of $5$ points. What can we permute at index $9/2$?

Let us first count the $5$ points. On $\mathbb C^5$ with the uniform probability measure, multiplication satisfies $mm^*=5\,id$. For a finite index subfactor $A\subset B$, multiplication over $A$ gives $mm^*=[B:A]\,id$.

Now take $D=M_2(\mathbb C)$ with the state $\psi(x)=r_1x_{11}+r_2x_{22}$. For multiplication on $L^2(D,\psi)$ we have

$$
mm^*=\left(\frac1{r_1}+\frac1{r_2}\right)id.
$$

Thus our $9/2$ points are $2$ by $2$ matrices with weights $2/3,1/3$ on the diagonal, since $3/2+3=9/2$.

## Recovering the subfactor

For any index $N>4$ we keep the matrices of size $2$ and vary the state. Writing $q^2=r_2/r_1$ with $0<q<1$, we obtain

$$
N=(q+q^{-1})^2,\qquad G=SO_3^q,
$$

where $G$ is the quantum automorphism group of $(D,\psi)$. Theorem A recovers the inclusion and its trace preserving expectation from a left action of $G$ on a von Neumann algebra $P$, unique up to conjugacy.

$$
A=P^G,\qquad B=D\mathbin{\Box}_G P,\qquad E_A=(\psi\otimes id)|_B.
$$

Theorem B identifies $P$ as a factor of type $\mathrm{III}_{q^2}$. When $A$ and $B$ are hyperfinite, $P$ is the Powers factor $R_{q^2}$.

## What does the Pinzari-Roberts action remember?

The relative commutant $K=A'\cap P$ carries an action of $G$ and an action of its discrete dual. Together they determine the standard invariant. Keeping only the compact action gives the rooted weighted principal graph. Passing to the Pinzari-Roberts action gives the rooted weighted graph of $MM^t$, where $M$ is the principal graph matrix from even to odd vertices.

Each step loses information, already for irreducible finite depth subfactors of $R$.

## Temperley-Lieb subfactors of R

Minimal actions correspond to subfactors with principal graph $A_\infty$. By inserting a quantum permutation square at each step of the Wan-Wu construction, we obtain such a subfactor of the hyperfinite $\mathrm{II}_1$ factor $R$ at every real index $N\geq 27$.

## Contents

- [071.pdf](071.pdf) - preprint.
- [071.tex](071.tex) - self-contained LaTeX source.
