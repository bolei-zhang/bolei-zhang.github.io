<section data-state="no-toc-progress">
<div class="bottom20"></div>

## 最优化方法

<hr class="width50 center">

### 凸集与凸函数

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 上一节课-优化问题
---

优化问题 (Optimization Problem)
`$$\begin{aligned}
\min \quad &𝑓_0(𝑥),\\
\text{s.t.}\quad &𝑓_i(𝑥)≤0, 𝑖=1,...,𝑚
\end{aligned}$$`

<span class="fragment">
    
其中

- `$𝑥= (𝑥_1,𝑥_2,...,𝑥_n)$` :优化变量 (variable)
- `$𝑓_0: \mathbb{R}^n → \mathbb{R}$`:目标函数 (Objective function)
- `$𝑓_i: \mathbb{R}^n → \mathbb{R}, 𝑖 = 1, ... , 𝑚$`: 约束函数 (Constraints)
- <font color="SteelBlue">最优解</font> `$𝑥^∗$`:所有在定义域且满足约束条件的解中使得目标函数`$𝑓_0$`最小的𝑥
- <font color="SteelBlue">最优值</font> `$𝑝^∗= 𝑓_0(𝑥^*)$`

</span>



#####  目录
---
- <h2>凸集</h2>

  - <h5>仿射集、凸集</h5>
  
  - <h5>几种重要的凸集</h5>

  - <h5>保凸的运算</h5>

- <h2>凸函数</h2>

  - <h5>凸函数的定义</h5>

  - <h5>常见的凸函数</h5>

  - <h5>保持凸性的操作</h5>





##### 仿射集 (Affine Set)
---
<span class="fragment">
    
直线

- 对于穿过`$x_1,x_2$`两个不同的点的直线，所有满足以下条件的点：
`$$x=\theta x_1+(1-\theta)x_2,\theta\in\mathbb{R}$$`
<div class="bottom13"></div>
<div class="right5">
    <img src="..\img\lec2\2.png" style="float:right;position:absolute; top: 270px; right: 340px" width=251px height=150px  >
</div>
</span>

<span class="fragment">
    
仿射集

- 一个集合C是仿射集，若`$\forall x_1,x_2\in C$`,连接`$x_1,x_2$`的直线也在$C$内
</span>

<span class="fragment">

思考：
  - 该条直线上所有的点组成的集合
  - 空集、点、线段是仿射集吗？
  - 实数集、正实数集、整数集是仿射集吗？
</span>



##### 例子
---
证明：线性方程组的所有解集是仿射集




##### 凸集 (Convex Set)
---
<span class="fragment">
    
线段：对于穿过$x_1,x_2$两点的直线，所有满足以下条件的点：
  `$$x=\theta x_1+(1-\theta)x_2,0\leq\theta\leq1$$`
</span>

<span class="fragment">
    
凸集：集合中任意两点所组成的线段仍然在该集合中
  `$$x_1,x_2\in C,0\leq\theta\leq1.\Rightarrow\theta x_1+(1-\theta)x_2\in C$$`
</span>

<span class="fragment">
    
例子：
<div class="right5">
    <img src="..\img\lec2\3.png" style="float:right;position:absolute; top: 375px; right: 340px" width=351px height=109px  >
</div>
</span>

<span class="fragment">

思考：
- 点、直线
- 实数集、正实数集、整数集是否为凸集
- 仿射集是否为凸集
</span>



##### 仿射集、凸集
---
<span class="fragment">

定义
- 仿射集` $\theta_1+\theta_2=1$`
- 凸集` $\theta _1+ \theta _2= 1, \theta _i\geq 0$`
</span>


<div class="bottom10"></div>

<span class="fragment">
    
关系
- 仿射集 vs 凸集
</span>




#####  目录
---

- <p class="content"><h2>仿射集、凸集</h2></p>


- <p class="content"><h4>几种重要的凸集</h4></p>


- <p class="content"><h2>保凸的运算</h2></p>



