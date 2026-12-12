## 题面

¶ a) 设 G 是一个局部紧交换群，H 是 G 的一个同构于 $\mathbf{R}^{p} \times \mathbf{T}^{q}$ 的子群，其中 $p, q$ 是 $\geqslant 0$ 的整数；再设 G/H 同构于 R 或 T 之一。证明 G 同构于 H 与一个同构于 G/H 的闭子群 L 的乘积。[应用第五章 § 3 习题 7 d)，得到 R 到 G 中的一个连续同态 $f$ ，使得 $f(\mathbf{R}) \subset \mathbf{H}$ ；由此构造另一个连续同态 $g: \mathbf{R} \to \mathbf{G}$ ，使得 $f(t) - g(t) \in \mathbf{H}$ 对一切 $t \in \mathbf{R}$ 成立，并且 $g(\mathbf{R}) \cap \mathbf{H} = \{e\}$ 。注意 $f(\mathbf{H})$ 是 R 的一个真闭子群，并且对 H 中每个元素 $z \neq e$ ，存在 R 到 H 中的一个连续同态 $u$ ，使得 $u(1) = z$ 。]

b) 设 G 是一个豪斯多夫交换拓扑群，H 是 G 的一个同构于 $R^{p} \times T^{q}$ 的闭子群，并设存在一个满射连续同态 $\varphi: R \to G/H$ 。证明存在连续同态 $f: R \to G$ ，使得 $f(\mathbf{R}) \cap \mathbf{H} = \{e\}$ 且 $\mathbf{G} = \mathbf{H}. f(\mathbf{R})$ 。[通过考虑给定拓扑与这样一个拓扑在 G 上的上确界——按该拓扑，o 的一个基本

邻域系由诸 $\overline{p}(\varphi(I))$ 组成，其中 $p:G\to G/H$ 是典范映射，I 取遍 R 中 o 的一个基本邻域系——化归为情形 a)；证明 G 在这个新拓扑中是局部紧的（参看第三章，§ 4，习题 10 e）。]

c) 给出一个例子，使得 $p$ 在 $f(\mathbf{R})$ 上的限制不是双连续的[参看 § 1，习题 2f）]。

## 解答

**(a)** 记商映射为 $\pi$，用加法记号。题面提示的目标是取得 $\pi f\ne0$ 的一参数群，若 $f(\mathbf R)\subset H$ 则达不到该目标。这里用 Gleason–Yamabe 定理的无小子群形式直接取得它。$H$ 及 $Q=G/H$ 都有一个不含非平凡子群的单位邻域。取 $G$ 的单位邻域 $U$，使 $U\cap H$ 和 $\pi(U)$ 分别包含于这两个小邻域。包含于 $U$ 的子群在 $Q$ 的像必平凡，因而它在 $H$ 中也必平凡。故 $G$ 无小子群。

若采用第二可数 Lie 群的定义，$G$ 也满足这一可数性。取一个固定紧单位邻域，逐次加入控制它与 $H$ 的交及控制商的闭邻域条件，得到交仅为单位元的递降紧邻域，因紧性它们构成可数局部基。再取相对紧开单位邻域 $V$；商 $Q$ 可用可数个 $\pi(V)$ 的平移覆盖，$H$ 又 $\sigma$ 紧，所以 $G$ 是可数个 $V+H$ 平移的并而 $\sigma$ 紧。每个基本邻域的平移覆盖遂有可数子覆盖，得到可数基。由无小子群定理，$G$ 是 Lie 群。 [Gleason–Yamabe 定理的无小子群推论](https://terrytao.wordpress.com/2011/10/08/254a-notes-5-the-structure-of-locally-compact-groups-and-hilberts-fifth-problem/comment-page-1/)

闭子群与 Lie 商定理给出商 Lie 代数满射。取一个向量提升商 Lie 代数的非零向量，其一参数群 $f:\mathbf R\to G$ 的投影在 $Q$ 上非平凡，故满射。若 $Q=\mathbf R$，$\pi f$ 是非零线性映射，用其逆参数化便得连续同态截面。若 $Q=\mathbf T$，设 $\ker(\pi f)=d\mathbf Z$，$d>0$。有 $f(d)\in H$，而 $H$ 中每个点都是某一参数群在 $d$ 处的值（取实坐标并提升各圆坐标）。取这样的 $u:\mathbf R\to H$，使 $u(d)=f(d)$。因 $G$ 交换，$f-u$ 是同态且杀掉 $d\mathbf Z$，下降为 $Q$ 的连续同态截面 $s$。两种情形均由
\[
g\longmapsto (g-s(\pi g),\,\pi g)
\]
与 $(h,q)\mapsto h+s(q)$ 得拓扑直积。补群 $L=s(Q)$ 闭，因为它是映射 $g\mapsto g-s(\pi g)$ 的零纤维。

**(b)** 若商平凡，取零映射。否则 $Q$ 是 Hausdorff，$D=\ker\varphi$ 为实直线的真闭子群，故 $\widetilde Q=\mathbf R/D$ 同构于 $\mathbf R$ 或 $\mathbf T$。将 $G$ 拓扑加细，令基本开集为 $O\cap\pi^{-1}(\widetilde U)$，其中 $O$ 是原开集，$\widetilde U$ 在 $\widetilde Q$ 中开，且通过 $\varphi$ 的诱导双射识别底集。这个群拓扑在 $H$ 上不变。到 $\widetilde Q$ 的商映射连续且开，因为上述集合的像是 $\pi(O)\cap\widetilde U$，而旧商开集在 $\widetilde Q$ 中仍开。

在此新拓扑，$H$ 和新商局部紧，故 $G$ 局部紧。可直接用第 III 章 §4 第 10(e) 题：$H$ 以平移作用，因其闭，作用映射 $H\times G\to G\times G$ 同胚到闭的同陪集关系，因而是真作用。于是该题的局部紧性推论适用。用 (a) 得新商的连续同态截面 $\widetilde s$。将它与 $\mathbf R\to\widetilde Q$ 复合，再返回较粗的原 $G$ 拓扑，即得 $f$。其像与 $H$ 交仅零且同 $H$ 生成 $G$。还得到 $\pi f=\varphi$，并且 $\ker f=\ker\varphi$。

**(c)** 取无理数 $\alpha$，令 $\tau$ 是由注入同态 $t\mapsto(t\bmod1,\alpha t\bmod1)\in\mathbf T^2$ 拉回的群拓扑。它为 Hausdorff 且严格比通常实拓扑粗：有趋于无穷的正整数子列，其 $\alpha$ 倍模 $1$ 趋零（上一节第 10 题），故在 $\tau$ 下趋零。取 $G=\mathbf R\times(\mathbf R,\tau)$、$H=\mathbf R\times\{0\}$、$f(t)=(t,t)$。其像与 $H$ 仅交零且同 $H$ 生成 $G$。在 $f(\mathbf R)$ 上第一投影给通常实拓扑，但 $\pi|_{f(\mathbf R)}$ 的值域有较粗的 $\tau$，故逆映射不连续。

---
