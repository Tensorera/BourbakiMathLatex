## 题面

a) 设 A 为主理想整环，设 M 为可除 A-模（习题 3），并设 N 为挠 A-模。证明 $\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N} = 0$ 。

b) 设 M 和 N 为两个没有无限高度元素的 $\pi$ -准素模；证明 $M \otimes_{A} N$ 是循环子模的直和（利用 a) 以及习题 10，a)）。

## 解答

a) 每个简单张量 $m\otimes n$ 都为零：取非零 $a\in\operatorname{Ann}(n)$，由可除性取 $m=a m'$，于是 $m\otimes n=m'\otimes an=0$。

b) 取 $M$ 中由极大拟自由族生成的纯子模 $D$，由习题 10(a) 知 $M/D$ 可除。张量的右正合与 a) 给出 $D\otimes N\to M\otimes N$ 为满射。对循环直因子的每个 $\pi^r$ 阶，有 $(A/\pi^r A)\otimes N=N/\pi^rN$，后者有界，由习题 4(c) 是循环直和。为得到同构，注意 $D\otimes N\to M\otimes N$ 也为单射：$N$ 是其有限生成子模的滤过并，每个有限生成子模是有限个循环模的直和；与 $A/\pi^r A$ 张量后的单射正是 $D\cap\pi^rM=\pi^rD$，对滤过极限仍成立。故 $M\otimes N$ 是循环模的直和。

---
