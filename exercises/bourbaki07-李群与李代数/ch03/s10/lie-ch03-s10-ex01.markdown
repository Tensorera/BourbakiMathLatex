## 题面

**第 1 题**

设 $G$ 为有限维连通实李群。证明，从 $\operatorname{Aut}(G)$ 到 $\operatorname{Aut}(L(G))$ 的典范映射一般不是满射（取 $G = T$）。

## 解答

取 $G=\mathbf T=\mathbb R/\mathbb Z$，其 Lie 代数是交换代数 $\mathbb R$，故 $\operatorname{Aut}(L(G))=\mathbb R^\times$。若圆群自同构的微分是乘 $a$，由指数的自然性，该自同构必为 $t+\mathbb Z\mapsto at+\mathbb Z$。良定义要求 $a\in\mathbb Z$，逆映射良定义则还要求 $1/a\in\mathbb Z$，故 $a=\pm1$。两者确实给出自同构，所以微分映射的像为 $\{\pm1\}$，并非满射。

---
