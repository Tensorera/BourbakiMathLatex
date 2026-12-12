## 题面

设 $\mathbf{G}$ 为局部紧群。对每个 $s \in \mathbf{G}$，令 $\psi_s$ 为加法群 $\mathbf{R}$ 的自同构，由 $\psi_s(x) = \Delta_{\mathbf{G}}(s)x$ 定义。令 $\Gamma$ 为 $\mathbf{G}$ 与 $\mathbf{R}$ 的拓扑半直积，由 $s \mapsto \psi_s$ 定义（GT, III, §2, No. 10）。证明 $\Gamma$ 是幺模的。

## 解答

记 $\beta$ 为 $G$ 的左 Haar 测度、$\Delta=\Delta_G$。在坐标 $(x,s)\in\mathbf R\times G$ 中，群乘法为 $(x,s)(y,t)=(x+\Delta(s)y,st)$。考虑非零正测度
\[
d\eta(x,s)=\Delta(s)^{-1}\,dx\,d\beta(s).
\]
左乘 $(y,t)$ 时，实坐标作 $x\mapsto y+\Delta(t)x$，Lebesgue 测度的集合尺度因子是 $\Delta(t)$；$s\mapsto ts$ 保持 $\beta$，密度 $\Delta(ts)^{-1}$ 相对原密度多出 $\Delta(t)^{-1}$。二者抵消，故 $\eta$ 左不变。

右乘 $(y,t)$ 时，在给定 $s$ 的实纤维里只作平移 $x\mapsto x+\Delta(s)y$；集合 $s\mapsto st$ 使 $\beta$ 乘 $\Delta(t)$，而密度同时乘 $\Delta(t)^{-1}$。再由 Fubini，$\eta$ 右不变。于是 $\eta$ 是左右 Haar 测度，$\Gamma$ 幺模。

---
