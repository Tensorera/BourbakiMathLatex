## 题面

**第 30 题**

设 $G$ 是紧连通复李群, 因而形如 $\mathbf{C}^n / D$, 其中 D 是 $D$$\mathbf{C}^n$ 的秩为 $2n$ 的离散子群.

**(a)** 证明 G 上每个全纯 1 次微分形式 $\omega$ 都是不变的. (令 $\pi: \mathbf{C}^n \to \mathbf{G}$ 为典范态射. 令 $\zeta_1, \ldots, \zeta_n$ 为 $\mathbf{C}^n$ 上的坐标函数. 则 $\pi^*(\omega)$ 形如 $\sum_j a_j d\zeta_{j}$, 其中 $a_j$ 是 $\mathbf{C}^n$ 上在 D 下不变的全纯函数, 因而是常数.)

**(b)** 令 $G' = C^{n}/D'$, 其中 $D'$ 是 $C^{n}$ 的秩为 2n 的离散子群. 证明每个解析流形同构 $u: G \to G'$ 都具有形式 $s \mapsto v(s) + a'$, 其中 v 是李群同构且 $a' \in G'$. (令 $\pi': C^{n} \to G'$ 为典范态射. 存在解析流形同构 $\tilde{u}: C^{n} \to C^{n}$, 使 $u \circ \pi' \circ \tilde{u}$. 对 G' 上的每个全纯 1 次微分形式 $\omega'$, $G'$$u^*(\pi^*(\omega'))$ 是 $C^{n}$ 上的 1-形式, 根据 (a) 在平移下不变. 推出 $\tilde{u}$ 是仿射映射.)

## 解答

**(a)** 将 $\omega$ 拉回 $\mathbb C^n$，写为 $\sum_j a_j(z)\,dz_j$。因为 $\pi(z+d)=\pi(z)$ 对 $d\in D$ 成立，$a_j$ 都为 $D$-周期全纯函数，故下沉为紧连通 $G$ 上的全纯函数。由最大模原理它们常值，所以这些形式在平移下不变，因而原形式也不变。

**(b)** 覆叠提升的正确关系是 $\pi'\circ\tilde u=u\circ\pi$。因两覆盖的源 $\mathbb C^n$ 都单连通，$u$ 和 $u^{-1}$ 可提升，选相容基点后互为逆，并由覆盖的局部全纯性知 $\tilde u$ 是全纯同构。目标的坐标微分 $dz_j'$ 都从 $G'$ 的不变形式下降所得。用 (a) 于 $u^*$ 后再提升，得 $d(\tilde u_j)$ 都具有常系数，故 $\tilde u(z)=Tz+b$，且 $T$ 为可逆复线性映射。从覆叠等式对任意 $d\in D$ 得 $Td\in D'$，用逆提升得 $T D=D'$。因此 $T$ 下降为李群同构 $v$，$b$ 下降为 $a'$，原映射即 $s\mapsto v(s)+a'$。

---
