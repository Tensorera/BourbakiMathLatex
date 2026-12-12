## 题面

设 E 是一个实向量空间，$(\lambda_i)_{i \in I}$ 是一个可和的正数族，$(y_i)_{i \in I}$ 是 E 上线性形式组成的一个族。对每个 $x \in E$，置 $\mathrm{H}(x) = \sum_{i \in I} \langle x, y_i \rangle^2$ 与 $\mathrm{Q}(x) = \sum_{i \in I} \lambda_i \langle x, y_i \rangle^2$；假设 $\mathrm{H}(x)$（对每个 $x \in E$）有限。证明 $\mathrm{Q}(x)$（对每个 $x \in E$）有限，Q 与 H 是 E 上的正二次型，且 $\operatorname{Tr}(\mathrm{Q}/\mathrm{H}) \leqslant \sum_{i \in I} \lambda_i$。（置 $u(x) = (\langle x, y_i \rangle)_{i \in I}$，并对线性映射 $u$（E 到 $l_2(I)$ 中的）应用 Exer. 3。）

## 解答

令 $u(x)=(\langle x,y_i\rangle)_{i\in I}$。假设 $H(x)<\infty$ 保证这是到 $\ell^2(I)$ 的线性映射。若 $H_0,Q_0$ 分别是上一习题中的平方范数与加权平方范数，则 $H=H_0\circ u$，$Q=Q_0\circ u$。故两者都是有限值正二次型，而且 $\ker H_0\subset\ker Q_0$。由习题 3、4，
\[
\operatorname{Tr}(Q/H)\le\operatorname{Tr}(Q_0/H_0)=\sum_i\lambda_i .
\]

---
