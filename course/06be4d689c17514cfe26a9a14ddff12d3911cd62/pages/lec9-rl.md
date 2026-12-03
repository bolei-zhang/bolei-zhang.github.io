<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 在线优化、博弈优化、大模型优化

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 多臂赌博机
---
一个赌徒面前有N个老虎机，事先他不知道每台老虎机的真实盈利情况，他如何根据每次玩老虎机的结果来选择下次拉哪台或者是否停止赌博，来最大化自己的从头到尾的收益.

<div class="right5">
    <img src="../img/lec9/1.png" width=301px height=209px  >
</div>



##### 多臂赌博机
---

每台赌博机$i$是否有奖赏，对应一个伯努利分布

`$$f(k;p_i)=\begin{cases}p_i,\quad&if\:k=1\\1-p_i,\quad&if\:k=0\end{cases}$$`

<span class="fragment">
    
- 事先不知道每台赌博机对应的概率`$p_i$`
</span>

<span class="fragment">

- 探索-利用 (Exploration-Exploitation) :
</span>

<span class="fragment">

- 随机去摇赌博机，通过多次探索来估计`$p_i$`
</span>

<span class="fragment">

- `$\varepsilon$`-greedy: 对开发和试探进行折中，每次以` $\varepsilon$`概率进行探索，1-` $\varepsilon$` 的概率进行利用。
</span>




##### 相关应用
---
强化学习是人工智能中重要的建模、求解与优化技术，近年来随着深度学习和智能需求的发展成为当前研究热点。

<div style="float:left;position:absolute; top: 230px; left: 10px; width:601px; font-size: 26px">
    
<img src="../img/lec9/3.png" width=601px height=409px  >
</div>

<div style="float:right;position:absolute; top: 240px; right: 10px; width: 330px; font-size: 26px">
    
<img src="../img/lec8/6.png" width=331px height=209px  >
</div>



##### 马尔科夫决策过程
---
马尔可夫性质：环境的下一个状态，之和当前状态与动作相关，与更早的状态无关

被定义为$（S,A,R,T,\gamma)$

- `$ S:$`一组可能的状态
- `$ A:$`一组可能的操作
- `$ R:$`给定(状态，动作)对的奖励分配
- `$T{:}$`转移概率，即给定(状态，动作)对的下一个状态的分布
- `$\gamma:$`折扣因子



##### 马尔科夫决策过程
---

在`$t=0$`时，环境采样初始状态`$s_0\sim p(s_0)$`

从`$t=0$` 开始直到完成：
- 智能体选择操作`$a_t$`
- 环境样本奖励` $r_t\sim R(\cdot|s_t,a_t)$`
- 环境采样下一个状态`$s_t+1\sim T(\cdot|s_t,a_t)$`
- 智能体收到奖励`$r_t$`和下一个状态` $s_t+1$`

策略`$\pi$`是从 S 到` $A$` 的函数，即在每个状态下采取什么操作

目标：找到使累计折扣奖励最大化的政策`$\pi^*:$`
`$$\sum_{t\geq0}\gamma^tr_t$$`



##### Cart-Pole
---
<div class="right5">
    <img src="../img/lec9/4.png" width=301px height=309px  >
</div>

- 目标：在推车顶部平衡一根杆子
- 状态：角度、角速度、位置、水平速度
- 动作：施加在小车上的水平力
- 奖励：如果杆是直立的，则+1



##### Atari Games
---
<div class="right5">
    <img src="../img/lec9/6.png" width=601px height=309px  >
</div>

- 目标：以最高分完成游戏
- 状态：游戏状态的原始像素输入
- 动作：游戏控制，例如 左、右、上、下
- 奖励：分数增加/减少



##### `$Go$`
---
<div class="right5">
    <img src="../img/lec9/7.png" width=301px height=269px  >
</div>

- 目标：赢得比赛
- 状态：所有棋子的位置
- 动作：下一块放在哪里
- 奖励：比赛结束时获胜则为1，否则为0




#####  估值函数与Q-函数
---

遵循策略会产生样本轨迹(或路径)`$s_0$`、`$a_0$`、`$r_0$`、`$s_1$`、`$a_1$`、`$r_1$`,..


状态-行动对有多好？
- 状态 s 和动作`$a$`的`$Q$`值函数是在状态`$s$`中采取动作`$a$`然后遵循策略的预期累积奖励：

`$$Q^\pi(s,a)=\mathbb{E}\left[\sum_{t\geq0}\gamma^tr_t|s_0=s,a_0=a,\pi\right]$$`



##### 贝尔曼方程
---
`$Q^*$`满足以下贝尔曼方程：

`$$Q^*(s,a)=\mathbb{E}_{s'\sim\mathcal{E}}\left[r+\gamma\max_{a'}Q^*(s',a')|s,a\right]$$`
- Intuition: 如果下一个时间步`$Q^*(s^{\prime},a^{\prime})$`的最优状态动作值已知，那么最优策略就是采取使期望值最大化的动作



<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 博弈优化算法

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 囚徒困境
---
<div class="right5">
    <img src="../img/lec8/1.png" width=401px height=239px  >
</div>

<span class="fragment">
    
纯策略：每个玩家确定性地采取某个行为

纳什均衡：任何一位玩家在此策略组合下单方面改变自己的策略（其他玩家策略不变）都不会提高自身的收益。
</span>



##### 猎鹿博弈
---
<div class="right5">
    <img src="../img/lec8/2.png" width=401px height=269px  >
</div>

<span class="fragment">
    
存在两个纳什均衡
</span>



##### 懦夫博弈
---
<div class="right5">
    <img src="../img/lec8/3.png" width=401px height=249px  >
</div>





##### 点球博弈
---
<div class="right5">
    <img src="../img/lec8/4.png" width=401px height=209px  >
</div>



##### 零和博弈
---
<div class="right5">
    <img src="../img/lec8/5.png" width=801px height=209px  >
</div>




##### 最大最小定理
---    
为一个有限的二人零和博弈赋予一个值$v$：在双方理性行动的前提下，参与人1预期能够从参与人2那里赢取的平均盈利 (冯诺依曼)

- 有某个策略，可以确保参与人1获得盈利$v$，参与人2的任何行动都无法阻止。因此，参与人1不会接受小于$v$的盈利。
- 有某个策略，可以确保参与人2的平均损失不会超过$v$，即可以防止参与人1获得超过V的盈利。
- 根据假设，博弈是零和的，参与人1的盈利是参与人2的损失，因为参与人2希望损失最小，他会把参与人1的平均盈利限制在$v$。(在非零和博弈中不成立)

`$$
v_i = \max_{a_i} \min_{a_{-i}} v_i(a_i, a_{-i})
$$`



##### 纳什均衡
---

“混合策略(mixed strategies)”的情况下，纳什均衡在n人有限博弈中普遍存在



<div class="bottom30"></div>

# 谢 谢 ! ! 