##### 几种重要的凸集-超平面
---
超平面：满足以下条件的点的集合

`$$\{x|a^Tx = b\}(a\neq0)$$`

<div class="right5">
    <img src="..\img\lec2\7.png" width=351px height=209px  >
</div>

<span class="fragment">
    
- 超平面是仿射的，也是凸的
</span>



##### 几种重要的凸集-半空间
---

 `$$\{x|a^Tx\leq b\}(a\neq0)$$`


<div class="right5">
    <img src="..\img\lec2\8.png" width=351px height=289px  >
</div>



##### 几种重要的凸集-多面体 (Polyhedron)
--- 

`$$\left\{x|Ax\leq b,Cx=d\right\},$$`
`$$A\in \mathbb{R}^{m\times n}, C\in \mathbb{R}^{p\times n}$$`

<span class="fragment">
    
- 多面体是有限个半空间和超平面的交集
- 多面体是凸集

<div class="right5">
    <img src="..\img\lec2\9.png" width=361px height=269px  >
</div>
</span>



##### 预备知识
---
对称矩阵`$S^n$`

对称半正定矩阵`$S_+^n$`

- 给定一个大小为 $n\times n$ 的实对称矩阵$A$, 若对于任意长度为$n$的非零向量$x$,有`$x^TAx\geq0$`恒成立，则矩阵$A$是一个半正定矩阵

对称正定矩阵`$S_{++}^n$`

<span class="fragment">

判断一个矩阵是半正定矩阵的方法（前提：矩阵$A$为对称矩阵）

- 若$A$的所有主子式均非负
- 矩阵$A$的所有特征值都非负
- 若存在实矩阵$B$，使得$A=B^TB$


</span>




##### 几种重要的凸集-对称半正定矩阵
---
对称半正定矩阵集合
  `$$\mathcal{S}_+^n=\{\:X\in\mathcal{S}^n\:|\:X\succeq0\:\}$$`

<span class="fragment">
    
证明：对称半正定矩阵集合是凸集

<div class="right5">
    <img src="..\img\lec2\10.png" width=351px height=209px  >
</div>

</span>



##### 几种重要的凸集-球与椭球
---

球 (ball)
  `$$B(x_c,r)=\{\:x\:|\:\|x-x_c\|_2\leqslant r\:\}=\{\:x_c+ru\:|\:\|u\|_2\leqslant1\}$$`
  
- 证明：球是凸集（作业）

<span class="fragment">
    
椭球 (ellipsoid)
`$$\{\left.x\mid(x-x_c)^{\mathrm{T}}P^{-1}(x-x_c)\leqslant1\right\}, P\in S_{++}^n$$`
<div class="right5">
    <img src="..\img\lec2\11.png" width=171px height=169px  >
</div>

</span>



#####  目录
---

- <p class="content"><h2>仿射集、凸集</h2></p>


- <p class="content"><h2>几种重要的凸集</h2></p>


- <p class="content"><h4>保凸的运算</h4></p>



##### 凸集证明
---

如何证明一个集合C为凸集

  1. 根据定义：集合C中任意两点所组成的线段仍然在该集合中
    `$$x_1,x_2\in C, 0\leq\theta\leq1.\Rightarrow\theta x_1+(1-\theta)x_2\in C $$`
  2. 集合 C 可由简单的凸集 (超平面、半空间、范数球等)经过保凸运算后得到



##### 保凸运算1-交集
---
定理1：任意多个凸集的交集为凸集

证明：



#####  保凸运算2-仿射变换
---
**定理2.4** 设`$f:~\mathbb{R}^n\to\mathbb{R}^m$`是仿射变换`$(f(x)=Ax+b,A\in\mathbb{R}^{m\times n}$`,
`$b\in\mathbb{R}^m)$`,则

