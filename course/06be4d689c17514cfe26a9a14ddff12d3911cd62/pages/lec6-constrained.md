<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 约束问题的梯度优化算法

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 目录
---

- <p class="content"><h4>线性等式约束优化算法</h4></p>

- <p class="content"><h2>一般约束优化算法</h2></p>



##### 约束优化问题
---
`$$\begin{aligned}
\min_{x} \quad &f\left( x\right) \\
\text{s.t.} \quad &x \in \mathcal{C}
\end{aligned}$$`

相比于无约束优化问题
- 约束优化问题中 `$x$` 不能随便取值,梯度下降法所得点不一定在可行域内
- 最优解处目标函数的梯度不一定为零向量



##### 1. 等式约束的凸优化问题
---
优化问题

`$$\begin{aligned}
\min \quad & {f}_{0}\left( x\right) \\
\text{s.t.} \quad &{Ax} = b
\end{aligned}$$`

<span class="fragment">
    
`$\mathrm{{KKT}}$` 条件

`$$\begin{aligned}
A{x}^{ * } &= b\\
\nabla {f} \left( x\right) + {A}^{T}{v}^{ * } &= 0
\end{aligned}$$`

</span>



##### 例: 等式约束的QP问题
---
`$$\begin{aligned}
\min \quad & (1/2)x^TPx+q^Tx +r \\
\text{s.t.} \quad & Ax=b
\end{aligned}$$`
- $P\in S_+^n$



##### 1. 等式约束的牛顿法
---
假设 `${x}^{k}$` 为可行解,需要找到下一个可行解

<div style="font-size: 28px; margin: -10px  -30px 0;">

`$$\begin{aligned}
\min \quad &{f}_{0}\left( {{x}^{k} + d}\right)\\
\text{s. t.} \quad &A\left( {{x}^{k} + d}\right) = 0
\end{aligned}$$`
</div>

<span class="fragment">
    
对 `${x}^{k} + d$` 进行二阶泰勒展开

<div style="font-size: 28px; margin: -10px  -30px 0;">

`$$\begin{aligned}
\min \quad &{f}_{0}\left( {x}^{k}\right) + \nabla {f}^{T}\left( {x}^{k}\right) d + \frac{1}{2}{d}^{T}{\nabla }^{2}{f}^{T}\left( {x}^{k}\right) d \\
\text{s.t.}\quad &{Ad} = 0
\end{aligned}$$`
</div>
</span>

<span class="fragment">
    
算法

<div style="font-size: 28px; margin: -10px  -30px 0;">

`$$\begin{aligned}
{\alpha }^{k} &= \arg \mathop{\min }\limits_{{\alpha \geq 0}}f\left( {{x}^{k} + {\alpha }^{k}{d}^{k}}\right) \\
{x}^{k + 1} &= {x}^{k} + {\alpha }^{k}{d}^{k}
\end{aligned}$$`
</div>
</span>



##### 2. 拉格朗日法
---
算法

<div style="font-size: 28px; margin: -10px  -30px 0;">

`$$\begin{aligned}
{x}^{k + 1} &= {x}^{k} - {\alpha }^{k}\left( {\nabla f\left( {x}^{k}\right) + {A}^{T}{v}^{k}}\right)\\
{v}^{k + 1} &= {v}^{k} + {\alpha }^{k}\left( {A{x}^{k} - b}\right)
\end{aligned}$$`
</div>

<span class="fragment">
    
基于鞍点解释的算法

- $\left( {{x}^{ * },{v}^{ * }}\right) = \arg \mathop{\min }\limits_{x}\mathop{\max }\limits_{v}L\left( {x, v}\right)$
- $\left( {{v}^{ * },{x}^{ * }}\right) = \arg \mathop{\max }\limits_{v}\mathop{\min }\limits_{x}L\left( {x, v}\right)$
- `${x}^{ * } = \arg \mathop{\min }\limits_{x}L\left( {x,{v}^{ * }}\right)$` : 假设 `${v}^{ * }$` 已知 (用 `${v}^{k}$` 代替),求解无约束优化问题
- `${v}^{ * } = \arg \mathop{\max }\limits_{x}L\left( {{x}^{ * }, v}\right)$` : 假设 `${x}^{ * }$` 已知 (用 `${x}^{k}$` 代替),求解无约束优化问题
</span>



