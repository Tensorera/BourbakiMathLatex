## 题面

**第 26 题**

设 $\phi: \mathbf{A} \to \mathbf{B}$ 是一个环同态，使得映射

$$
^ {a} \phi : \operatorname{Spec} (\mathbf {B}) \rightarrow \operatorname{Spec} (\mathbf {A})
$$

是满射。设 N 是一个有限生成 A-模；证明：若 $u: M \to N$ 是一个 A-模同态，使得 $u \otimes 1: M_{(B)} \to N_{(B)}$ 是满射，则 u 是满射（对 Coker(u) 应用第 4 节命题 19）。

## 解答

令 $C=\operatorname{coker}u$。它有限生成，且假设由张量右正合性给 $C\otimes_A B=0$。若 $C\ne0$，取一个使 $C_\mathfrak m\ne0$ 的极大理想 $\mathfrak m$，由有限生成性及 Nakayama，$C\otimes_A k(\mathfrak m)\ne0$。谱映射满射，故可取 $\mathfrak q\in\operatorname{Spec}B$ 在 $\mathfrak m$ 上方。$k(\mathfrak q)$ 是 $k(\mathfrak m)$ 的域扩张，所以
$$
C\otimes_A k(\mathfrak q)\simeq
(C\otimes_A k(\mathfrak m))\otimes_{k(\mathfrak m)}k(\mathfrak q)\ne0.
$$
但左边也是 $(C\otimes_A B)\otimes_B k(\mathfrak q)=0$，矛盾。故 $C=0$，即 $u$ 满射。

---
