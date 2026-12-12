## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设 $A$ 是 $\mathfrak{C}$ 中的一个关系，并令 $x$ 和 $y$ 为字母。关系

$$
(\forall x) (\forall y) A \Longrightarrow (\forall x) ((x | y) A), \quad (\exists x) ((x | y) A) \Longrightarrow (\exists x) (\exists y) A
$$

则是在 $\mathfrak{C}$ .

## 解答

若 $x=y$，双重同名量化的外层已无可绑定的出现，两式由空量化及恒等蕴涵成立。以下设 $x\ne y$，读 $A$ 为 $A\{x,y\}$。取不在理论公理及相关组装中出现的新字母 $z$。

对全称式，假设 $(\forall x)(\forall y)A$。先以 $z$ 代入第一个全称量词，再以同一个 $z$ 代入第二个，得到 $A\{z,z\}$。$z$ 不在假设中，可全称引入，得 $(\forall z)A\{z,z\}$，改名便是 $(\forall x)((x|y)A)$。用 C14 解除假设。

反向的存在式可对上述全称关系用逆否、量词对偶和双重否定（对 $\neg A$ 施行），也可直接证明：由左式取见证 $t$ 得 $A\{t,t\}$，先以 $t$ 为 $y$ 的见证引入 $\exists y$，再以 $t$ 为 $x$ 的见证引入 $\exists x$。用新字母表示两个束缚位置，可保证这些代入不改变组装的连线。

---
