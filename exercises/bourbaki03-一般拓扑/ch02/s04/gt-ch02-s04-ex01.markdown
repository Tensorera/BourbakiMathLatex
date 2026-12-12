## 题面

¶ 设 R 是紧空间 X 的开覆盖。证明存在 X 的一致结构的一致邻域 V，使对每个 $x \in X$，$V(x)$ 包含在属于 R 的某个集中[注意：对每个 $x \in X$ 存在一致邻域 $W_x$ 使 $\dot{W}_x(x)$ 包含在 R 的某个集中，并用有限多个集 $W_x(x)$ 覆盖 X]。

## 解答

对每个 $x\in X$ 取覆盖中的 $G_x\ni x$，并选对称邻近集 $W_x$，使 $W_x^2(x)\subseteq G_x$。$W_x(x)$ 的内部覆盖 $X$，由紧性取有限子覆盖，设对应 $x_1,\ldots,x_r$。令 $V=\bigcap_iW_{x_i}$。若 $z\in W_{x_i}(x_i)$，则
$$
V(z)\subseteq W_{x_i}(z)\subseteq W_{x_i}^{\,2}(x_i)\subseteq G_{x_i},
$$
故每个 $V(z)$ 都包含在所给覆盖中的一员内。

---
