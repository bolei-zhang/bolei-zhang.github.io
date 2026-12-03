<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 最优性理论

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>





##### 回顾
---
<div style="margin: -20px  -10px 0;">
    
凸集
- 集合中任意两点所组成的线段仍然在该集合中
</div>

凸函数
- 定义一: 如果 `$\operatorname{dom}f$` 为凸集,且 `$f\left( {{\theta x} + \left( {1 - \theta }\right) y}\right) \leq {\theta f}\left( x\right) +\left( {1 - \theta }\right) f\left( y\right)$` 对所有的 `$x, y \in \operatorname{dom}f,0 \leq \theta \leq 1$`成立
- 定义二: 对于可微函数 `$f$` ,如果 `$\operatorname{dom}f$` 为凸集,则 `$f$`为凸函数当且仅当 `$f\left( y\right) \geq f\left( x\right) + \nabla f{\left( x\right) }^{T}\left( {y - x}\right)$` ,对所有的 `$x, y \in \operatorname{dom}f$` 成立
- 定义三: 对于二阶可微函数 `$f$` ,如果dom `$f$` 为凸集,则 `$f$` 为凸函数当且仅当 `${\nabla }^{2}f\left( x\right) \succcurlyeq 0$` ,对所有 `$x \in \operatorname{dom}f$` 成立

凸优化问题
- 标准形式
- 局部最优` $=$` 全局最优
- 最优条件: `$x \in X$` 最优 `$\Leftrightarrow \nabla {f}_{0}^{T}\left( x\right) \left( {y - x}\right) \geq 0$` for all `$y \in X$`



##### 目录
---

- <p class="content"><h4>拉格朗日函数</h4></p>

- <p class="content"><h2>最优性条件</h2></p>

- <p class="content"><h2>互补松弛与KKT条件</h2></p>



##### 一般优化问题（原始问题）
---

`$$\begin{aligned} \min \quad &f_0(x) \\ \text{s.t.}\quad & f_{i}(x) \leq 0, i= 1, . . . , m, \\& h_i(x) = 0, i= 1, . . . , p \end{aligned}$$`

- `$x \in {R}^{n}$`
- `$D = \mathop{\bigcap }\limits_{{i = 0}}^{m}\operatorname{dom}{f}_{i} \cap \mathop{\bigcap }\limits_{{i = 1}}^{p}\operatorname{dom}{h}_{i}$`
- `$X = \{ x \in D 且所有约束条件可以满足 \}$`
- `${p}^{ * }$` 为最优值

不一定是凸优化问题!



##### 拉格朗日函数
---

`$$\begin{aligned} \min \quad &f_0(x) \\ \text{s.t.}\quad & f_{i}(x) \leq 0, i= 1, . . . , m, \\& h_i(x) = 0, i= 1, . . . , p \end{aligned}$$`

拉格朗日函数 (Lagrangian function)
- 给该问题中的每一个约束指定一个拉格朗日乘子`$\lambda, \nu$`, 以乘子为加权系数将约束增加到目标函数中
- `$L: {\mathbb{R}}^{n} \times {\mathbb{R}}^{\mathrm{m}} \times {\mathbb{R}}^{p} \rightarrow \mathbb{R}$`, 其中定义域为`$D \times {\mathbb{R}}^{\mathrm{m}} \times {\mathbb{R}}^{p}$`,
`$$
L\left( {x,\lambda, v}\right) = {f}_{0}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}{f}_{i}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu}_{i}{h}_{i}\left( x\right)
$$`



##### 拉格朗日对偶函数
---
拉格朗日对偶函数(Lagrange Function/Dual Function)

`$$\begin{aligned}g\left( {\lambda, v}\right) &= \mathop{\inf }\limits_{{x \in D}}L\left( {x,\lambda, v}\right)\\
&= \mathop{\inf }\limits_{{x \in D}}\left( {{f}_{0}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}{f}_{i}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu}_{i}{h}_{i}\left( x\right) }\right)\end{aligned}$$`

- `$\lambda \in {\mathbb{R}}^{m}, \nu \in {\mathbb{R}}^{p}$`



##### 对偶函数性质一
---
<div style="margin: -20px  -10px 0;">
    
