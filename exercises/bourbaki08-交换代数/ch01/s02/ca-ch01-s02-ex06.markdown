## 题面

**第 6 题** ¶

设 A 是环，M 是左 A-模。正合序列

$$
\mathrm{L} _ {n} \rightarrow \mathrm{L} _ {n - 1} \rightarrow \dots \rightarrow \mathrm{L} _ {1} \rightarrow \mathrm{L} _ {0} \rightarrow \mathrm{M} \rightarrow 0
$$

其中 $L_{i}$ 是自由左 A-模（ $0 \leqslant i \leqslant n$ ），称为 M 的长度为 n 的表示或 M 的 n-表示。若所有 $L_{i}$ 都是有限生成的自由模，则称该表示为有限表示。

若 M 是有限生成的左 A-模，用 $\lambda(M)$ 表示一个上确界（有限的或 $+\infty$ ），即整数 $n \geqslant 0$ （M 对之有有限 $n$ -表示）的上确界。若 M 不是有限生成的，则置 $\lambda(M) = -1$ 。

**(a)** 设 $0 \to \mathbf{P} \to \mathbf{N} \to \mathbf{M} \to 0$ 是左 A-模的正合序列。则 $\lambda(\mathbf{N}) \geqslant \inf(\lambda(\mathbf{P}), \lambda(\mathbf{M}))$ 。（从两个 $n$ -表示——分别属于 $\mathbf{P}$ 与 $\mathbf{M}$ ——出发，利用 §1 习题 5 为 $\mathbf{N}$ 导出一个表示。）

**(b)** 设 $M_{n} \xrightarrow{u_{n}} M_{n-1} \rightarrow \cdots \rightarrow M_{0} \xrightarrow{u_{0}} M \rightarrow 0$ 是 M 的有限 n-表示；证明：若 $\lambda(M) > n$ ，则 $\operatorname{Ker}(u_{n})$ 是有限生成的 A-模。（设

$$
\mathrm{L} _ {n + 1} \xrightarrow {v _ {n + 1}} \mathrm{L} _ {n} \longrightarrow \dots \longrightarrow \mathrm{L} _ {2} \xrightarrow {v _ {2}} \mathrm{L} _ {1} \xrightarrow {v _ {1}} \mathrm{L} _ {0} \xrightarrow {v _ {0}} \mathrm{M} \longrightarrow 0
$$

是一个有限 $(n + 1)$ -表示——它属于 $\mathbf{M}$ ；令 $\mathbf{P} = \operatorname{Ker}(v_0)$ ，使存在一个 $n$ -表示，属于 $\mathbf{P}$ ：

$$
\mathrm{L} _ {n + 1} \xrightarrow {v _ {n + 1}} \mathrm{L} _ {n} \longrightarrow \dots \longrightarrow \mathrm{L} _ {2} \xrightarrow {v _ {2}} \mathrm{L} _ {1} \xrightarrow {v _ {1}} \mathrm{P} \longrightarrow 0.
$$

把 (a) 的方法应用于正合序列 $0 \rightarrow P \rightarrow L_{0} \rightarrow M \rightarrow 0$ ，得到一个正合序列

$$
\mathrm{M} _ {n} \oplus \mathrm{L} _ {n + 1} \xrightarrow {w _ {n}} \mathrm{M} _ {n - 1} \oplus \mathrm{L} _ {n} \xrightarrow {w _ {n - 1}} \dots \xrightarrow {w _ {1}} \mathrm{M} _ {0} \oplus \mathrm{L} _ {1} \xrightarrow {w _ {0}} \mathrm{L} _ {0} \longrightarrow 0
$$

以及正合序列 $0 \to \operatorname{Ker}(v_{i+1}) \to \operatorname{Ker}(w_i) \to \operatorname{Ker}(u_i) \to 0$ （§1 第 4 目，命题 2）。最后注意 $\operatorname{Ker}(w_i)$ 是 $\mathbf{M}_i \oplus \mathbf{L}_{i+1}$ 的直因子。

**(c)** 证明在 (a) 的假设下

$$
\lambda (\mathbf {M}) \geqslant \inf (\lambda (\mathbf {N}), \lambda (\mathbf {P}) + 1).
$$

（若 $n \leqslant \inf(\lambda(N), \lambda(P) + 1)$ ，则对 $n$ 用归纳法并如 (a) 中那样论证且利用 (b)，证明 $\lambda(M) \geqslant n$ 。）

**(d)** 证明在 (a) 的假设下

$$
\lambda (\mathrm{P}) \geqslant \inf (\lambda (\mathrm{N}), \lambda (\mathrm{M}) - 1).
$$

（与 (c) 中方法相同。）由此推出：若 $\lambda(N) = +\infty$ ，则 $\lambda(M) = \lambda(P) + 1$ 。

**(e)** 由 (a)、(c) 与 (d) 推出：若 $\mathbf{N} = \mathbf{M} \oplus \mathbf{P}$ ，则

$$
\lambda (\mathbf {N}) = \inf (\lambda (\mathbf {M}), \lambda (\mathbf {P})).
$$

特别地，为使 N 有有限表示，必须且只需 M 与 P 也都有有限表示。

**(f)** 设 $N_{1}$ 、 $N_{2}$ 是 A-模 M 的两个子模。假设 $N_{1}$ 与 $N_{2}$ 都有有限表示。为使 $N_{1} + N_{2}$ 有有限表示，必须且只需 $N_{1} \cap N_{2}$ 是有限生成的。

## 解答

---
