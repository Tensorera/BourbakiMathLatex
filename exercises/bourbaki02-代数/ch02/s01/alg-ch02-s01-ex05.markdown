## 题面

设 $\mathbf{E}, \mathbf{F}_1, \mathbf{F}_2$ 为三个 A-模， $f_1: \mathbf{E} \to \mathbf{F}_1, f_2: \mathbf{E} \to \mathbf{F}_2$ 为两个线性映射。 $\mathbf{F}_1$ 和 $\mathbf{F}_2$ 相对于 $f_1$ 和 $f_2$ 的融合和是 $\mathbf{F}_1 \times \mathbf{F}_2$ 关于 $\mathbf{E}$ 在映射 $z \mapsto (f_1(z), -f_2(z))$ 下的像所成的子模的商模；记作 $\mathbf{F}_1 \oplus_{\mathbf{E}} \mathbf{F}_2$ .

(a) 对于每一对 A-线性映射 $u_{1}: \mathbf{F}_{1} \to \mathbf{G}, u_{2}: \mathbf{F}_{2} \to \mathbf{G}$ ，若 $u_{1} \circ f_{1} = u_{2} \circ f_{2}$ ，证明存在且仅存在一个 A-线性映射 $u: \mathbf{F}_{1} \oplus_{\mathbf{E}} \mathbf{F}_{2} \to \mathbf{G}$ ，使得 $u \circ j_{1} = u_{1}, u \circ j_{2} = u_{2}$ ，其中 $j_{1}$ 和 $j_{2}$ 分别表示典范映射

$$
\mathbf {F} _ {1} \times \mathbf {F} _ {2} \rightarrow \mathbf {F} _ {1} \oplus_ {\mathrm{E}} \mathbf {F} _ {2}
$$

与典范单射 $\mathbf{F}_1\to \mathbf{F}_1\times \mathbf{F}_2,\mathbf{F}_2\rightarrow \mathbf{F}_1\times \mathbf{F}_2.$

(b) 设 $\mathbf{E}'$ , $\mathbf{F}_1'$ , $\mathbf{F}_2'$ 是三个A-模， $f_1': \mathbf{E}' \to \mathbf{F}_1'$ , $f_2': \mathbf{E}' \to \mathbf{F}_2'$ 为两个 A-线性映射，而 $\mathbf{F}_1' \oplus_{\mathbf{E}'} \mathbf{F}_2'$ 为相对于这些映射的融合和。对于每一组 A-线性映射 $v_1: \mathbf{F}_1' \to \mathbf{F}_1$ , $v_2: \mathbf{F}_2' \to \mathbf{F}_2$ , $w: \mathbf{E}' \to \mathbf{E}$ ，若 $v_1 \circ f_1' = f_1 \circ w$ , $v_2 \circ f_2' = f_2 \circ w$ ，设 $v$ 是 $\mathbf{F}_1' \oplus_{\mathbf{E}'} \mathbf{F}_2'$ 到 $\mathbf{F}_1 \oplus_{\mathbf{E}} \mathbf{F}_2$ 的A-线性映射，对应于两个线性映射 $j_1 \circ v_1$ 和 $j_2 \circ v_2$ 。证明如果 $v_1$ 和 $v_2$ 是满射，那么 $v$ 也是满射；给出一个例子，其中 $v_1$ 和 $v_2$ 是单射但 $v$ 不是单射。证明如果 $w$ 是满射且 $v_1$ 和 $v_2$ 是单射，则 $v$ 是单射。

## 解答

令 $R$ 为 $z\mapsto(f_1(z),-f_2(z))$ 的像，$R'$ 定义类似。

**(a)** 映射 $(x_1,x_2)\mapsto u_1(x_1)+u_2(x_2)$ 是线性的且在 $R$ 上为零，故诱导商模上的线性映射。它与两典范映射复合分别为 $u_1,u_2$。商模每个元素都是两典范映射的值之和，所以此映射唯一。

**(b)** $v$ 由 $(v_1,v_2)$ 过商得到，因为相容性给出 $(v_1,v_2)(R')\subseteq R$。若 $v_i$ 均满射，每个目标的代表元可逐坐标提升，故 $v$ 满射。若仅有单射性，取域 $k$ 上 $E'=0,E=k$，$F_i'=F_i=k$，$f_i=\operatorname{id}_k$，$v_i=\operatorname{id}_k$，$w=0$。此时 $v$ 为 $k^2\to k^2/k(1,-1)$ 的商映射，非单射。

现设 $w$ 满射且 $v_i$ 单射。若 $[x_1',x_2']$ 映至零，存在 $z\in E$ 使 $v_1(x_1')=f_1(z)$、$v_2(x_2')=-f_2(z)$。取 $w(z')=z$，则 $v_i$ 的单射性给出 $x_1'=f_1'(z')$、$x_2'=-f_2'(z')$。因此源元素也为零，$v$ 单射。

---