弱对偶理论: 如果 $\lambda \geq 0$ ,则 $g\left( {\lambda, v}\right) \leq {p}^{ * }$
</div>

<div style="margin: -40px  -10px 0;">
    
<div class="right5">
    <img src="../img/lec5/1.png" width=401px height=309px style="float:left;position:absolute; top: 140px; left: 50px"  >
</div>

<div class="right5">
    <img src="../img/lec5/2.png" width=401px height=309px style="float:right;position:absolute; top: 140px; right: 50px" >
</div>
</div>

<div class="bottom40"></div>
<div class="bottom5"></div>

- 优化目标：`$\min f_0(x)$`，约束条件： `$f_1(x)\leq 0$`
- 实线: 目标函数 `${f}_{0}$`
- 虚线: `${f}_{1} \leq 0$`
- 点虚线: 拉格朗日 `${f}_{0} + \lambda {f}_{1} : \lambda = {0.1},{0.2},\ldots ,{1.0}$`
- 可行解集: `$\left\lbrack {-{0.46},{0.46}}\right\rbrack$`



##### 对偶函数性质二
---
性质: 对偶函数为凹函数

`$$\begin{aligned}
g\left( {\lambda ,\nu }\right) &= \mathop{\inf }\limits_{{x \in \mathcal{D}}}L\left( {x,\lambda ,\nu }\right) \\&= \mathop{\inf }\limits_{{x \in \mathcal{D}}}\left( {{f}_{0}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}{f}_{i}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}{h}_{i}\left( x\right) }\right)\end{aligned}
$$`

- 命题: 若 `${f}_{1},\ldots ,{f}_{m}$` 为凸函数,则 `$f\left( x\right) = \max \left\{ {{f}_{1}\left( x\right) ,\ldots ,{f}_{m}\left( x\right) }\right\}$`为凸函数
- 命题: 若 `$f\left( {x, y}\right)$` 对所有 `$y \in A$` 为关于 `$\mathrm{x}$ `的凸函数,则 `$f\left( x\right) =\sup_{y\in A} 𝑓(𝑥,𝑦)$` 为凸函数



##### 例1 
---

`$$\begin{aligned}\min \quad &{x}^{T}x \\ \text{s.t.} \quad &Ax = b\end{aligned}$$`

- `$x \in {\mathbb{R}}^{n}, b \in {\mathbb{R}}^{p}, A \in {\mathbb{R}}^{p \times n}$`



##### 例2
---
`$$\begin{aligned}\min \quad &c^Tx, \\ \text{s. t.} \quad &{Ax} = b, x \geq 0\end{aligned}$$`



##### 例3
---
`$$\begin{aligned}\min \quad &x^TWx, \\ \text{s. t.} \quad &x_i = \pm 1, i=1, ..., m \end{aligned}$$`




##### 拉格朗日对偶问题
---
对于每一对满足$\lambda \geq 0$ 的 $(\lambda,\nu)$，拉格朗日对偶函数（Lagrange dual function）为原始优化问题的最优值$p^*$提供了一个下界。因此，我们得到了一个依赖于参数$\lambda$和$\nu$的下界。一个自然的问题是：从拉格朗日对偶函数中能得到的最佳下界是什么？

`$$
\begin{aligned}
\max \quad &g(\lambda,\nu)\\
\text{s.t.} \quad & \lambda \geq 0
\end{aligned}
$$`

- 对偶可行：满足$\lambda \geq 0, g(\lambda, \nu) > -\infty$
- 最优拉格朗日乘子：$(\lambda^*, \nu^*)$



##### 例1 
---
`$$\begin{aligned}\min \quad &c^Tx, \\ \text{s. t.} \quad &{Ax} = b, x \geq 0\end{aligned}$$`



##### 例2
---
`$$\begin{aligned}\min \quad &c^Tx, \\ \text{s. t.} \quad &Ax\leq b \end{aligned}$$`



##### 函数的共轭
---
函数共轭:

`$$
{f}^{ * }\text{是}f\text{的共轭,若}{f}^{ * }\left( y\right) = \mathop{\sup }\limits_{{x \in \operatorname{dom}f}}\left( {{y}^{T}x - f\left( x\right) }\right)
$$`

