<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 凸优化问题

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 凸集
---
凸集

- 一个集合C是凸集，则集合中任意两点所组成的线段仍然在该集合中
`$$\forall x_1,x_2\in C,0\leq\theta\leq1 \Rightarrow\theta x_1+(1-\theta)x_2\in C $$`

重要的凸集
- 超平面、半空间、多面体
- 对称半正定矩阵集合
- 球、椭球

凸集的证明
- 定义
- 保凸的运算：凸集的交集、凸集的仿射变换



##### 凸函数
---
定义
1. 对于一个函数$f{:}\mathbb{R}^n\to\mathbb{R}$,如果dom$f$为凸集，且
`$$f(\theta x+(1-\theta)y)\leq\theta f(x)+(1-\theta)f(y)$$`
对所有的`$x,y\in$`dom`$f,0\leq\theta\leq1$`成立，则`$f$`为(下)凸函数
2. 一阶条件：对于可微函数`$f$`,如果dom`$f$`为开凸集，则`$f$`为凸函数当且仅当
`$$f(y)\geq f(x)+\nabla f(x)^T(y-x)\quad\text{for all}~x,y\in\operatorname{dom}f$$`
3. 对于二阶可微函数`$f$`,如果定义域为开凸集，`$f$`为凸函数当且仅当
`$$\nabla^2f(x)\succeq0\quad\text{for all}~x\in\operatorname{dom}f$$`



##### 凸函数
---
常见的凸函数
- 负熵：`$x \log x$` on `$\mathbb{R}_{++}$`
- 范数函数`$:\|x\|_p=(\sum_{i=1}^n|x_i|^p)^{\frac1p}$` for `$1\leq p<\infty;$`
- `$ f(x)=\max\left\{\mathrm{x}_{1},...,\mathrm{x}_{\mathrm{n}}\right\}, x\in \mathbb{R}^n$`

保凸的运算
- 非负加权和、与仿射映射复合、逐点最大值
- 满足凸性与单调性条件的函数组合

函数的共轭
- `$\:f^{*}(y)=\sup_{x\in\mathrm{dom}\:f}(y^{T}x-f(x))$`



##### 目录
---

- <p class="content"><h4>标准形式</h4></p>


- <p class="content"><h2>凸优化问题</h2></p>


- <p class="content"><h2>典型优化问题</h2></p>



##### 一般优化问题
---
优化问题
`$$\min f_0(x),~~~~~~~~~~~~~~~~~~~~~~~~~~~~\\ \text{s.t.}~f_i( x) \leq 0,~i= 1,.., m,\\~~~~~~~h_i(x)=0,~i=1,...,p,$$`

其中
- `$ x=(x_1,x_2,...,x_n)\in\mathbb{R}^n$`: 优化变量 (optimization variable)
- `$ f_0{:}\mathbb{R}^n\to\mathbb{R}$`: 目标/损失/效用函数 (Objective/loss/utility function)
- `$f_i{:}\mathbb{R}^n\to\mathbb{R},i=1,...,m$`: 不等式约束 (Inequality constraint)
- `$h_i{: }\mathbb{R} ^n\to \mathbb{R}, i=1, . . . , p$`: 等式约束 (Equality constraint)
- $m=p=0$: 无约束问题



##### 优化问题的最优解
---

 优化问题的域(domain): `$D=\bigcap_{i=0}^m \text{dom}f_i\cap\bigcap_{i=1}^p \text{dom} h_i$`

可行解集 (feasible set): `$X=\{x\in D$` 且所有约束条件可以满足`$\}$`

问题的最优值 (optimal value): `$p^*=\inf\{f_0(x)|x\in X\}$`

最优解 (optimal point/solution) : 若$x^*$可行，且$f_0(x^*)=p^*$

最优解集 (optimal set): `$X_{opt}=\{x|x\in X,f_0(x)=p^*\}$`