- 凸集在$f$下的像是凸集：
`$S\subseteq\mathbb{R}^n$` 是凸集`$\Longrightarrow f(S)\overset{\mathrm{def}}{\operatorname*{=}}\{f(x)\mid x\in S\}$` 是凸集；
- 凸集在$f$下的原像是凸集：
`$C\subseteq\mathbb{R}^m$`是凸集`$\Longrightarrow f^{-1}(C)\overset{\mathrm{def}}{\operatorname*{=}}\{x\in\mathbb{R}^n\mid f(x)\in C\}$` 是凸集.



##### Part 2：凸函数-目录
---

- <p class="content"><h4>凸函数的定义</h4></p>


- <p class="content"><h2>常见的凸函数</h2></p>


- <p class="content"><h2>保持凸性的操作</h2></p>



##### 定义1
---
<span class="fragment">
    
对于一个函数`$f{:}\mathbb{R}^n\to\mathbb{R}$`,如果`$\text{dom} f$`为凸集，且
`$$f(\theta x+(1-\theta)y)\leq\theta f(x)+(1-\theta)f(y)$$`
对所有的`$x,y\in \text{dom}f,0\leq\theta\leq1$`成立，则`$f$`为(下)凸函数

</span>

<span class="fragment">
    
<div style="float:right;position:absolute; top: 330px; right: 10px; width: 180px; font-size: 26px">连接凸函数的图像上任意两点的线段都在函数图像上方</div>

<div class="right5">
    <img src="../img/lec3/1.png" width=321px height=119px  >
</div>
</span>

<span class="fragment">
    
- $f$是凸函数，则$-f$是凹函数
- 如果`$\text{dom}f$`是凸集，且`$f(\theta x+(1-\theta)y)<\theta f(x)+(1-\theta)f(y),$`
对所有的`$x,y\in \text{dom} f,x\neq y,0<\theta<1$`成立，则`$f$`是严格凸函数
</span>



##### 定义2：一阶条件
---
<span class="fragment">
    
- 可微：如果`$\text{dom}f$`为开集，且函数的导数
`$$\nabla f(x)=(\frac{\partial f(x)}{\partial x_1};\frac{\partial f(x)}{\partial x_2};...;\frac{\partial f(x)}{\partial x_n})$$`
对所有定义域中的值都存在，则函数`$f$`可微

</span>

<span class="fragment">
    
一阶条件：对于可微函数`$f$`,如果`$\text{dom}f$`为凸集，则`$f$`为凸函数当且仅当
`$$f(y)\geq f(x)+\nabla f(x)^T(y-x),\quad \forall ~x,y\in\operatorname{dom}f$$`

<div style="float:right;position:absolute; top: 470px; right: 50px; width: 180px; font-size: 26px">意义：凸函数在局部的一阶泰勒展开是对函数值的低估</div>

<div class="right5">
    <img src="../img/lec3/2.png" width=401px height=149px  >
</div>
</span>



##### 凸函数的最小值
---
假设对于凸函数`$f$`, 存在某个`$x_0$`, 使得`$\nabla f(x_0)=0$`

<div class="right5">
    <img src="../img/lec3/3.png" width=551px height=209px  >
</div>

则对任意的`$y\in\operatorname{dom}f$`, `$f(y)\geq f(x_0)$`



##### 定义3：二阶条件

---
<span class="fragment">
    
- 二阶可微：如果dom`$f$`为开集，且函数的Hessian矩阵满足`$\nabla^2f(x)\in S^n$`
`$$\nabla^2f(x)_{ij}=\frac{\partial^2f(x)}{\partial x_i\partial x_j},i,j=1,...,n$$`
对所有定义域中的值都存在，则函数`$f$`二阶可微
</span>

<span class="fragment">

二阶条件：对于二阶可微函数`$f$`,如果`$\text{dom}f$`为凸集, `$f$`为凸函数当且仅当
`$$\nabla^2f(x)\succeq0,\quad\forall x\in\operatorname{dom}f$$`
</span>

<span class="fragment">
    
- 如果对所有定义域内的x满足`$\nabla^2f(x)\succ0$`,则`$f$`为严格凸函数
- 几何解释
</span>



