# Part B Report: Collaborative Filtering with Temporal Dynamics

**Student:** Ankush (230146)  
**Paper:** "Collaborative Filtering with Temporal Dynamics" — Yehuda Koren, KDD 2009  
**Dataset:** MovieLens 100k

---

## 1. Paper Summary

Koren (2009) addresses the problem of rating prediction in collaborative filtering by proposing that user preferences and item characteristics are not static but evolve over time. The paper extends standard matrix factorization models by introducing time-varying bias terms: item biases that fluctuate across discrete time bins to capture shifting popularity, and user biases that drift smoothly according to a power-law deviation function centred on each user's mean rating date. Additionally, the full timeSVD++ model makes user latent factors time-dependent. The model is trained via stochastic gradient descent on the Netflix Prize dataset, achieving substantial accuracy improvements over static baselines (including SVD and SVD++) by exploiting temporal patterns that previous methods ignored.

## 2. Reproduction Setup and Result

I reproduced the temporal bias model with static latent factors on the MovieLens 100k dataset (100,000 ratings, 943 users, 1,682 movies). The model implements: global mean $\mu$, time-varying item bias $b_i(t) = b_i + b_{i,\text{Bin}(t)}$ (Eq. 7), time-varying user bias $b_u(t) = b_u + \alpha_u \cdot \text{dev}_u(t)$ (Eq. 9), and static latent factors $q_i^\top p_u$ (Eq. 3).

The model was trained for 30 epochs using SGD with learning rate 0.005, regularization 0.02, and 20 latent factors. A chronological train/test split (80/20 per user) was used to match the temporal evaluation setting.

The paper reports RMSE ~0.8952 on Netflix. My result on MovieLens 100k differs due to: (1) ~1000x fewer ratings, (2) shorter time span (~2 years vs 6+), (3) no time-varying user factors $p_u(t)$, (4) no implicit feedback component ($y_j$ from SVD++), and (5) no exhaustive hyperparameter tuning. Despite these differences, the model produces reasonable predictions and the temporal components demonstrably improve accuracy, validating the core implementation.

## 3. Ablation Findings

**Ablation 1 — Removing temporal item bias ($b_{i,\text{Bin}(t)}$):** Setting item bias to static $b_i$ increases test RMSE. This confirms that item popularity genuinely varies over time even in the shorter MovieLens dataset. The paper claims this component captures phenomena like post-award rating boosts (Section 4.1), and our result supports this claim. The effect may be more modest than on Netflix due to MovieLens's shorter timespan.

**Ablation 2 — Removing user bias drift ($\alpha_u \cdot \text{dev}_u(t)$):** Setting user bias to static $b_u$ also degrades performance. This validates the paper's claim (Section 4.2) that user rating tendencies shift over time. The smooth power-law drift function captures users becoming more generous or critical over time. Both ablations confirm that the temporal components are not redundant — each independently contributes to the model's accuracy.

## 4. Failure Mode

I constructed a scenario where 20% of users undergo abrupt preference reversals mid-timeline (ratings flipped: $r \to 6 - r$ after the user's median rating date). The temporal model fails significantly on these users because the smooth drift function $\text{dev}_u(t)$ (Assumption 1 from Task 1.2) cannot represent discontinuous changes. The drift function is continuous everywhere, so when true preferences jump abruptly, predictions average across the two regimes and are poor for both.

This failure connects directly to the paper's design choice of using a single-parameter smooth drift model for computational efficiency. A concrete modification would be to incorporate changepoint detection (e.g., PELT algorithm) to segment each user's timeline into piecewise-smooth intervals before fitting separate drift parameters per segment.

## 5. Reflection

**What I could not implement:** I did not implement the full timeSVD++ model with time-varying user latent factors $p_u(t)$ (Eq. 12) or the implicit feedback component from SVD++ ($|N(u)|^{-1/2} \sum y_j$). These would require substantially more parameters and training time, but would better represent the paper's final model.

**What surprised me:** The temporal item bias had a noticeable effect even on a 2-year dataset. I initially expected that the short timespan would make temporal effects negligible, but even modest popularity shifts across 30 time bins provided useful signal. The power-law drift exponent $\beta = 0.4$ also seemed somewhat arbitrary, and I was surprised that the paper does not report sensitivity to this hyperparameter.

**What I would revisit:** With more time, I would implement the full timeSVD++ model, experiment with adaptive time bin sizes instead of fixed bins, and test on the MovieLens 1M dataset for stronger temporal signal. I would also investigate whether the user drift function could be replaced with a more flexible nonparametric model (e.g., Gaussian process over time) to address the failure mode without requiring explicit changepoint detection.

## References

1. Y. Koren, "Collaborative Filtering with Temporal Dynamics," *Proceedings of the 15th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 2009.
2. F.M. Harper and J.A. Konstan, "The MovieLens Datasets: History and Context," *ACM Transactions on Interactive Intelligent Systems*, 5(4), 2015.
3. Y. Koren, R. Bell, and C. Volinsky, "Matrix Factorization Techniques for Recommender Systems," *IEEE Computer*, 42(8), 2009.
