## 题面

**第 4 题**

**(a)** 给出正合序列的一个例子

$$
0 \rightarrow \mathrm{E} ^ {\prime} \rightarrow \mathrm{E} \rightarrow \mathrm{E} ^ {\prime \prime} \rightarrow 0
$$

它不分裂，且它的所有项都是平坦模（参看《代数学》第七章 §3 习题 8 (b)）。

**(b)** 由 (a) 导出正合序列的一个例子

$$
0 \rightarrow \mathrm{E} ^ {\prime} \rightarrow \mathrm{E} \rightarrow \mathrm{E} ^ {\prime \prime} \rightarrow 0
$$

它不分裂，且它的各项都是非平坦的右 A-模，使得对每个左 A-模 F，序列

$$
0 \rightarrow \mathrm{E} ^ {\prime} \otimes \mathrm{F} \rightarrow \mathrm{E} \otimes \mathrm{F} \rightarrow \mathrm{E} ^ {\prime \prime} \otimes \mathrm{F} \rightarrow 0
$$

是正合的（利用第 1 目的引理 2）。

## 解答

**(a)** 取自由交换群 $L=\bigoplus_{n\ge0}\mathbb Z e_n$，用
$$
0\longrightarrow L\xrightarrow{e_n\mapsto e_n-2e_{n+1}}L
\xrightarrow{e_n\mapsto2^{-n}}\mathbb Z[1/2]\longrightarrow0 .
$$
首箭头单射，可看有限组合中最末下标的系数；其余正合由关系 $e_n=2e_{n+1}$ 可将任一有限和归约至单一下标验证。各项平坦，因它们无挠而 $\mathbb Z$ 为主理想整环。任一从 $\mathbb Z[1/2]$ 到 $L$ 的同态为零，因为像落在 $\bigcap_n 2^nL=0$，故末箭头无截面。

**(b)** 把上列与以 $T=\mathbb Z/2$ 构成的分裂正合列 $0\to T\to T\oplus T\to T\to0$ 作直和。每项含非平坦的直因子 $T$，故皆非平坦；若直和列分裂，对第一列取自然投影和嵌入便会使第一列分裂。第一列因末项平坦，在与任意模张量后仍短正合；第二列因分裂也如此，故其直和满足所求性质。

---