##### 目录
---

- <p class="content"><h2>凸函数的定义</h2></p>


- <p class="content"><h4>常见的凸函数</h4></p>


- <p class="content"><h2>保持凸性的操作</h2></p>



##### 一维空间举例
---
凸函数
- 仿射函数：`$ax+b,\forall a,b\in\mathbb{R}$`
- 指数函数：`$e^{ax},\forall a\in\mathbb{R}$`
- 幂函数：`$x^a$ on $\mathbb{R}_{++},\forall a\geq1$ or $a\leq0$`
- 负熵：`$x\log x$ on $\mathbb{R}_{++}$`

<span class="fragment">
    
凹函数
- 仿射函数：`$ax+b,\forall a,b\in\mathbb{R}$`
- 幂函数：`$x^\alpha$ on $\mathbb{R}_{++},\forall0\leq\alpha\leq1$`
- 对数函数：`$\log x$` on $\mathbb{R}_{++}$
</span>



##### 向量范数(norm)
---

常见的范数函数
- L1范数：`$\|x\|_1=|x_1|+|x_2|+\cdots+|x_n|$`
- L2范数：`$\left\|x\right\|_2=\sqrt{x_1^2+\cdots+x_n^2}$`
- `$l_{\infty}$`范数`$:\left\|x\right\|_\infty=\max(|x_1|,...,|x_n|)$`
- `$l_p$`范数：`$\left\|x\right\|_p=(|x_1|^p+\cdots+|x_n|^p)^{1/p},p\geq1$`


<span class="fragment">
    
范数是一个函数$p$, 满足以下性质：
- 非负性：`$\forall x\in X,p(x)\geq0$ `
- 齐次性：`$p(sx)=|s|p(x)$ `
- 正定性：`$p(x)=0$ iff $x=0$ `
- 三角不等式：`$p(x+y)\leq p(x)+p(y)$`

</span>



##### 多维空间`$\mathbb{R}^n$`举例

---

<span class="fragment">

仿射函数：`$f(x)=a^Tx+b$`
</span>

<span class="fragment">
    
范数函数`$:\|x\|_p=(\sum_{i=1}^n|x_i|^p)^{\frac{1}{p}}$for $p\geq1;$`
- 证明
</span>

<span class="fragment">
    
最大值函数：`$f( x) = \max \left \{  x_1, . . . , x_n\right \},x\in\mathbb{R}^n$`
- 证明
</span>

<span class="fragment">

L0范数 (x中非零元素的个数) 是否为凸函数
- 请证明(作业)
</span>



##### 例-二次函数
---

- 二次函数：`$f(x)=\frac12x^TPx+q^Tx+r,P\in S^n$`
`$$\nabla f(x)=Px+q,\quad\nabla^2f(x)=P$$`
当P为半正定矩阵(`$P\succeq 0$`)时为凸函数


<span class="fragment">

- 最小二乘目标函数：`$f(x)=\left|\left|Ax-b\right|\right|_2^2$`
`$$\nabla f(x)=2A^T(Ax-b),\quad\nabla^2f(x)=2A^TA$$`
对任意的A都为凸函数
</span>




##### 保持凸性的操作
---

验证一个函数是否是凸函数的方法

- <p style="margin: 0 0 20px 0; font-size:30px">根据3种定义</p>
- <p style="margin: 0 0 20px 0; font-size:30px">验证函数是由多个相对简单的凸函数通过一些保持凸性的操作来得到</p>



##### 目录
---

- <p class="content"><h2>凸函数的定义</h2></p>


- <p class="content"><h2>常见的凸函数</h2></p>


- <p class="content"><h4>保持凸性的操作</h4></p>



##### 保持凸性的操作1：非负加权和
---

命题：若`$f_1,...,f_m$`为凸函数, 则`$f=\sum_{i=1}^mw_if_i$` 为凸函数, `$w_i\geq0$`

证明：
- 定义域是否为凸集
- 根据定义1



