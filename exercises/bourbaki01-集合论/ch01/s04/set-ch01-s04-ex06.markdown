## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设 A 和 R 是 G 中的关系，且 x 是一个字母。则关系 $(\exists_{A}x)R \Longrightarrow (\exists x)R$ , $(\forall x)R \Longrightarrow (\forall_{A}x)R$ 是 G 中的定理。

## 解答

依定义 $(\exists_A x)R=(\exists x)(A\land R)$，而 $(\forall_A x)R=(\forall x)(A\Rightarrow R)$。前一个蕴涵由其见证同时满足 $R$ 后再引入 $\exists x$ 得到。后一个先取新字母 $z$，由 $(\forall x)R$ 得 $R\{z\}$，故得 $A\{z\}\Rightarrow R\{z\}$，然后全称引入并还原束缚字母。$z$ 新选，不受假设或常量限制。

---