`$\varepsilon$`次优解集（`$\varepsilon\geq0$`） (`$\varepsilon$`-suboptimal set): `$X_{\varepsilon }= \{ x| x\in X, f_{0}( x) \leq p^{* }+ \varepsilon \}$`



##### 局部最优解 (Locally optimal)
---
`$x$`为局部最优解，如果 `$\exists R>0$`使得`$x$`为以下问题的最优解：

`$$\begin{aligned} \min_{\text{over} z} \quad &f_0(z) \\ \text{s.t.}\quad & f_{i}( z) \leq 0, i= 1, . . . , m, \\&h_i(z) = 0, i= 1, . . . , p, \\ &\|z-x\|_2\leq R \end{aligned}$$`

所有局部最优解构成的解集为`$X_{loc}$`

<div class="right5">
    <img src="../img/lec4/1.png" width=251px height=209px  style="float:right;position:absolute; top: 230px; right: 10px">
</div>



##### 不同解集的关系
---

<div class="right5">
    <img src="../img/lec4/2.png" width=701px height=409px  >
</div>



##### 目录
---

- <p class="content"><h2>标准形式</h2></p>


- <p class="content"><h4>凸优化问题</h4></p>


- <p class="content"><h2>典型优化问题</h2></p>



##### 凸优化问题
---
(狭义)凸优化问题的标准形式
`$$\begin{aligned}\min \quad &f_0(x)\\ \text{s.t.} \quad &f_{i}(x) \leq 0, i= 1, . . . , m, \\~~~~~~&h_i(x) = 0, i= 1, . . . , p \end{aligned}$$`

其中
- `$f_i{:}\mathbb{R}^n\to\mathbb{R},i=0,...,m$`: 凸函数
- `$h_i{:}\mathbb{R}^n\to\mathbb{R},i=1,...,p$`: 等式约束为仿射函数

性质：凸优化问题的可行解集为凸集



##### 例
---

`$$\begin{aligned}\min \quad &f_{0}(x)=x_{1}^{2}+x_{2}^{2}\\ \text{s.t.}\quad &f_{1}(x)=x_{1}/(1+x_{2}^{2})\leq0\\ &h_{1}(x)=(x_{1}+x_{2})^{2}=0
\end{aligned}$$`
- 是否为标准形式的凸优化问题？

<span class="fragment">
    
- 等价变换

`$$\begin{aligned} \min \quad &x_{1}^{2}+x_{2}^{2}\\ \text{s.t.} \quad &x_{1}\leq0 \\ &x_{1}+x_{2}=0\end{aligned}$$`
</span>



##### 例
---

`$$\begin{aligned} \max \quad &f_0(x) \\ \text{s.t.} \quad &f_i(x)\leq0,\quad i=1,...,m, \\ &a_i^Tx=b_i,\quad i=1,...,p\end{aligned}$$`
- 其中`$f_0:$` 凹函数, `$f_i:$` 凸函数


是否为凸优化问题



##### 重要性质：局部最优=全局最优
---
凸优化问题中，局部最优=全局最优
- 局部最优：存在`$R>0$`使得`$x$`为以下问题的最优解：
`$$\begin{aligned} \min_{\text{over} z} \quad &f_0(z) \\ \text{s.t.}\quad & f_{i}( z) \leq 0, i= 1, . . . , m, \\&h_i(z) = 0, i= 1, . . . , p, \\ &\|z-x\|_2\leq R \end{aligned}$$`
- 全局最优：`$p^* = \inf \{ f_0( x) | x\in X\}$, $f_0( x^* ) = p^*$`



##### 重要性质：局部最优=全局最优
---
证明：

<div class="right5">
    <img src="../img/lec4/3.png" width=501px height=409px  >
</div>



##### 最优条件（可微）
---
可微凸目标函数、凸可行集下的最优条件
- 凸函数的一阶条件
    - `$f_0$`可微，则`$f_0$`为凸函数`$\Rightarrow \text{dom}f_0$`为凸集
    - `$f_{0}(y)\ge f_{0}(x)+\nabla f_{0}^{T}(x)(y-x),\forall x,y\in\operatorname{dom}f_0$`