##### 目录
---

- <p class="content"><h2>线性等式约束优化算法</h2></p>

- <p class="content"><h4>一般约束优化算法</h4></p>



##### 内点法
---
KKT条件

<div style="font-size: 28px; margin: -10px  -10px 0;">

`$$\begin{aligned}
 {f}_{i}\left( {x}^{ \star }\right) & \leq 0,\;i = 1,\ldots, m \\
 {h}_{i}\left( {x}^{ \star }\right) & = 0,\;i = 1,\ldots, p \\
{\lambda }_{i}^{ \star } & \geq 0,~i = 1,\ldots, m \\
{\lambda }_{i}^{ \star }{f}_{i}\left( {x}^{ \star }\right) \; &= 0,\;i = 1,\ldots, m\\
\nabla {f}_{0}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}^{ \star }\nabla {f}_{i}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}^{ \star }\nabla {h}_{i}\left( {x}^{ \star }\right) & = 0, 
\end{aligned}$$`
</div>

<span class="fragment">
    
内点法： 内点法通过在可行域内部构造一系列 “障碍函数”，将带约束的 KKT 条件求解转化为无约束优化问题的迭代求解，核心是逐步逼近最优解并满足 KKT 条件。
</span>



##### 障碍函数
---
为保证迭代点$x$在可行域内部$f_i(x) < 0 $, 引入对数障碍函数，构造增广目标函数：

`$$ F(x,\mu)=f_0(x)−\mu \sum_{i=1}^m \ln(−f_i(x)) $$`

- 其中$\mu >0$为障碍因子，$\mu$越小，障碍函数越接近原目标函数$f_0(x)$



##### 算法
---
初始化参数

- 选择初始内点$x_0$, 满足$f_i(x_0) < 0$
- 设定初始障碍因子$\mu >0$ (通常取较大值）。
- 设定收敛阈值$\epsilon$（判断迭代终止）和障碍因子衰减系数$\beta \in(0,1)$（通常取 0.1~0.5）。

<span class="fragment">
    
固定$\mu$，求解无约束优化

- 对当前$\mu_k$, 求解增广目标函数$F(x,\mu)$的无约束极小值，即令梯度为 0：

<div style="font-size: 30px; margin: -10px  -10px 0;">
    
`$$\nabla F(x, \mu_k) = \nabla f_0(x) -\mu_k \sum_{i=1}^m \frac{\nabla f_i(x)}{f_i(x)} = 0 $$`
</div>

- 得到当前$\mu_k $下的近似极小点$x_k$
- 更新$\mu_{k+1} = \beta \cdot \mu_k $
</span>



##### 投影梯度法（Projected Gradient Descent）
---
<div class="right10">
    <img src="../img/lec6/pgm.png" width=441px height=219px  >
</div>

$\text{for}~t=0,1,...:$

$\quad x^{t+1} = \mathcal{P}_{C}(x^t-\eta_t \nabla f(x^t))$

- 其中$\mathcal{P}_{C}= \arg \min _{x\in C}  \||x-z\||_2^2$为$C$上的欧式投影
- 即投影是$C$中与$x$ 距离最近的点，该点唯一且满足可行性



##### 下降方向
---
<div class="right10">
    <img src="../img/lec6/pgm-1.png" width=401px height=229px  >
</div>

求解投影（带约束的凸二次规划问题）：

`$$ \begin{aligned} \min_{x} \quad&||x-z||_2^2 \\
\text{s.t.}\quad &x\in C \end{aligned}$$`



<div class="bottom30"></div>

# 谢 谢 ! ! 