拉格朗日对偶函数(Lagrange Function/Dual Function)

`$$
\begin{aligned} g\left( {\lambda, v}\right) &= \mathop{\inf }\limits_{{x \in D}}L\left( {x,\lambda, v}\right)\\
&= \mathop{\inf }\limits_{{x \in D}}\left( {{f}_{0}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}{f}_{i}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{v}_{i}{h}_{i}\left( x\right) }\right)\end{aligned}
$$`



##### 作业
---
一、 求以下原始问题的对偶问题

<div style="font-size: 32px; margin: -10px  -60px -30px;">

`$$\begin{aligned}
\min \quad &x^Tx \\
\text{s.t.} \quad &Ax=b.
\end{aligned}$$`

</div>

二、 求以下原始问题的对偶问题

<div style="font-size: 32px; margin: -10px  -60px -30px;">

`$$\begin{aligned}
\min \quad &1/2 x^TP_0x +q_0^Tx +r_0\\
\text{s.t.} \quad &1/2 x^TP_ix +q_i^Tx +r_i\leq 0, i=1,...,m.
\end{aligned}$$`

其中$P_0 \in S^n_{++}, P_i \in S^n_{+}, i=1,...,m$

</div>

三、 求以下原始问题的对偶问题 

<div style="font-size: 32px; margin: -10px  -60px 0;">

`$$\begin{aligned}
\min \quad &\sum_{i=1}^n x_i \log x_i \\
\text{s.t.} \quad &Ax \leq b, 1^Tx=1
\end{aligned}$$`



##### 目录
---

- <p class="content"><h2>拉格朗日函数</h2></p>

- <p class="content"><h4>最优性条件</h4></p>

- <p class="content"><h2>互补松弛与KKT条件</h2></p>




##### 对偶间隙 (duality gap)
---
对偶问题为凸优化问题

`${p}^{ * } - {d}^{ * }$` : 对偶间隙 (duality gap)

弱对偶 (weak duality) : `${d}^{ * } \leq {p}^{ * }$`
- 对凸优化问题与非凸优化问题都成立
- 用于找到一个原问题的下界

强对偶 (strong duality) : `${d}^{ * } = {p}^{ * }$`



##### 相对内点集 (relative interior)
---
定义 (相对内点集) 给定集合 `$\mathcal{D}$` ,记其仿射包为 `$\operatorname{affine}\mathcal{D}$`. 集合 `$\mathcal{D}$` 的相对内点集定义为

`$$\mathbf{relint} \mathcal{D} = \{ x \in \mathcal{D} \mid \exists r > 0 ,使得 B\left( {x, r}\right) \cap \operatorname{affine}\mathcal{D} \subseteq \mathcal{D}\}$$`.

- `$B\left( {x, r}\right)$` : 以 `$x$` 为中心的球



##### Slater条件
---
强对偶成立的充分条件

- 对于一个凸优化问题
`$$\begin{aligned} \min \quad &f_0(x) \\ \text{s.t.}\quad & f_{i}(x) \leq 0, i= 1, . . . , m, \\& Ax=b \end{aligned}$$`
- Slater条件: 对以上的凸优化问题,存在 `$x \in \operatorname{relint}D$` ,满足
$$
{f}_{i}\left( x\right) < 0, i = 1,\ldots, m,\;\mathrm{{Ax}} = \mathrm{b}
$$
    - 则称为Slater条件,此时 `${d}^{ * } = {p}^{ * }$`
    - 对大多数凸优化问题, slater条件都成立; 对非凸问题, 强对偶也可能存在
- 弱Slater条件：若不等式约束为仿射时,只要可行域非空,必有 `${d}^{ * } = {p}^{ * }$`



##### `${d}^{ * } \leq {p}^{ * }$`
---
几何解释
<div style="font-size: 32px; margin: -30px 0 -10px 0;">

`$$\begin{aligned} \min \quad &f_0(x) \\ \text{s.t.}\quad & f_1(x)\leq 0, i=1,..., m. \end{aligned}$$`
</div>