<span class="fragment">
    
- 最优条件
    - `$ x\in X$`最优`$\Longleftrightarrow \nabla f_0(x)^T(y-x)\geq 0,~ \forall~ y\in X.$`

<div class="right5">
    <img src="../img/lec4/4.png" width=301px height=209px  >
</div>

<div style="float:right;position:absolute; top: 440px; right: 40px; width: 280px; font-size: 26px">梯度非零时，沿梯度方向的单位方向导数最大</div>
</span>



##### 最优条件 (可微无约束)
---
可微凸函数、开定义域下的无约束问题：
- `$x$`为最优解的充分必要条件
`$$x\in\operatorname{dom}f_0,\quad\nabla f_0(x)=0$$`



##### 目录
---

- <p class="content"><h2>标准形式</h2></p>


- <p class="content"><h2>凸优化问题</h2></p>


- <p class="content"><h4>典型优化问题</h4></p>



##### 1. 线性规划 (Linear Programming)
---
<div style="margin: -20px 0 -60px 0; font-size: 24px">`$$\begin{aligned}\min \quad &c^Tx+ d, \\ \text{s.t.} \quad &Ax-b \leq 0\end{aligned}$$`</div>

<div class="right5">
    <img src="../img/lec4/5.png" style="float:right;position:absolute; top: 330px; right: 10px" width=301px height=269px  >
</div>

- `$c\in\mathbb{R}^n,d\in\mathbb{R}$`
- `$ A\in\mathbb{R}^{k\times n},b\in\mathbb{R}^{k}$`

<span class="fragment">

凸优化问题，目标函数和约束都是仿射函数

可行解集是多面体，虚线为等高线

对任意$y\in P$，有$\nabla f_0(x^*)^T(y-x^*)=c^T(y-x^*)\geq0$

单纯形法(simplex methods)
- 可行多面体存在顶点且最优值有限时，至少有一个顶点最优解
</span>



##### 例-生产调度问题
---
某工厂生产产品 A 和 B，每件产品分别带来利润 3 和 5。

- 原料 1：最多可用 4 单位，每件 A 消耗 1 单位，每件 B 消耗 2 单位。
- 原料 2：最多可用 3 单位，每件 A 消耗 1 单位，每件 B 消耗 1 单位。
- 问题： 如何确定 A 和 B 的生产数量，使利润最大？

<span class="fragment">

- $x_1= A$ 的数量，$x_2=B$的数量
- LP 形式

`$$
\begin{aligned}
\max \quad &3x_1 + 5x_2,\\
\text{s.t.} \quad&x_1 +2x_2\leq 4, x_1 +x_2 \leq 3, x_1, x_2 \geq 0
\end{aligned}
$$`
</span>



##### 2. 二次规划 (Quadratic Programming)
---
<div style="margin:-10px 0 -20px 0">

`$$\begin{aligned}&\text{min}&&(1/2)x^TPx+q^Tx+r\\&\text{s.t.}&&Ax \leq b\end{aligned}$$`

</div>

<span class="fragment">

- `$P\in S_+^n$`, 凸优化问题
- 可行解集是多面体，虚线为等高线

<div class="right5">
    <img src="../img/lec4/10.png" width=221px height=229px  >
</div>
</span>



##### 例-支持向量机（SVM）
---
<div style="-20px 0 0 0; font-size: 32px">

硬间隔SVM（数据线性可分）

`$$\begin{aligned}\min_{w,b} \quad &\frac{1}{2}||w||_2^2,\\s.t. \quad &y_i(w^Tx_i+b)\geq 1,\quad i=1,...,N\end{aligned}$$`

<div class="right5">
    <img src="../img/lec5/svm3.png" style="top: 330px; right: 10px" width=501px height=309px  >
</div>




##### 例-投资组合问题 (portfolio problem)
---
<div style="-20px 0 0 0; font-size: 32px">

