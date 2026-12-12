## 题面

设 B 为拓扑空间。设 $(X,q)$ 为局部平凡的纤维化 B-空间，$(E,p)$ 为以 B 为底、以 G 为群的主纤维丛。

**a)** 我们假设存在一个平凡化 $\mu\colon\mathrm{E}\times\mathrm{F}\to\mathrm{E}\times_{\mathrm{B}}\mathrm{X}$ （局部平凡的 E-纤维丛 $\mathrm{E}\times_{\mathrm{B}}\mathrm{X}$ 的），它与由 $(x,f)\cdot g=(x\cdot g,g^{-1}\cdot f)$ 及 $(x,y)g=(x\cdot g,y)$ 定义的右 G-作用相容。证明纤维空间 X 与 E 伴随。

**b)** 更精确地说，在这些平凡化所成的集与从 $E \times^{G} F$ 到 X 上的 B-同构所成的集之间构造一个双射。

## 解答

令 $G$ 在 $F$ 上依题以左作用。$E\times_B X$ 在给定作用下的轨道恰是固定 $y\in X$ 的点 $(x,y)$：主丛的 $G$ 作用在每条纤维上传递自由。投影到 $X$ 是开满射（它是主丛开投影的换基），所以其轨道商同胚于 $X$。等变平凡化 $\mu$ 取商遂给 $B$-同构
$$
(E\times F)/G=E\times^G F\longrightarrow X.
$$

反之，给 $B$-同构 $v:E\times^G F\to X$，取 $\mu_v(x,a)=(x,v([x,a]))$。它等变；给定 $(x,y)$，$v^{-1}(y)$ 在固定第一坐标 $x$ 下有唯一代表，这是主丛自由传递性。此逆连续可在 $E$ 所来自的局部平凡化上直接读出。故 $\mu_v$ 是平凡化。先取商再作此拉回或先拉回再取商都恢复原映射，给所求双射。

---
