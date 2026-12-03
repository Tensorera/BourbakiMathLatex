## 题面

证明，如果 $E_{1}$ , $E_{2}$ , $F_{1}$ , $F_{2}$ 是交换环上的四个模

C，则典范同态（21）（第 4 号）由以下同态复合而成：

$$
\begin{array}{r l} \operatorname{Hom} (\mathrm{E} _ {1}, \mathrm{F} _ {1}) \otimes \operatorname{Hom} (\mathrm{E} _ {2}, \mathrm{F} _ {2}) & \to \operatorname{Hom} (\mathrm{E} _ {1}, \mathrm{F} _ {2} \otimes \operatorname{Hom} (\mathrm{E} _ {2}, \mathrm{F} _ {2})) \\ & \to \operatorname{Hom} (\mathrm{E} _ {1}, \operatorname{Hom} (\mathrm{E} _ {2}, \mathrm{F} _ {1} \otimes \mathrm{F} _ {2})) \\ & \to \operatorname{Hom} (\mathrm{E} _ {1} \otimes \mathrm{E} _ {2}, \mathrm{F} _ {1} \otimes \mathrm{F} _ {2}) \end{array}
$$

其中前两个同态来自典范同态（7）（第 2 号），最后一个同态是第 1 号命题 1 中的同构。

## 解答

第一个箭头的目标中，第一个张量因子应为 $F_1$，即 $\operatorname{Hom}(E_1,F_1\otimes\operatorname{Hom}(E_2,F_2))$。按这一修正，给定 $u:E_1\to F_1$、$v:E_2\to F_2$，第一个箭头将 $u\otimes v$ 送到 $x\mapsto u(x)\otimes v$。第二个箭头逐个 $x$ 应用（7）（必要时交换张量因子），得到 $x\mapsto[y\mapsto u(x)\otimes v(y)]$。最后用张量积与 Hom 的伴随同构，得到 $x\otimes y\mapsto u(x)\otimes v(y)$。这正是（21）在生成元上的定义，两映射故相等。

---
