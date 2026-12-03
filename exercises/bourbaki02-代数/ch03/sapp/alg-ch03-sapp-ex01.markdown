## 题面

证明：在交错 Cayley A-代数中（§ 2 第 4 号的记号）， $\mathrm{T}((xy)z) = \mathrm{T}(x(yz))$ 。（把它归结为证明 $a(x,y,z) = a(\bar{z},\bar{y},\bar{x})$ 。）

## 解答

记结合子 $a(x,y,z)=(xy)z-x(yz)$。交错性和线性化使 $a$ 关于三个变量交替；特别地，交换首尾会改变符号。单位元代入任何一处都给出零，又 $\bar x=T(x)1-x$，故
$$
a(\bar z,\bar y,\bar x)=-a(z,y,x)=a(x,y,z).
$$
而共轭逆转乘积顺序，所以 $\overline{a(x,y,z)}=-a(\bar z,\bar y,\bar x)=-a(x,y,z)$。于是 $T(a(x,y,z))=0$，即所需的迹相等。

---