`$$\begin{aligned}\max \quad &\sum_{i=1}^{n}x_{i}p_{i},\\s.t. \quad &\sum_{i=1}^{n}x_{i}\leq B,x_{i}\geq0\end{aligned}$$`
- 其中`$x_i$`为第`$i$`种产品的投资额，`$B$`为总资金，`$p_i$`为总回报率（本息/本金）
</div>

<span class="fragment">

在实际情况中，`$p_i$`一般为随机变量；以下以三种资产、回报互不相关为例

- `$\bar{p} = \mathbb{E}[p] = [1.05,1.05,1]^T$`
- `$\Sigma=\operatorname{Cov}(p)=\operatorname{diag}(1.2,2,0)$`，`$X=(x_1,...,x_n)^T$`

<div style="-20px 0 0 0; font-size: 32px">

`$$\begin{aligned}\min \quad &X^{T}\Sigma X\\\text{s.t.}\quad &\bar{p}^{T}X\geq r_{min},\mathbf{1}^{T}X=B,X\geq0\end{aligned}$$`
</div>
</span>



##### 3. 无约束凸优化问题
---
<div style="margin:-10px 0 -20px 0">

`$$\begin{aligned}&\text{min}&& f(x)\end{aligned}$$`

</div>

- $f$为凸函数



##### 例-最小二乘问题 (Least Squares Problem)
---
<div style="width: 500px">

`$$\min_w \quad ||Xw-y||_2^2$$`

<span class="fragment">

`$$ \min_w \quad \mathrm{w} ^TX^TXw- 2y^TXw+ y^Ty $$`

- 无约束QP问题
- 解析解（$X$列满秩时）：`$w^*=(X^TX)^{-1}X^Ty$`

</div>

<div class="right5">
    <img src="../img/lec4/12.png"  style="float:right;position:absolute; top: 180px; right: 10px" width=401px height=349px  >
</div>
</span>



##### 4. 正则化优化问题
---
- 岭回归（Ridge Regression），$\lambda\geq0$

`$$\begin{aligned}&\text{min}_x&&  ||Ax-b||_2^2 +\lambda ||x||_2^2\end{aligned}$$`

</div>

<span class="fragment">

- Lasso回归（Lasso），$\lambda\geq0$

`$$\begin{aligned}&\text{min}_x&&  ||Ax-b||_2^2 +\lambda ||x||_1\end{aligned}$$`

</div>
</span>



##### L1正则化与L2正则化
---

<div class="bottom10"></div>

<div class="right5">
    <img src="../img/lec4/13.png" width=801px height=379px  >
</div>



##### 5. 几何规划 (Geometric Programming)
---

`$$\begin{aligned}\text{min}_x \quad &f_0(x) \\\text{s.t.} \quad & f_i(x)\leq 1, i=1,...,m\\ &h_j(x)=1, j=1,...,p,\quad x\in\mathbb{R}_{++}^n \end{aligned}$$`


- $h_j$是正单项式：$c x_1^{a_1}x_2^{a_2}...x_n^{a_n}$, 其中$c>0, a_i\in\mathbb{R}$
- $f_i$（$i=0,...,m$）是正项式（posynomial）：$\sum_{k=1}^K c_k x_1^{a_{1k}}x_2^{a_{2k}}...x_n^{a_{nk}}$, 其中$c_k>0, a_{ik}\in\mathbb{R}$

<span class="fragment">

令$y_i = \log x_i$，对目标及约束函数取对数，证明变换后为等价的凸优化问题（作业）

</span>



##### 例-电路设计中的功耗优化问题
---
在集成电路设计中，我们要在满足性能要求的情况下 最小化功耗。

- 功耗 (Power) 与电路尺寸、频率可用正项式近似建模。
- 延迟 (Delay) 与尺寸、负载可用正项式近似建模。

<span class="fragment">

问题建模：