- `$G = \left\{ {\left( {{f}_{1}\left( x\right) ,{f}_{0}\left( x\right) }\right) \mid x \in D}\right\}$`
- `${p}^{ * } = \inf \{ t \mid \left( {u, t}\right) \in G, u \leq 0\}$`
- `$g\left( \lambda \right) = \inf \{ {\lambda u} + t \mid \left( {u, t}\right) \in G\}$`

<div class="right5">
    <img src="../img/lec5/3.png" width=801px height=249px  >
</div>



##### `${d}^{ * } = {p}^{ * }$`
---
几何解释

`$$\begin{aligned} \min \quad &f_0(x) \\ \text{s.t.}\quad & f_1(x)\leq 0, i=1,..., m. \end{aligned}$$`


- `$G = \left\{ {\left( {{f}_{1}\left( x\right) ,{f}_{0}\left( x\right) }\right) \mid x \in D}\right\}$`
- `${p}^{ * } = \inf \{ t \mid \left( {u, t}\right) \in G, u \leq 0\}$`
- `$g\left( \lambda \right) = \inf \{ {\lambda u} + t \mid \left( {u, t}\right) \in G\}$`



##### ${d}^{ * } = {p}^{ * }$
---
鞍点解释
- 极小极大不等式

<div class="right5">
    <img src="../img/lec5/4.png" style="float:right;position:absolute; top: 180px; right: 10px" width=391px height=349px  >
</div>

<div style="font-size: 30px; margin: 0px 80px -10px -100px;">

$$
\mathop{\sup }\limits_{{\lambda \geq 0}}\mathop{\inf }\limits_{{x \in D}}L\left( {x,\lambda }\right) \leq \mathop{\inf }\limits_{{x \in D}}\mathop{\sup }\limits_{{\lambda \geq 0}}L\left( {x,\lambda }\right)
$$

$$
{d}^{ * } \leq {p}^{ * }
$$
</div>

<div class="bottom10"></div>

鞍点定理
- 对一般的优化问题
- 拉格朗日函数有鞍点 `$\Leftrightarrow$` 该点为原始/对偶问题的最优解,对偶间隙为 0



##### 根据对偶间隙求 $\epsilon$ 次优解
---
如果 `$x$` 是原始问题的可行解, `$\lambda, v$` 是对偶问题的可行解,则存在

<div style="font-size: 32px; margin: -20px  -10px 0;">

`$$
{f}_{0}\left( x\right) - {p}^{ * } \leq {f}_{0}\left( x\right) - g\left( {\lambda, v}\right)
$$`
</div>

`$\varepsilon$` -次优解集 ( `$\varepsilon$` -suboptimal set)

<div style="font-size: 32px; margin: -20px  -10px 0;">

`$$
{X}_{\varepsilon } = \left\{ {x \mid x \in {\mathrm{X}}_{f},{f}_{0}\left( x\right) \leq {p}^{ * } + \varepsilon }\right\}
$$`
</div>

`$\varepsilon = {f}_{0}\left( x\right) - g\left( {\lambda, v}\right)$`

原始问题可行解` $x$` 与对偶问题可行解 `$\lambda, v$` 对应的对偶间隙

<div style="font-size: 32px; margin: -20px  -10px 0;">

`$${p}^{ * } \in \left\lbrack {g\left( {\lambda, v}\right) ,{f}_{0}\left( x\right) }\right\rbrack$$`
</div>

<div style="font-size: 32px; margin: -20px  -10px 0;">

`$${d}^{ * } \in \left\lbrack {g\left( {\lambda, v}\right) ,{f}_{0}\left( x\right) }\right\rbrack$$`
</div>



##### 算法
---
假设一个算法可以产生序列的可行解:
- $
{x}^{\left( k\right) },\left( {{\lambda }^{\left( k\right) },{v}^{\left( k\right) }}\right) \text{, for}~~k = 1,2,\ldots
$

预先设定一个期望的间隙值 `${\varepsilon }_{abs}$`

不断生成可行解, 直至

`$$
{f}_{0}\left( {x}^{\left( k\right) }\right) - g\left( {{\lambda }^{\left( k\right) },{\nu }^{\left( k\right) }}\right) \leq {\epsilon }_{\mathrm{{abs}}}
$$`

则 `${x}^{\left( k\right) }$` 是 `${\varepsilon }_{abs}$` -次优解



