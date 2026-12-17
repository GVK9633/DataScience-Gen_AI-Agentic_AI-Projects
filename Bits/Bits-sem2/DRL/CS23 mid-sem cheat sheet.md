# CS23 mid-sem cheat sheet

Dec 17, 2026

## Key definitions

This deck is Reinforcement Learning Sessions 2 and 3: Multi-armed Bandits (Sutton and Barto, Chapter 2). The core question is how to balance exploring unknown actions with exploiting the best one found so far.

| Term | Definition | Example from slides |
| --- | --- | --- |
| k-armed bandit problem | Repeatedly choose among k actions. Each choice returns a numerical reward drawn from a stationary distribution that depends on the action. Objective: maximise expected total reward over a time period | Slot machine with k levers |
| Stationary | Reward distributions do not change over time |  |
| Non-stationary | True action values change over time. Most RL problems are non-stationary |  |
| Action value q\*(a) | Expected mean reward when action a is selected: the true value of a |  |
| Estimated value Q\_t(a) | Our estimate of the value of action a at time step t |  |
| A\_t | Action selected at time step t |  |
| Why value matters | If every q\*(a) were known, just pick the highest. The hard part is that we only have estimates |  |
| Sample-average method | Estimate = average of the rewards actually received for that action |  |
| Greedy action | The action with the highest current estimate. Exploits current knowledge |  |
| Exploration | Trying non-greedy actions to improve estimates |  |
| Exploitation | Choosing the greedy action to get reward now |  |
| Epsilon-greedy (near-greedy) | Greedy most of the time. With small probability epsilon pick uniformly at random from all actions, ignoring estimates | epsilon = 0.05 |
| 10-armed testbed | 2000 random 10-armed problems. True values q\*(a) \~ Normal(0, 1). Reward \~ Normal(q\*(A\_t), 1). One run = 1000 steps. Average over 2000 runs |  |
| Incremental implementation | Update the average with constant memory and per-step compute, without storing all rewards |  |
| Step size alpha | Weight on the new error. For sample average it is 1/n (shrinks). Constant alpha gives more weight to recent rewards |  |
| Exponential recency-weighted average | Weighted average where a reward’s weight decays exponentially with age. Used for non-stationary problems |  |
| Optimistic initial values | Start estimates high (e.g. +5 when true values are near 0) so every action disappoints and gets tried, which forces exploration | 10-armed testbed |
| Initial-value bias | Sample average: bias disappears after every action is tried once. Constant alpha: bias is permanent but shrinks over time |  |
| UCB (Upper Confidence Bound) | Pick the action with the highest estimate plus an uncertainty bonus. Explores according to potential for being optimal |  |
| Policy-based (gradient bandit) | Learn a preference H\_t(a) for each action and a policy directly, instead of estimating values |  |
| Softmax | Turns preferences into action probabilities that sum to 1 |  |
| Gradient ascent | Move preferences uphill on expected reward |  |
| Associative vs non-associative task | Non-associative: one situation, find the best single action. Associative (contextual): the best action depends on the situation, so learn a policy mapping situations to actions |  |
| Policy | Mapping from situations to the actions that are best in those situations |  |

**Assumptions of the bandit problem**

1. Expected reward of each action is unknown.
2. The same problem is faced over and over.
3. The outcome of a chosen action can be observed.

**Methods covered**

1. Greedy with optimistic initial values.
2. Epsilon-greedy.
3. Upper Confidence Bound.
4. Gradient ascent with softmax (policy-based).

Agenda order: bandit problem, action-value methods, sample average and incremental form, non-stationary problems, initial values and action selection.

## Formulas

The equations in the slides are images, so these are the standard Sutton and Barto forms. Check the notation against your slides.

**True value and sample-average estimate**

```latex
q_*(a) = \mathbb{E}[R_t \mid A_t = a] \qquad Q_t(a) = \frac{\text{sum of rewards when } a \text{ taken before } t}{\text{number of times } a \text{ taken before } t}
```

**Greedy and epsilon-greedy**

```latex
A_t = \arg\max_a Q_t(a)
```

Epsilon-greedy: with probability 1 - epsilon take the greedy action, with probability epsilon pick uniformly from all k actions. As steps go to infinity every action is sampled infinitely often, so Q\_t(a) converges to q\*(a).

**Incremental update**

```latex
Q_{n+1} = Q_n + \frac{1}{n}\,[R_n - Q_n]
```

```latex
\text{NewEstimate} \leftarrow \text{OldEstimate} + \text{StepSize}\,[\text{Target} - \text{OldEstimate}]
```

&#91;Target - OldEstimate\] is the error. Step size 1/n shrinks every update. A constant alpha gives:

```latex
Q_{n+1} = Q_n + \alpha\,[R_n - Q_n]
```

**Exponential recency-weighted average (constant alpha, non-stationary)**

