## 题面

设 $\mathrm{A}$ 是一个环，$a$ 与 $b$ 是 $\mathrm{A}$ 中满足 $ab = 1$ 与 $ba \neq 1$ 的两个元素。证明 A-模 $\mathrm{A}(1 - ba)$ 是投射的，并且它与零 A-模稳定同构。更精确地说，证明 A-模 $\mathrm{A}_s$ 与 $\mathrm{A}(1 - ba) \oplus \mathrm{A}_s$ 同构。

## 解答

令 $e=ba$。由 $ab=1$，$e^2=b(ab)a=e$，故 $A=Ae\oplus A(1-e)$ 为左模直和，特别是 $A(1-e)$ 投射。右乘 $a$ 定义左线性映射 $A\to Ae$，因为 $ae=a$。它的逆是在 $Ae$ 上右乘 $b$：有 $(xa)b=x$，且对 $y\in Ae$ 有 $(yb)a=ye=y$。因此
$$
A\simeq Ae\oplus A(1-e)\simeq A\oplus A(1-ba),
$$
这正是所求稳定同构。

---
