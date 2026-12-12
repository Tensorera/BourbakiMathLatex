## 题面

**第 2 题**

设 K 是一个域，B 是以无限未定元系 $X_{i}$ （ $i \in N$ ）为未定元、系数在 K 中的多项式组成的环；设 b 是 B 的由诸乘积 $\mathbf{X}_i\mathbf{X}_j$ （ $i \neq j$ ）生成的理想，A 是商环 B/b，$\xi_i$ 是 $\mathbf{X}_i$ 模 b 所在的类（ $i \in \mathbb{N}$ ），p 是 A 的由诸 $\xi_i$ （其指标 $i \geqslant 1$ ）生成的理想（它是素的），u 是典范映射 A → A/p。证明 $u_p: \mathbf{A}_p \to (\mathbf{A}/\mathfrak{p})_p$ 是双射，但不存在 $f \in \mathbf{A} - \mathfrak{p}$ 使得 $u_f$ 是双射。

## 解答

$A/\mathfrak p=K[\xi_0]$，是整环，故 $\mathfrak p$ 素。因 $\xi_0\notin\mathfrak p$ 而 $\xi_0\xi_i=0$ 对 $i\ge1$ 成立，局部化后 $\mathfrak p A_\mathfrak p=0$，故 $u_\mathfrak p$ 双射。

取 $f=\xi_0$，已经有 $\mathfrak p A_f=0$，所以 $u_f$ 是双射。这反驳题面的最后一句。

若要得到题意中的局部化行为，可令不同生成元分别被彼此独立的元素消去。具体取
$$
A'=K[t_i,x_i:i\ge1]/(t_ix_i:i\ge1),\qquad \mathfrak p'=(x_i:i\ge1).
$$
商为 $K[t_i:i\ge1]$，且每个 $x_i$ 被 $t_i\notin\mathfrak p'$ 消去，所以 $u_{\mathfrak p'}$ 双射。对任意 $f\notin\mathfrak p'$，选一个 $f$ 未涉及的 $i$。将所有 $x_j$（$j\ne i$）和 $t_i$ 置零，得到以其余 $t_j$ 及 $x_i$ 为变量的整环商；在其中 $f$ 的像等于其模 $\mathfrak p'$ 的非零像，且 $x_i$ 的像非零。故没有 $f$ 的幂湮灭 $x_i$，从而 $u_f$ 不单射。

---
