## 题面

设 D 是体，V 是一个右 D-向量空间，A 是 $\operatorname{End}_{\mathrm{D}}(\mathrm{V})$ 的一个包含有限秩自同态的子环（例如 $A = \operatorname{End}_{\mathrm{D}}(\mathrm{V})$）。证明对偶 $V^{*} = \operatorname{Hom}_{\mathrm{D}}(\mathrm{V}, \mathrm{D})$ 作为右 A-模是单模。

## 解答

对于非零 $V$，其对偶以 $(\varphi\cdot a)(v)=\varphi(a(v))$ 成为右 $A$-模。取任意 $0\ne\varphi\in V^*$，选 $w\in V$ 使 $\varphi(w)=1$。对于任意 $\psi\in V^*$，秩至多一的映射 $a(v)=w\psi(v)$ 属于 $A$，且 $\varphi\cdot a=\psi$。故每一非零元素都生成整个对偶模，因而它简单。若允许 $V=0$，对偶也为零，应将结论限于 $V\ne0$。

---
