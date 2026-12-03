## 题面

设 E 为具有 Banach 基 $(e_n)$ 的 Banach 空间（练习 14）；则存在唯一的序列 $(e_n')$ 在 E 的对偶 $E'$ 中，使每个 $x \in E$ 关于 Banach 基 $(e_n)$ 的表达式可写成 $x = \sum_{n=0}^{\infty} \langle x, e_n' \rangle e_n$ 。

**a)** 设 $\mathrm{F}_n$ 为 $\mathbf{E}$ 的由诸 $e_m$ （指标满足 $m \geqslant n$ ）生成的闭向量子空间。对每个 $x' \in \mathbf{E}'$ ，用 $\| x' \|_n$ 表示线性型 $x'$ 在 $\mathrm{F}_n$ 上的限制的范数。证明：为使 $(e_n')$ 是 $\mathbf{E}'$ 的 Banach 基，必要且充分的是对每个 $x' \in \mathbf{E}'$ ，序列 $(\| x' \|_n)$ 趋于 0。（考虑转置 ${}^t P_n$ 并估计范数 $\| {}^t P_n \cdot x' - x' \|$ 。）这时称 Banach 基 $(e_n)$ 为收缩的。

**b)** 假设 Banach 基 $(e_n)$ 是收缩的。证明对每个点 $x''$ （E 的双对偶 $\mathrm{E}''$ 的），和的序列 $\sum_{m=0}^{n} \langle e_m', x'' \rangle e_m$ 在 E 中有界（考虑转置 $t^t P_n$ ）

在 $\mathrm{E}''$ 中）。反之，对每个标量序列 $(a_{n})$ ，若和的序列 $\sum_{m=0}^{n} a_{m} e_{m}$

在 E 中有界，则存在唯一的 $x'' \in E''$ 使 $\langle e_{n}', x'' \rangle = a_{n}$ 对所有 n 成立（利用 $E''$ 中闭球关于拓扑 $\sigma(E'', E')$ 的紧性）。

**c)** E 中的 Banach 基 $(e_n)$ 称为完全的，如果对每个标量序列 $(a_n)$ ，当和的序列 $\sum_{m=0}^{n} a_m e_m$ 有界时，级数 $\sum_{n=0}^{\infty} a_n e_n$ 收敛。若 $(e_n)$ 是 E 的收缩基，则基 $(e_{n}^{\prime})$ （$E^{\prime}$ 的）是完全的（利用 $E^{\prime}$ 中闭球关于 $\sigma(\mathrm{E}^{\prime},\mathrm{E})$ 的紧性）。 d) 一般地，序列 $(e_{n}^{\prime})$ 是闭子空间 $F^{\prime}$ （即 E 的强对偶 $E^{\prime}$ 中由诸 $e_{n}^{\prime}$ 生成的闭子空间）的 Banach 基，且存在一个从 E 到强对偶 $F^{\prime\prime}$ （$F^{\prime}$ 的）中的单射连续线性映射 J，使 $\langle J.x,z^{\prime}\rangle=\langle x,z^{\prime}\rangle$ 对所有 $x\in E$ 和所有 $z^{\prime}\in F^{\prime}$ 成立。证明存在常数 K>0 使 $\|J.x\|\geqslant K.\|x\|$ ，且若基 $(e_{n})$ 是完全的，则 J 是从 E 到拓扑向量空间 $F^{\prime\prime}$ 上的同构。

**d)** 证明为使 $\mathbf{E}$ 自反，必要且充分的是基 $(e_n)$ 既收缩又完全（利用 $b$ ）。

## 解答

---
