## 题面

a) 设 A 是拓扑空间 X 的子集，试证下列命题等价：$\alpha$ A 的边界无处稠密；$\beta$ A 是一个开集与一个无处稠密集的并；$\gamma$ A 是一个闭集与一个无处稠密集的差。

b) 试证：若 X 的子集 A 使得对每一点 $x \in A$，存在 x 在 X 中的邻域 V 满足 $V \cap A$ 在 X 中无处稠密，则 A 在 X 中无处稠密。

## 解答

**a)** 若 $\partial A$ 无处稠密，则 $A=\operatorname{int}A\cup(A\setminus\operatorname{int}A)$，差的部分包含于 $\partial A$，故得 $\beta$。同理 $A=\bar A\setminus(\bar A\setminus A)$ 给出 $\gamma$。反之若 $A=U\cup N$，其中 $U$ 开、$N$ 无处稠密，则 $\partial A\subset\partial U\cup\bar N$，右侧为两个无处稠密闭集的并，故 $\alpha$ 成立。$\gamma$ 用余集化为这一情况，因为余集与原集合边界相同。

**b)** 若 $\bar A$ 含非空开集 $O$，$A$ 在 $O$ 中稠密。取 $x\in O\cap A$ 和题给的邻域 $V$，并取开邻域 $W$ 使 $x\in W\subset O\cap V$。则 $W\subset\overline{A\cap V}$，因为 $W$ 开且 $A$ 在 $O$ 中稠密。这与 $A\cap V$ 无处稠密矛盾。

---