- 假设$x_1=晶体管宽度$, $x_2=电容值$
- 功耗函数: $P(x) = 2x_1^{0.5}x_2 + 3x_1^{-1}x_2^2$
- 延迟函数: $D(x) = x_1^{-0.8} + 4x_2^{0.5}$
- 目标：最小化功耗，同时要求延迟不超过1
</span>



##### 6. 最大熵问题（Maximum Entropy Problem）
---
<div style="margin:-10px 0 -20px 0">

`$$\begin{aligned}\text{max}_{p\in \mathbb{R}^n} \quad &-\sum_{i=1}^n p_i \log p_i \\\text{s.t.} \quad & \sum_{i=1}^n p_i =1, p_i \geq 0 \end{aligned}$$`

约定$0\log0=0$；在满足已知约束的条件下，选择熵最大的概率分布（即“最不带偏见”的分布）。

这在给定候选结果和约束下避免引入额外的分布偏好。



##### 例-自然语言处理
---

预测下一个词：

- 假设我们做一个语言模型，要预测句子："我爱____"
- 可能的候选词包括："你", "北京", "足球"
- 我们只知道约束信息：在训练语料中，“我爱”后面接人的概率大约是 70%

<span class="fragment">

问题建模：

- 假设概率分布为$(p_你, p_{北京}, p_{足球})$
- 约束: $p_你=0.7$
- 剩下的概率会平均分给北京和足球
</span>



##### 7. 整数规划 (非凸)
---
`$$\begin{aligned} \min \quad & c^\top x \\ \text{s.t.} \quad & Ax\leq  b, \\ &x_i\geq 0, i=1, 2, ..., n \\ &x_i\in \mathbb{Z}, i= 1, 2, ..., n\end{aligned}$$`

- 其中$\mathbb{Z}$为所有的整数集合



##### 8. 强化学习（RL）优化问题
---
强化学习：智能体通过与环境交互，学习使期望累计奖励最大的策略。

- 状态$s_t$：当前环境信息；动作$a_t$：智能体作出的选择
- 策略$\pi_\theta(a_t|s_t)$：在状态$s_t$下选择动作$a_t$的概率，$\theta$为待优化参数
- 执行动作后，环境给出奖励$r_t$并转移到下一状态$s_{t+1}$

<div style="font-size: 32px">

`$$\max_\theta\quad J(\theta)=\mathbb{E}_{\tau\sim p_\theta}\left[\sum_{t=0}^{T-1}\gamma^t r_t\right]$$`

- $\tau$为交互轨迹，$p_\theta$由初始状态分布、策略及环境转移共同决定
- $T$为交互步数，$\gamma\in[0,1]$为折扣因子，控制未来奖励的权重

</div>



##### 例-大模型的RLVR优化问题（非凸）
---
RLVR：基于可验证奖励的强化学习（Reinforcement Learning with Verifiable Rewards）

- 例：训练模型解数学题，最终答案通过自动校验得1分，否则得0分
- $q\sim\mathcal{D}$为题目，$o\sim\pi_\theta(\cdot|q)$为模型生成的回答，$\theta$为模型参数

<div style="font-size: 32px">

带KL正则的简化优化目标（$\beta\geq0$）：

`$$\begin{aligned}\max_\theta\quad &\mathbb{E}_{q\sim\mathcal{D},\,o\sim\pi_\theta(\cdot|q)}[r(q,o)]\\ &-\beta\mathbb{E}_{q\sim\mathcal{D}}\!\left[D_{\mathrm{KL}}\!\left(\pi_\theta(\cdot|q)\|\pi_{\mathrm{ref}}(\cdot|q)\right)\right]\end{aligned}$$`

- $r(q,o)\in\{0,1\}$为校验奖励，$\pi_{\mathrm{ref}}$为固定参考模型
- 最大化答对概率；KL项限制模型偏离参考模型的程度

<span class="fragment">

