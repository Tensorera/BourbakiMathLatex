## 题面

设 $\mathbf{E}, \mathbf{F}_1, \mathbf{F}_2$ 为三个 A-模， $f_1: \mathbf{F}_1 \to \mathbf{E}$ , $f_2: \mathbf{F}_2 \to \mathbf{E}$ 为两个 A-线性映射。 $\mathbf{F}_1$ 和 $\mathbf{F}_2$ 相对于 $f_1$ 和 $f_2$ 的纤维积是积 $\mathbf{F}_1 \times \mathbf{F}_2$ 中由有序对 $(x_1, x_2)$ （满足 $f_1(x_1) = f_2(x_2)$ ）组成的子模；记作 $\mathbf{F}_1 \times_{\mathbf{E}} \mathbf{F}_2$ .

(a) 对于每一对 A-线性映射 $u_1 \colon G \to F_1, u_2 \colon G \to F_2$ （满足 $f_1 \circ u_1 = f_2 \circ u_2$ ），存在且仅存在一个 A-线性映射 $u \colon G \to F_1 \times_E F_2$ ，使得 $p_1 \circ u = u_1, p_2 \circ u = u_2$ ，其中 $p_1$ 和 $p_2$ 表示 $F_1 \times_E F_2$ 上投影 $pr_1$ 和 $pr_2$ 的限制.

(b) 设 $\mathbf{E}'$ , $\mathbf{F}_1'$ , $\mathbf{F}_2'$ 是三个A-模， $f_1': \mathbf{F}_1' \to \mathbf{E}', f_2': \mathbf{F}_2' \to \mathbf{E}'$ 为两个 A-线性映射，而 $\mathbf{F}_1' \times_{\mathbf{E}'} \mathbf{F}_2'$ 为相对于这些映射的纤维积。对于每一组 A-线性映射 $v_1: \mathbf{F}_1 \to \mathbf{F}_1'$ , $v_2: \mathbf{F}_2 \to \mathbf{F}_2'$ , $w: \mathbf{E} \to \mathbf{E}'$ ，若 $f_1' \circ v_1 = w \circ f_1, f_2' \circ v_2 = w \circ f_2$ ，设 $v$ 是 $\mathbf{F}_1 \times_{\mathbf{E}} \mathbf{F}_2$ 到 $\mathbf{F}_1' \times_{\mathbf{E}'} \mathbf{F}_2'$ 的A-线性映射，对应于两个线性映射 $v_1 \circ p_1$ 和 $v_2 \circ p_2$ 。证明如果 $v_1$ 和 $v_2$ 是单射，则 $v$ 也是单射；给出一个例子，其中 $v_1$ 和 $v_2$ 是满射但 $v$ 不是满射（取 $\mathbf{E}' = \{0\}$ ）。如果 $w$ 是单射且 $v_1$ 和 $v_2$ 是满射，证明 $v$ 是满射。

## 解答

**(a)** 纤维积是 $(x_1,x_2)\mapsto f_1(x_1)-f_2(x_2)$ 的核，故为子模。定义 $u(z)=(u_1(z),u_2(z))$。相容条件保证像落入纤维积，线性和所需等式由坐标运算得出。两个坐标决定元素，所以此映射唯一。

**(b)** 所诱导的映射是 $(x_1,x_2)\mapsto(v_1(x_1),v_2(x_2))$。若各 $v_i$ 单射，逐坐标即知它单射。若仅假设满射，取域 $k$ 上 $F_1=F_2=E=k$，$f_i=\operatorname{id}_k$，$F_i'=k,E'=0$，令 $v_i=\operatorname{id}_k,w=0$。所得映射是对角子模到 $k^2$ 的包含，非满射。

若 $w$ 单射且各 $v_i$ 满射，给定目标纤维积中的 $(y_1,y_2)$，分别取 $v_i(x_i)=y_i$。由相容性，$w(f_1(x_1))=f_1'(y_1)=f_2'(y_2)=w(f_2(x_2))$。消去 $w$，知 $(x_1,x_2)$ 属于源纤维积，故得到所需原像。

---