##### 互补松弛 (complementary slackness)
---
假设强对偶成立, `${x}^{ * }$` 为原问题的最优解, `${\lambda }^{ * },{\nu}^{ * }$` 为对偶问题的最优解

<div style="font-size: 32px; margin: -20px  -10px 0;">

`$$\begin{aligned}
{f}_{0}\left( {x}^{ \star }\right) &= g\left( {{\lambda }^{ \star },{\nu }^{ \star }}\right) \\ 
&= \mathop{\inf }\limits_{x}\left( {{f}_{0}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}^{ \star }{f}_{i}\left( x\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}^{ \star }{h}_{i}\left( x\right) }\right) \\
& \leq \;{f}_{0}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}^{ \star }{f}_{i}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}^{ \star }{h}_{i}\left( {x}^{ \star }\right)\\
&\leq \;{f}_{0}\left( {x}^{ \star }\right) .
\end{aligned}$$`
</div>

<div class="bottom10"></div>

- 结论 `$1 : {x}^{ * }$` 最小化 `$L\left( {x,{\lambda }^{ * },{\nu}^{ * }}\right)$` .
- 结论2: `${\lambda }_{i}^{ * }{f}_{i}\left( {x}^{ * }\right) = 0, i = 1,\ldots, m$` . (互补松弛 complementary slackness)



##### 目录
---

- <p class="content"><h2>拉格朗日函数</h2></p>

- <p class="content"><h2>最优性条件</h2></p>

- <p class="content"><h4>互补松弛与KKT条件</h4></p>



##### 互补松弛 (complementary slackness)
---
`$$
{\lambda }_{i}^{ * }{f}_{i}\left( {x}^{ * }\right) = 0,\;i = 1,\ldots, m
$$`

- 如果 `${\lambda }_{i}^{ * } > 0$`, 则 `${f}_{i}\left( {x}^{ * }\right) = 0$`
- 如果 `${f}_{i}\left( {x}^{ * }\right) < 0$`, 则 `${\lambda }_{i}^{ * } = 0$`



##### KKT条件 (一般可微优化问题)
---
假设 `${f}_{0},{f}_{1},\ldots ,{f}_{m},{h}_{1},\ldots ,{h}_{p}$` 都是可微的,但不一定为凸函数

假设强对偶成立, `${x}^{ * }$` 为原问题的最优解, `${\lambda }^{ * },{v}^{ * }$` 为对偶问题的最优解

由于 `${x}^{ * }$` 最小化 `$L\left( {x,{\lambda }^{ * },{v}^{ * }}\right)$` ,因此该点的梯度为 0

<div style="font-size: 30px; margin: -20px 0 -20px 0;">

`$$
\nabla {f}_{0}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}^{ \star }\nabla {f}_{i}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}^{ \star }\nabla {h}_{i}\left( {x}^{ \star }\right) = 0.
$$`
</div>

<span class="fragment">

`$\mathrm{{KKT}}$` 条件:

<div style="font-size: 28px; margin: -40px  -60px 0;">

`$$\begin{aligned}
 {f}_{i}\left( {x}^{ \star }\right) & \leq 0,\;i = 1,\ldots, m \\
 {h}_{i}\left( {x}^{ \star }\right) & = 0,\;i = 1,\ldots, p \\
{\lambda }_{i}^{ \star } & \geq 0,~i = 1,\ldots, m \\
{\lambda }_{i}^{ \star }{f}_{i}\left( {x}^{ \star }\right) \; &= 0,\;i = 1,\ldots, m\\
\nabla {f}_{0}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}^{ \star }\nabla {f}_{i}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}^{ \star }\nabla {h}_{i}\left( {x}^{ \star }\right) & = 0, 
\end{aligned}$$`
</div>
</span>



##### KKT条件 (可微凸优化问题)
---
假设 `${f}_{0},{f}_{1},\ldots ,{f}_{m},{h}_{1},\ldots ,{h}_{p}$` 都是可微的,且该问题为凸优化问题

KKT条件是强对偶的充分必要条件