- 与最大熵的联系：参考分布在有限回答集合上均匀时，负KL项等价于熵奖励加常数
- 对神经网络参数$\theta$通常是非凸优化，可用PPO、GRPO等策略优化方法训练
</span>

</div>

<div style="font-size: 20px">参考：<a href="https://arxiv.org/abs/2501.12948">DeepSeek-R1</a>（规则奖励与GRPO）</div>





##### 作业（1）
---
1.考虑以下的优化问题

<div style="-20px 0 -60px 0; font-size: 32px">

`$$\begin{aligned}\min \quad & f_0( x_1, x_2), \\ \text{s.t.} \quad & 2x_1+x_2\geq 1, \\ & x_1+3x_2 \geq 1, \\ &x_1 \geq 0,x_2 \geq 0 \end{aligned}$$`

</div>

计算以上优化问题的可行解集，并针对以下的目标函数，计算最优解集与最优值
- (a)`$f_0(x_1,x_2)=x_1+x_2$`
- (b) `$f_0(x_1,x_2)=-x_1-x_2$`
- (c) `$f_0(x_1,x_2)=x_1$`
- (d)`$f_0(x_1,x_2)=\max\{x_1,x_2\}$`
- (e) `$f_0(x_1,x_2)=x_1^2+9x_2^2$`



##### 作业（2）
---
2.证明几何规划问题可以转换为凸优化问题。

3.对以下问题进行建模，并分析该问题是否为凸优化问题

一个管理者需要在 m 个可能的位置上修建 一些仓库去满足 n 个消费者的需求，根据消费者的需求以及仓库到消费者之间的运输成本，来确定所要修建的仓库的位置，以及如何以最低成本将物资从仓库运输到消费者

<div style="float:left;position:absolute; top: 360px; left: 10px; width: 450px;">

- <p style="font-size: 20px; margin: 0 0 0 0">$y_i =\begin{cases}1, \text{如果仓库i被修建}\\ 0, \text{否则}\end{cases}$</p>
- <p style="font-size: 20px; margin: 0 0 0 0">$f_i$: 仓库i 的固定运营成本，比如租赁费</p>
- <p style="font-size: 20px; margin: 0 0 0 0">$c_{ij}$: 从仓库i运输单位物资到消费者j的成本</p>
- <p style="font-size: 20px; margin: 0 0 0 0">$x_{ij}$: 从仓库i运输物资到消费者j的数量</p>
- <p style="font-size: 20px; margin: 0 0 0 0">$d_j$: 消费者j的需求</p>
- <p style="font-size: 20px; margin: 0 0 0 0">$u_i$: 仓库i的容量</p>

</div>



##### 实验一
---
时间：11月05日

地点：学科楼

一、 食谱问题
- 从`$n$`种食品中分别选择每种食品的食用量`$x_1,...,x_n$`
    - 第`$j$`种食品的卡路里为cj，包含的第i种营养的量为`$a_{ij}$`
    - 为了保持健康，第$i$种营养的需求至少为`$b_i$`
- 目标：最小化卡路里的食谱

<div class="bottom10"></div>

二、 最小二乘问题



<div class="bottom30"></div>

# 谢 谢 ! ! 



##### 鞍点问题
---

<div class="right5">
    <img src="../img/lec4/16.png" width=600px height=209px  >
</div>



##### 鞍点问题
---

<div class="right5">
    <img src="../img/lec4/17.png" width=601px height=209px  >
</div>



##### 最优条件(特殊情况)
---
- 可微凸函数、开定义域下的无约束问题：

- `$x$`为最优解的充分必要条件
`$$x\in\operatorname{dom}f_0,\quad\nabla f_0(x)=0$$`
- 可微凸函数、开定义域下的仿射等式约束问题：
`$$\min\quad f_0(x)\quad\mathrm{s.t.}\quad Ax=b$$`
- `$x$`为最优解的充分必要条件，存在`$v$`使得
`$$x\in\operatorname{dom}f_0,\quad Ax=b,\quad\nabla f_0(x)+A^Tv=0$$`