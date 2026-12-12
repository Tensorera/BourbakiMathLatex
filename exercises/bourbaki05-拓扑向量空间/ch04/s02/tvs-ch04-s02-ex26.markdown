## 题面

我们称局部凸空间 E 具有性质 (GDF)，如果从 E 到某个 Banach 空间 F 中的每个满足下列性质的线性映射 u 都是连续的：在乘积空间 $E \times F$ 中，u 的图像 $\Gamma$ 中收敛点列的每个极限仍属于 $\Gamma$ 。每个 Fréchet 空间都具有性质 (GDF) (I, 第 19 页, 推论 5)；Fréchet 空间族的每个归纳极限也是如此 (II, 第 34 页, 命题 10)。证明：每个具有性质 (GDF) 的 Hausdorff 局部凸空间都是桶型的。（设 V 是 E 中的一个桶，q 是它的度规，H 是 E 带上这个半范数所对应的 Hausdorff 空间；证明典范映射 $\pi$ （从 E 到完备化 $\hat{H}$ 中的）是连续的，这要利用性质 (GDF) 以及每个线性型 $x' \in V^{0}$ 都可以唯一地扩张成 $\hat{H}$ 上的连续线性型这一事实（这些线性型所成的集是 $\hat{H}$ 的对偶中的单位球）。）

## 解答

$V$ 是闭绝对凸吸收集，其 Minkowski 泛函 $q$ 是有限半范数，且 $V=\{q\le1\}$。赋范商 $H=E/\ker q$ 的完备化 $\widehat H$ 是 Banach 空间。每个 $x'\in V^\circ$ 恰由某个 $\widehat H$ 对偶单位球元素拉回：它受 $q$ 控制，在商上下降且有唯一延拓；反向由双极定理，或直接由 $q$ 的定义得到。此对偶单位球分离 $\widehat H$ 的点。

设 $x_n\to x$ 于 $E$、$\pi(x_n)\to y$ 于 $\widehat H$。任取 $\phi$ 在 $\widehat H$ 对偶单位球内，$\phi\circ\pi\in V^\circ\subset E'$，故
$$
\phi(y)=\lim_n\phi(\pi x_n)=(\phi\circ\pi)(x)=\phi(\pi x).
$$
由分离性 $y=\pi x$，所以图是序列闭的。性质 (GDF) 给 $\pi$ 连续，从而 $q(x)=\|\pi x\|$ 连续。于是 $V$ 为零邻域。任一桶皆如此，故 $E$ 桶型。

---
