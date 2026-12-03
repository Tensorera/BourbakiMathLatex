## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 F 是复希尔伯特空间，$u \colon \mathrm{E} \to \mathrm{F}$ 是具有闭像的连续线性映射。

**a)** 证明存在唯一的连续线性映射 $v \in \mathcal{L}(\mathrm{F};\mathrm{E})$ 满足下列条件：

**(i)** $u \circ v \circ u = u$ 且 $v \circ u \circ v = v$ ；

**(ii)** $u \circ v$ 与 $v \circ u$ 是自伴的。

我们把这一映射记作 $u^{\dagger}$ （穆尔–彭罗斯伪逆）。

**b)** 证明 $\operatorname{Im}(u) = \operatorname{Im}(u \circ u^{\dagger})$。证明：对 $x \in E$ 与 $y \in \operatorname{Im}(u)$ ，条件 $u(x) = y$ 与 $x - u^{\dagger}(y) \in \operatorname{Im}(1_{\operatorname{E}} - u^{\dagger} \circ u)$ 等价。

## 解答

a) 在 $F=\operatorname{ran}u\oplus(\operatorname{ran}u)^\perp$ 上令 $v$ 等于 $u:(\ker u)^\perp\to\operatorname{ran}u$ 的有界逆与零的直和，则 $uv$、$vu$ 分别是到这两个非零作用空间的正交投影，两恒等式随即成立。反过来，给满足条件的 $v$，由两恒等式知 $uv,vu$ 均幂等，故由自伴性为正交投影。$uv$ 的像是 $\operatorname{ran}u$；$vu$ 的核是 $\ker u$，因为 $u(vu)=u$。再由 $vuv=v$，$v$ 杀掉 $(\operatorname{ran}u)^\perp$，并把像上的向量送到 $(\ker u)^\perp$ 内其唯一原像，唯一性得证。

b) 已有 $uv=P_{\operatorname{ran}u}$，而 $\operatorname{ran}(1-vu)=\ker u$。对 $y\in\operatorname{ran}u$ 有 $uvy=y$，所以 $ux=y$ 恰当 $u(x-vy)=0$，即题设等价。

---
