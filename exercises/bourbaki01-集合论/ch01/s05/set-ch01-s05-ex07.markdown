## 题面

在所有§ 5的练习中， $\mathfrak{C}$ 表示一种平等主义理论。

证明该方案 $(\pmb{R} \Longleftrightarrow \pmb{S}) \Longrightarrow (\tau_{\pmb{x}}(\pmb{R}) = \tau_{\pmb{x}}(\pmb{S}))$ 在以下内容中提供隐式公理 $\mathfrak{C}$ ，那么 $x = y$ 是 $\mathfrak{C}$ 中的定理 。（取 $\pmb{R}$ 为关系 $x = x$ , $\pmb{S}$ 该关系 $x = y$ ，然后代入 $x$ 为了 $y$ 在由此得到的公理中。)\footnote{我们将看到，这一理论在集合论（§4，第8节）中不存在具有至少两个元素的模型（即在该关系中 $(\exists x)(\exists y)(x \neq y)$ （这是真的）。}

## 解答

取不同字母 $z,w$，写 $U=\tau_z(z=z)$、$V(w)=\tau_z(z=w)$。对 $R=(z=z)$、$S=(z=w)$ 施所假定的方案，得
$$((z=z)\Leftrightarrow(z=w))\Rightarrow U=V(w).$$
在这条隐式公理中可用任意项代换 $w$，因为隐式公理由方案生成并在代换下封闭。取代换项为 $z$，前件成为自反等价，故 $U=V(z)$。这里 $V(z)$ 的束缚位置可用新字母 $u$ 写为 $\tau_u(u=z)$；原自由位置代入的 $z$ 不会被捕获。习题 1 的函数性及 $\tau$ 的见证性质给 $V(z)=z$，因此 $U=z$。同理可用任意指定字母替代这个外部参数，而 $U$ 是闭项，故 $U=x$、$U=y$ 都是定理。等号传递给 $x=y$。

---