```latex
Q_{n+1} = (1-\alpha)^n Q_1 + \sum_{i=1}^{n} \alpha(1-\alpha)^{n-i} R_i
```

Weights sum to 1. The older the reward, the smaller its weight (decays exponentially). 0 < alpha <= 1.

**Upper Confidence Bound**

```latex
A_t = \arg\max_a \Big[ Q_t(a) + c\sqrt{\frac{\ln t}{N_t(a)}} \Big]
```

- Q\_t(a) = value estimate (exploitation). The square-root term = uncertainty. c = confidence level (controls exploration).
- N\_t(a) = times a was chosen before t. If N\_t(a) = 0, treat a as maximal and pick it.
- Each time a is picked, N\_t(a) rises and its uncertainty falls. Each time another action is picked, t rises but N\_t(a) does not, so a’s uncertainty (ln t in the numerator) grows.

**Softmax and gradient bandit**

```latex
\pi_t(a) = \Pr\{A_t = a\} = \frac{e^{H_t(a)}}{\sum_{b=1}^{k} e^{H_t(b)}}
```

Update after taking A\_t and receiving R\_t (R-bar\_t is the average reward so far, the baseline):

```latex
H_{t+1}(A_t) = H_t(A_t) + \alpha\,(R_t - \bar{R}_t)\,(1 - \pi_t(A_t))
```

```latex
H_{t+1}(a) = H_t(a) - \alpha\,(R_t - \bar{R}_t)\,\pi_t(a) \qquad a \ne A_t
```

Reward above the baseline raises the chosen action’s preference and lowers the others. Reward below the baseline does the opposite. Only relative preferences matter.

**Worked example 1 (slides 18-19): two actions, epsilon = 0.5, probability of the greedy action**

```latex
P = (1)(1-\varepsilon) + \Big(\tfrac{1}{2}\Big)(\varepsilon) = 0.5 + 0.25 = 0.75
```

General form: P(greedy) = 1 - epsilon + epsilon / k.

**Worked example 2 (slide 24): k = 4, Q\_1(a) = 0, sample averages**

Sequence: A1=1,R1=1; A2=2,R2=1; A3=2,R3=2; A4=2,R4=2; A5=3,R5=0.

| Step | Estimates before choice | Greedy choice | Verdict |
| --- | --- | --- | --- |
| 1 | all 0 | tie, any action | Possibly random |
| 2 | Q(1)=1, others 0 | action 1 | Definitely random (chose 2) |
| 3 | Q(1)=1, Q(2)=1 | tie of 1 and 2 | Possibly random |
| 4 | Q(1)=1, Q(2)=1.5 | action 2 | Possibly random (chose 2, which is greedy) |
| 5 | Q(2)=5/3, Q(1)=1, Q(3)=Q(4)=0 | action 2 | Definitely random (chose 3) |

Answer: epsilon case definitely occurred at steps 2 and 5. It could have occurred at every step, since a random draw can also pick the greedy action.

## Tricks and mnemonics

**1. Update rule in one line**

New = Old + StepSize x (Target - Old). The error is (Target - Old). Sample average: StepSize = 1/n. Constant: StepSize = alpha. Almost every update in the course has this shape.

**2. Sample average vs constant alpha**

|  | Sample average (1/n) | Constant alpha |
| --- | --- | --- |
| Suited to | Stationary problems | Non-stationary problems |
| Weight on old rewards | Equal for every reward | Decays exponentially |
| Initial-value bias | Gone after each action is tried once | Permanent but shrinking |
| Step size | Shrinks each update | Fixed |

Trick: **stationary = average everything; non-stationary = favour recent.**

**3. Epsilon-greedy probabilities**

- P(greedy action) = 1 - epsilon + epsilon/k. For k = 2, epsilon = 0.5: 0.75.
- P(each specific non-greedy action) = epsilon/k.
- Trick: the random branch can also pick the greedy action, so never answer just 1 - epsilon.

**4. “Definitely or possibly random?” questions**

Compute the greedy action at each step. If the chosen action is not greedy, it was definitely random. If it is greedy (or tied for greedy), it only possibly was random. First step: all estimates tie, so it is only possible.

**5. Epsilon trade-off**

- Small epsilon: slow to find the best action, but better long-run reward.
- Large epsilon: finds the best quickly but wastes pulls on random actions, so lower long-run reward.
- Epsilon = 0 (greedy) can get stuck on a suboptimal action. Epsilon-greedy samples every action infinitely often, so estimates converge.

**6. Noisy vs deterministic rewards (slide 23)**

- Higher reward variance (10 instead of 1): need more exploration to find the best action, so epsilon-greedy beats greedy by more.
- Zero variance (deterministic): one try shows the true value, so greedy works well.
- Non-stationary: even deterministic problems need exploration, because the best action can change.

