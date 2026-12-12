## 题面

设 B 为拓扑空间，$(X,p)$ 与 $(Y,q)$ 为 B-空间，$f\colon X\to Y$ 为满足 $q\circ f=p$ 的映射。设 A 为拓扑空间，$g\colon A\to B$ 为连续映射。我们考虑由 f 换基而得的 A-态射 $f_{A}\colon X_{A}\to Y_{A}$ 。

**a)** 给出一个例子，其中映射 $f_{A}$ 连续，映射 g 满射，但映射 f 不连续。

**b)** 假设 g 是满射且普遍严格的，且 $f_{A}$ 连续。证明 f 连续。

**c)** 我们假设映射 $g$ 满射，且映射 $q$ 与 $f_{\mathrm{A}}$ 是开的。证明 $f$ 是开的。

## 解答

**a)** 令 $B=\mathbf R$ 为通常拓扑，$A=\mathbf R_{\mathrm{disc}}$，$g$ 为恒等集映射，$X=B$、$Y=A$，各自的结构映射均为恒等集映射到 $B$。取 $f=\operatorname{id}$。$X_A$ 和 $Y_A$ 都是离散的，故 $f_A$ 连续，$f:X\to Y$ 不连续。

**b)** 换基投影 $\pi_X:X_A\to X$ 是满射且严格，因而是商映射。由 $f\pi_X=\pi_Y f_A$ 连续，按商拓扑 $f$ 连续。

**c)** 题面条件不足。保留 $A,B,g$ 如 (a)，交换 $X$、$Y$，令 $f:\mathbf R_{\mathrm{disc}}\to\mathbf R$ 为恒等。此时 $q=\operatorname{id}_B$ 开，$f_A$ 为离散空间的同胚，$f$ 却不开放。若补充 $g$ 普遍严格，则对开集 $U\subset X$，$\pi_Y^{-1}(f(U))=f_A(\pi_X^{-1}U)$ 开；$\pi_Y$ 是商映射，故 $f(U)$ 开。

---
