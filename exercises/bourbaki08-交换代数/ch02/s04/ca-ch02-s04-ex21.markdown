## 题面

**第 21 题**

设 $(\mathbf{A}_{\alpha}, \phi_{\beta \alpha})$ 是环的一个正向系，其指标集是有向的，$\mathbf{A} = \varinjlim \mathbf{A}_{\alpha}$ ，而 $\phi_{\alpha}: \mathbf{A}_{\alpha} \to \mathbf{A}$ 是典范同态。若记 $\mathbf{X}_{\alpha} = \operatorname{Spec}(\mathbf{A}_{\alpha})$ ，则 $(\mathbf{X}_{\alpha}, {}^{a}\phi_{\beta \alpha})$ 是拓扑空间的一个逆向系，且若 $\mathbf{X} = \operatorname{Spec}(\mathbf{A})$ ，则诸 ${}^{a}\phi_{\alpha}: \mathbf{X} \to \mathbf{X}_{\alpha}$ 组成连续映射的一个逆向系。证明 $u = \varprojlim {}^{a}\phi_{\alpha}$ 是 $\mathbf{X}$ 到 $\varprojlim {}^{\infty}\mathbf{X}_{\alpha}$ 上的一个同胚。（首先证明

：若对所有 $\alpha$ ，$p_{\alpha}$ 是 $\mathbf{A}_{\alpha}$ 的一个素理想，使得 $p_{\alpha} = \phi_{\beta \alpha}^{-1}(p_{\beta})$ 对所有 $\alpha \leqslant \beta$ 成立，则 $p$ （诸 $\phi_{\alpha}(p_{\alpha})$ 的并）是 $\mathbf{A}$ 的一个素理想；反之，设 $p$ 是 $\mathbf{A}$ 的任意素理想，则它是诸 $\phi_{\alpha}(p_{\alpha})$ 的并，其中 $p_{\alpha} = \overline{\phi}_{\alpha}(p)$ 。最后，若 $f_{\alpha} \in \mathbf{A}_{\alpha}$ 且 $f = \phi_{\alpha}(f_{\alpha})$ ，则注意：关系 $p \in \mathbf{X}_f$ 等价于

$$
u (\mathfrak {p}) \in \overline {{\operatorname{pr}}} _ {\alpha} ^ {- 1} ((\mathrm{X} _ {\alpha}) _ {f _ {\alpha}}).
$$

## 解答

给定一族相容素理想 $\mathfrak p_\alpha$，对 $a=\phi_\alpha(a_\alpha)$ 定义 $a$ 属于 $\mathfrak p$ 当且仅当 $a_\alpha\in\mathfrak p_\alpha$。若换一个代表，两者在某个共同高指标的像相同，而收缩相容性保证成员关系不变。用共同高指标计算和、与任意元素的积以及素性，便知 $\mathfrak p$ 是真素理想。显然它恰是各 $\phi_\alpha(\mathfrak p_\alpha)$ 的并，其收缩逐一恢复原族。反过来任一 $\mathfrak p$ 由这些收缩恢复，因为 $A$ 的每个元素来自某一阶段。故典范映射双射。

对 $f=\phi_\alpha(f_\alpha)$，$D_A(f)$ 对应第 $\alpha$ 个投影对 $D_{A_\alpha}(f_\alpha)$ 的逆像。这类开集在谱上构成基；在逆极限中，有限多个此类坐标开条件可转到共同高指标并取乘积，所以也构成基。双射由此是同胚。

---
