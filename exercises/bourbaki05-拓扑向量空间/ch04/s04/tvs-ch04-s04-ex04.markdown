## 题面

设 E 与 F 是两个 Hausdorff 局部凸空间，u 是从 E 到 F 中的一个连续线性映射，M 是 E 的一个处处稠密的向量子空间。证明：若 u 在 M 上的限制是从 M 到 F 中的一个严格态射，则 u 是从 E 到 F 中的一个严格态射（利用 IV, 第 27 页的命题 2）。若此外还有 $u(\mathbf{M}) = \mathbf{F}$ ，证明：对 E 中 0 的每个开的、凸且均衡的邻域 V，$u(\mathbf{V})$ 都属于 $\overline{u(\mathbf{V} \cap \mathbf{M})}$ 的内部。

## 解答

给 $E$ 的零邻域 $U$，取开零邻域 $D$ 使 $D+D\subset U$。由 $u|_M$ 严格，存在 $F$ 的开零邻域 $W$ 使 $W\cap u(M)\subset u(D\cap M)$。给 $y=u(x)\in W\cap u(E)$，由 $M$ 稠密、$W$ 开及 $u$ 连续，可取 $m\in M$ 使 $x-m\in D$ 且 $u(m)\in W$。再取 $m'\in M\cap D$ 使 $u(m')=u(m)$。于是 $y=u(x-m+m')\in u(U)$。所以 $u(U)$ 含有 $u(E)$ 的相对零邻域，这就是严格性。

若 $u(M)=F$，所证严格性使 $u$ 成为开映射。对开邻域 $V$，$M\cap V$ 在 $V$ 稠密，连续性给 $u(V)\subset\overline{u(M\cap V)}$。由于 $u(V)$ 自身开，它包含于该闭包的内部。

---
