## 题面

设 E、F、G 为三个向量空间，且 $u: \mathbf{E} \to \mathbf{F}$ , $w: \mathbf{E} \to \mathbf{G}$ 两个线性映射。证明若 $u(0) \subset w(0)$ ，存在一个线性映射 $v$ ，使得 $w = v \circ u$ （参见第2节，习题8）。

## 解答

题中 $u(0),w(0)$ 按线性映射原像的语境应读作 $u^{-1}(\{0\}),w^{-1}(\{0\})$。假设 $\ker u\subseteq\ker w$，则在 $\operatorname{Im}u$ 上令 $v_0(u(x))=w(x)$。若 $u(x)=u(x')$，则 $x-x'\in\ker u\subseteq\ker w$，所以这个定义良定且线性。在 $F$ 中选取 $\operatorname{Im}u$ 的补空间，将 $v_0$ 在该补空间定义为零，即得 $v$，并且 $vu=w$。若把 $u(0)$ 真读成零向量的像，则前提恒真，结论不成立，例如 $u=0,w\ne0$。

---
