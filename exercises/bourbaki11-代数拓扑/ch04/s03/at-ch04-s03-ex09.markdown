## 题面

设 G 是连通李群，$(\widetilde{\mathbf{G}}, q)$ 是 G 的万有覆叠，$\widetilde{e}$ 是 $\widetilde{G}$ 的单位元。设 H 是 G 的闭连通子群；记 $i: H \to G$ 为典范注入，$p: G \to G/H$ 为典范满射。

**a)** 令 $H_{1}$ 为 $\overline{q}^{-1}(H)$ 的单位分支，令 $q_{1}\colon\widetilde{\mathrm{G}}/\mathrm{H}_{1}\to\mathrm{G}/\mathrm{H}$ 为 q 通过取商诱导的映射。证明 $q_{1}$ 使 $\widetilde{G}/H_{1}$ 成为 G/H 的覆叠，且其在 $p(e)$ 上的纤维同构于 $\pi_{1}(\mathrm{G}/\mathrm{H},p(e))$。

**b)** 推出存在群的正合序列

$$
\pi_ {1} (\mathrm{H} _ {1}, \widetilde {e}) \xrightarrow {q _ {*}} \pi_ {1} (\mathrm{H}, e) \xrightarrow {i _ {*}} \pi_ {1} (\mathrm{G}, e) \xrightarrow {p _ {*}} \pi_ {1} (\mathrm{G} / \mathrm{H}, p (e)).
$$

## 解答

记 $L=q^{-1}(H)$，它是 $\widetilde G$ 的闭李子群。

**a)** $H_1=L^0$ 是 $L$ 中开闭正规子群，$L/H_1$ 离散。$G/H$ 也可识别为 $\widetilde G/L$：$q$ 满射且开，并且两个等价关系经 $q$ 对应。由局部截面定理，$\widetilde G\to\widetilde G/L$ 是局部平凡主 $L$ 丛。按右乘 $H_1$ 取商，在这些局部平凡化下得到 $U\times(L/H_1)\to U$，所以 $q_1$ 为覆叠。其总空间 $\widetilde G/H_1$ 道路单连通，由第 8 题对连通的 $H_1$ 应用即可，故 $q_1$ 是普遍覆叠。单位陪集上的纤维即 $L/H_1$，通过从单位出发的提升的终点（取逆以配合右陪集与道路乘法）识别为 $\pi_1(G/H,p(e))$。

**b)** $q|_{H_1}:H_1\to H$ 是覆叠：将 $q$ 限制到 $L$ 是覆叠，且因 $H$ 连通，每条从 $e$ 出发的道路在 $L$ 的提升都留在 $H_1$，故分支覆叠满射。一个 $H$ 中的圈在 $G$ 中零伦，当且仅当其在 $\widetilde G$ 中从 $\widetilde e$ 出发的提升闭合。这条提升在 $H_1$ 中，故此条件等价于类在 $q_*\pi_1(H_1)$ 中，即 $\ker i_*=\operatorname{im}q_*$。

$\operatorname{im}i_*\subseteq\ker p_*$ 显然。对 $G$ 中的圈 $c$，若其投影在 $G/H$ 中零伦，把零伦经主 $H$ 丛的同伦提升性质提升。可要求每一横截道路从 $e$ 出发：用在 $H$ 中连续变化的初点的逆右乘校正。因各投影是基于 $p(e)$ 的圈，提升的终点在 $H$，并随同伦参数给 $H$ 内道路。最终的提升是一条全在 $H$ 中的道路。将终点轨迹沿同伦参数适当反向接到每个提升之后，就得到原圈与一条全在 $H$ 中的圈之间的端点固定同伦。因此 $\ker p_*=\operatorname{im}i_*$。也可直接用局部平凡主丛的同伦长正合列得到这一步。

---
