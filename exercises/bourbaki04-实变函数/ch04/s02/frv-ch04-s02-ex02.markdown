## 题面

设 $t \mapsto A(t)$ 是一个由 $J$ 到 $\mathcal{L}(E)$ 中的规则映射，使得对任意两点 $s, t$ （在 $J$ 中），$A(s)$ 与 $A(t)$ 可交换。令 $B(t) = \int_{t_0}^{t} A(s) ds$ 。证明预解 $C(t, t_0)$ ——方程 $d\mathbf{x}/dt = A(t)\mathbf{x}$ 的预解——等于 $\exp(B(t))$ 。

若 $t \mapsto A_1(t)$ 、$t \mapsto A_2(t)$ 是两个由 J 到 $\mathcal{L}(\mathrm{E})$ 中的规则函数，使得对任意两点 $s$ 、$t$ （在 J 中），$A_1(s)$ 、$A_1(t)$ 、$A_2(s)$ 、$A_2(t)$ 两两可交换，证明

$$
\exp \left(\int_ {t _ {0}} ^ {t} \left(A _ {1} (s) + A _ {2} (s)\right) d s\right) = \exp \left(\int_ {t _ {0}} ^ {t} A _ {1} (s) d s\right) \exp \left(\int_ {t _ {0}} ^ {t} A _ {2} (s) d s\right).
$$

## 解答

$B(t)$ 与每个 $A(s)$ 可交换，因为它是 $A$ 的积分；特别在 $B'(t)=A(t)$ 的每一点，二者可交换。逐项对指数级数求导（紧区间上由 $B,B'$ 有界一致控制相应级数），得
$$
(\exp B(t))'=A(t)\exp B(t).
$$
也可先对算子指数求 Fréchet 导数再用链式法则。初值为 $1$，规则系数方程的唯一性给 $C(t,t_0)=\exp B(t)$。后一问中两个积分彼此可交换，因为每一个被积算子与另一积分可交换；绝对收敛的指数级数按总次数分组，直接得到 $\exp(B_1+B_2)=\exp(B_1)\exp(B_2)$。

---
