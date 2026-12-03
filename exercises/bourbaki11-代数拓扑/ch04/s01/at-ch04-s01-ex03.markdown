## 题面

设 X 是一个拓扑空间，x 是 X 的一个点。

设 R 是 X 的覆盖范畴，E 是集合范畴（cf. II, p. 160, example 2）。

**a)** 假设对于 R 的每个对象 E，E 这个 X 的覆盖的纤维 $E_{x}$ 是 E 的一个对象；于是置 $\Phi_{x}(\mathrm{E}) = \mathrm{E}_{x}$。对于 R 中作为对象的 B 的覆盖之间的每个态射 $f: E' \to E$，记 $\Phi_{x}(f)$ 为 f 在纤维上诱导的从 $E'_{x}$ 到 $E_{x}$ 的映射。证明 $\Phi_{x}$ 是从范畴 R 到范畴 E 的函子。

**b)** 令 $\mathrm{G}(x)$ 为由族 $\varphi = (\varphi_{\mathrm{E}})$ 构成的集合，其中对于 R 的每个对象 E，$\varphi_{E}$ 是集合 $\Phi_{x}(\mathrm{E})$ 的一个置换，并且对于 R 的每个箭头 $f: E' \to E$，有 $f_{*} \circ \varphi_{E'} = \varphi_{E} \circ f_{*}$（“函子 $\Phi_{x}$ 的自同构”）。

由关系 $\varphi \cdot \psi = (\varphi_{\mathrm{E}} \circ \psi_{\mathrm{E}})$ 对于 $\varphi, \psi \in \mathrm{G}(x)$，赋予集合 $\mathrm{G}(x)$ 群结构。对于 $\mathcal{R}$ 的每个对象 E，记 $\mathrm{G}(x)_{\mathrm{E}}$ 为所有 $\varphi \in \mathrm{G}(x)$ 且满足 $\varphi_{\mathrm{E}} = \mathrm{Id}_{\Phi_x(\mathrm{E})}$ 的元素所成的集合；它是 $\mathrm{G}(x)$ 的子群。

**c)** 证明存在 $\mathrm{G}(x)$ 上唯一的拓扑群结构，使得各群 $\mathrm{G}(x)_{\mathrm{E}}$ 在单位元处构成邻域基。

**d)** 设 T 是 X 的单连通子空间。若 x 和 y 是 T 的点，则拓扑群 $\mathrm{G}(x)$ 和 $\mathrm{G}(y)$ 同构。

**e)** 证明道路的提升定义了从 $\pi_{1}(X,x)$ 到 $G(x)$ 的连续群同态。这个同态不必是满射（exerc. 1; I, p. 146, exerc. 6），也不必是单射（exerc. 2）。若 X 可解圈，且 X 的每个连通覆盖都同构于 R 的一个对象，则它是一个同构。

## 解答

---