**7. Optimistic initial values**

Optimism makes every action disappoint, so the agent tries others: “disappointed and so it explores”. It works on stationary tasks, as a one-off trick at the start. Why it fails on non-stationary tasks (slide 32): the exploration drive is temporary. Once the estimates fall to realistic values it stops, so it cannot respond when true values change later.

**8. UCB: read the formula in two parts**

- Q = exploit, bonus = explore.
- Bonus grows with ln t (time passes) and shrinks with N\_t(a) (action tried often).
- Higher c means more exploration. Never-tried actions (N = 0) are picked first.
- UCB beats epsilon-greedy on the testbed but is harder to extend beyond bandits to full RL.

**9. Epsilon-greedy vs UCB**

Epsilon-greedy explores blindly, with no preference among the non-greedy actions. UCB explores smartly, by how close an estimate is to the maximum and how uncertain it is.

**10. Value-based vs policy-based**

Value-based = learn Q(a), then choose (greedy, epsilon-greedy, UCB, optimistic). Policy-based = learn preferences H(a), choose by softmax probabilities (gradient bandit). Trick: **Q means quality, H means habit (preference).**

**11. Softmax in one line**

Exponentiate then normalise: all probabilities positive and sum to 1, and higher preference gives higher probability. Adding the same constant to all H leaves pi unchanged.

**12. Associative vs non-associative**

Non-associative = one situation, find one best action. Associative = many situations, find the best action for each (a policy). Bridge to full RL: actions now also change the next situation.

**13. Order of methods in the deck: G-E-U-G**

Greedy (optimistic) → Epsilon-greedy → UCB → Gradient bandit (softmax).

## Likely exam questions

| Question | Quick answer |
| --- | --- |
| Define the k-armed bandit problem and its objective | Repeated choice among k actions, stationary reward per action, maximise expected total reward |
| What is the value of an action? | Expected mean reward when selected, q\*(a). Estimated as Q\_t(a) |
| Explain exploration vs exploitation | Exploit = pick the greedy action. Explore = try others to improve estimates. Balance both |
| Explain epsilon-greedy and write the pseudocode | With probability epsilon choose random, else argmax Q (slide 17 code) |
| Probability the greedy action is chosen (k = 2, epsilon = 0.5) | 0.75 |
| k = 4 sequence question: which steps were definitely or possibly random? | Definitely steps 2 and 5; possibly all steps (see formulas) |
| Derive the incremental update for the sample average | Q\_n+1 = Q\_n + (1/n)(R\_n - Q\_n), using the sum of n rewards split into R\_n plus (n-1) Q\_n |
| Why use the incremental form? | Constant memory and constant computation per step |
| Constant vs variable step size | Variable (1/n): converges, for stationary tasks. Constant: tracks change, for non-stationary tasks, never fully converges |
| Why is the sample average unsuitable for non-stationary problems? | It weights old and new rewards equally, so it is slow to react to changed values |
| Explain the exponential recency-weighted average | Constant alpha unrolled: weights alpha(1-alpha)^(n-i), decaying with age, summing to 1 |
| Describe the 10-armed testbed | 2000 problems, k = 10, q\* \~ N(0,1), reward \~ N(q\*, 1), 1000 steps, averaged over runs |
| Compare greedy and epsilon-greedy on the testbed | Greedy rises quickly then plateaus lower. Epsilon-greedy finds better actions and wins long-run. Epsilon = 0.01 is slower but eventually best |
| What if reward variance is 10, or 0? | More exploration needed with high variance. Deterministic: greedy may suffice |
| Explain optimistic initial values and its limitation | Encourages early exploration; a stationary-only trick, fails in non-stationary tasks (exploration is temporary) |
| Explain UCB and its terms | Q + c sqrt(ln t / N): estimate plus uncertainty bonus |
| Why does UCB’s uncertainty grow for unchosen actions? | t grows while N\_t(a) stays fixed, so the bonus rises |
| UCB vs epsilon-greedy | UCB targets uncertain and promising actions. Epsilon-greedy explores blindly. UCB is harder to extend beyond bandits |
| Explain softmax and the gradient bandit update | Preference H, softmax pi, move H up if reward beats baseline, with the update equations |
| Value-based vs policy-based methods | Learn values then act, vs learn the policy (preferences) directly |
| Associative vs non-associative tasks | One situation vs many situations. Associative needs a policy |
| Applications of MAB (slide 28) | Standard examples: ad and content selection, clinical trials, recommendation, A/B testing, routing, dynamic pricing (the slide shows images, so confirm yours) |

Sources: Sessions 2 and 3 Multi-armed Bandits slides (CS23.pptx). Several slides (9, 11, 14 to 16, 21, 22, 27, 37 to 41) are images or plots, so the formulas and plots follow the standard Sutton and Barto Chapter 2 forms.