- 证明: 假设 `$\left( {\widetilde{x},\widetilde{\lambda },\widetilde{v}}\right)$` 为满足KKT条件一个可行解
`$$\begin{aligned}
g\left( {\widetilde{\lambda },\widetilde{\nu }}\right) &= L\left( {\widetilde{x},\widetilde{\lambda },\widetilde{\nu }}\right)\\
&= {f}_{0}\left( \widetilde{x}\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\widetilde{\lambda }}_{i}{f}_{i}\left( \widetilde{x}\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\widetilde{\nu }}_{i}{h}_{i}\left( \widetilde{x}\right) \\
&= {f}_{0}\left( \widetilde{x}\right)
\end{aligned}$$`
- 可以得到： `$\widetilde{x},\left( {\widetilde{\lambda },\widetilde{v}}\right)$` 满足强对偶,同时为原始与对偶问题的最优解



##### KKT条件的意义
---
对一般可微的优化问题 (不一定为凸)
- 对偶间隙为 `$0 \Rightarrow \mathrm{{KKT}}$` 条件成立

对可微的凸优化问题
- 对偶间隙为 `$0 \Leftrightarrow \mathrm{{KKT}}$` 条件成立

意义
- 如果一个凸优化问题, 存在很多约束条件, 则往往难以求解
- 很多凸优化问题可以通过求解 `$\mathrm{{KKT}}$` 条件来解决



##### 例: 等式约束的QP问题
---
`$$\begin{aligned} \min \quad & \left( {1/2}\right) {x}^{T}{Px} + {q}^{T}x + r, \\ \text{s.t.} \quad &{Ax} = b\end{aligned}$$`
- `$P \in {S}_{ + }^{n}$`



##### 例: 最大熵问题
---
`$$\begin{aligned}
\min \quad & \mathop{\sum }\limits_{{i = 1}}^{n}{x}_{i}\log {x}_{i} \\ \text{s.t.} \quad & x \geq 0, \\ &{\mathbf{1}}^{\top }x = 1.
\end{aligned}$$`



##### 例: Water filling问题
---
`$$\begin{aligned} \min \quad & - \mathop{\sum }\limits_{{i = 1}}^{n}\log \left( {{\alpha }_{i} + {x}_{i}}\right)\\
\text{s.t.} \quad &\;x \succcurlyeq 0,\;{\mathbf{1}}^{T}x = 1,
\end{aligned}$$`

<span class="fragment">
    
<div class="right5">
    <img src="../img/lec5/5.png" width=451px height=259px  >
</div>
</span>



##### 支持向量机 (support vector machine)
---
<div class="right5">
    <img src="../img/lec5/6.png" width=701px height=469px  >
</div>




##### 作业
---
一、 求以下问题的 `$\mathrm{{KKT}}$` 条件和对应的最优解:

<div style="font-size: 32px; margin: -10px  -60px 0;">

`$$\begin{aligned}
\min_{{x \in {\mathbb{R}}^{2}}} \quad & {x}_{1} \\
\text{s.t.} \quad &{16} - {\left( {x}_{1} - 4\right) }^{2} - {x}_{2}^{2} \geq 0\text{,}\\
&{x}_{1}^{2} + {\left( {x}_{2} - 2\right) }^{2} - 4 = 0.
\end{aligned}$$`

</div>

二、 以下优化问题是否为凸优化问题, 求出最优解. 写出该问题的对偶问题, 并求出对偶问题的最优解以及对偶间隙

<div style="font-size: 32px; margin: -10px  -60px 0;">

$$
\mathop{\min }\limits_{{x \in \mathbb{R}, y > 0}}{e}^{-x},\text{ s.t. } \frac{{x}^{2}}{y} \leq 0.
$$
</div>



##### 实验二
---
使用最小二乘对房屋价格（数据集:题目1数据.xlsx）进行拟合，需要对前350行作为拟合，并在351-414行上测试拟合结果，并对测试数据输出评价指标均方误差。

一、 使用CVXOPT实现最小二乘;

二、 对优化目标增加 `$\mathrm{L}2$` 范数约束;

三、 对以上情况,分别测试从 `${0.01},{0.1},1,{10},{100},{1000}$` 不同的拉格朗日乘子 `$\lambda$` 的时候,优化的参数在训练数据和测试数据的均方误差,并以拉格朗日乘子 `$\lambda$` 为横坐标 (log),均方误差为纵坐标, 画出曲线图