##### 补充知识：最大值/上确界
---
最大值
- max: 最大值(maximum)
- min: 最小值(minimum)


<span class="fragment">
    
上确界与下确界
- sup: 上确界(supremum)
    - 考虑一个实数集合`$M$`. 如果有一个实数`$S$`，使得M中任何数都不超过`$S$`,那么就称`$S$`是`$M$`的一个上界。
    - 在所有那些上界中如果有一个最小的上界，就称为`$M$`的上确界。
- inf: 下确界(infimum)
</span>



##### 保持凸性的操作2：最大值/上确界
---
   
命题: 若`$f_1,...,f_m$`为凸函数, 则`$f(x)=\max\{f_1(x),...,f_m(x)\}$`为凸函数
- 证明：

<div class="bottom5"></div>

<span class="fragment">
    
命题: 若`$f(x,y)$`对所有`$y\in A$`为关于`$x$`的凸函数, 则`$g(x)=\sup_{y\in A} f(x,y)$`为凸函数
</span>




##### 保持凸性的操作3：标量函数的组合
---

对于函数`$g{:}\mathbb{R}^n\to \mathbb{R}^k$`与函数`$h{:}\mathbb{R}^k\to \mathbb{R}$`,函数组合为`$f(x)=h(g(x))$`
- 考虑$n=k=1$的情况
- $f$为凸函数如果：`$\begin{cases}\mathrm{g}\text{是凸函数，h是凸函数，h递增}\\\mathrm{g}\text{是凹函数，h是凸函数，h递减}\end{cases}$`
`$$f''(x)=h''(g(x))g'(x)^2+h'(g(x))g''(x).$$`

<span class="fragment">
    
例：
- `$\exp g(x)$`当$g$是凸函数时为凸函数
- $1/g(x)$当$g$是凹函数且为正时为凸函数
</span>



##### 作业
---

- 1.证明：如果$S_1$与$S_2$为$\mathbb{R}^{m+n}$上的凸集，则它们的部分和也是凸集.
部分和定义： 
`$$S=\{(x,y_1 +y_2)|x\in \mathbb{R}^m, y_1,y_2  \in \mathbb{R}^n,(x,y_1)\in S_1,(x,y_2) \in S_2\}$$`
- 2.证明：球$B(x_c,r)$是凸集
- 3.L0范数 (x中非零元素的个数) 是否为凸函数
- 4.证明：二次线性比函数`$f(x,y)=\mathrm{x}^2/y$`对所有的`$y>0$`为凸函数;

<div class="right5">
    <img src="../img/lec3/4.png" width=251px height=139px  >
</div>



<div class="bottom30"></div>

# 谢 谢 ! ! !



##### 分离超平面定理
---

<div class="right5">
    <img src="..\img\lec2\12.png" width=851px height=509px  >
</div>





##### 支撑超平面定理

---

**定义 2.15** (支撑超平面) 给定集合`$C$`及其边界上一点`$x_0$`,如果`$a\neq0$`
满足`$a^\mathrm{T}x\leqslant a^\mathrm{T}x_0,\forall x\in C$`,那么称集合
`$$\{\:x\:|\:a^\mathrm{T}x=a^\mathrm{T}x_0\:\}$$`
为`$C$`在边界点$x_0$处的支撑超平面.

<div class="bottom12"></div>

该超平面经过点`$x_0$`，并将集合`$C$`置于其一侧。从几何上来说，超平面`$\{x|a^Tx=a^Tx_0\}$`与集合$C$在点`$x_0$`处相切并且半空间 `$\{x|a^Tx\leq a^Tx_0\}$`包含`$C.$`
<div class="right5">
    <img src="..\img\lec2\13.png" style="float:right;position:absolute; top: 160px; right: 40px" width=351px height=289px  >
</div>

**定理 2.7** (支撑超平面定理`$[4]^{\text{推论 11.6.1}}$`)如果`$C$`是凸集，则在`$C$`的任
意边界点处都存在支撑超平面.
