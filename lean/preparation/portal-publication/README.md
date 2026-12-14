# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Graham weighted binary splits for every positive integer

## Original statement

    For a positive integer $n$, let $P(n)$ mean that there exist an integer $t\ge 2$ and pairwise distinct positive integers $a_1,\ldots,a_t$ satisfying
    $$\frac{n}{2^n}=\sum_{k=1}^t \frac{a_k}{2^{a_k}}.$$
    Does $P(n)$ hold for every positive integer $n$?

## Source or original work

    Erdős and Graham, Old and New Problems and Results in Combinatorial Number Theory, 1980, printed page 63. Erdős’s 1975 article asks a related question for every integer, with all summation indices strictly larger than the input.

## Definitions and assumptions

    Take $n,t,a_1,\ldots,a_t$ to be positive integers. The sum is an equality in $\mathbb{Q}$.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: 1980 monograph, printed page 63, question “For all n?” following the finite sum. The related 1975 formulation asks about every integer with the summation indices strictly larger than the input.

Erdős gave an early formulation. Tengely, Ulas and Zygadło verified a finite range. Linmiao Xu verified the range through ten thousand in Lean.

Previous manuscript commit: `ee8190c50d7f9476fcd222a8122795c4e7dd6cb9`

## 中文题名

Erdős–Graham 问题：每个正整数的加权二进制拆分

## 中文题面

对正整数 $n$，设 $P(n)$ 表示存在整数 $t\ge 2$ 和两两不同的正整数 $a_1,\ldots,a_t$，使得
$$\frac{n}{2^n}=\sum_{k=1}^t \frac{a_k}{2^{a_k}}.$$
是否每个正整数 $n$ 都满足 $P(n)$？

## 中文假设

$n,t,a_1,\ldots,a_t$ 都是正整数。等式在有理数域 $\mathbb{Q}$ 中成立。

## 中文来源说明

Erdős 与 Graham，《组合数论中的新旧问题和结果》，1980 年，印刷第 63 页。 Erdős 1975 年论文中的相关问法写的是每个整数，并要求右边每个求和下标都大于输入。

## Mathematical value

The target allows a proof for all positive integers or a counterexample among them.

## 中文价值说明

目标允许证明所有正整数都满足条件，也允许用一个正整数反例否证。
