# MapBalance-IQ
 Smarter, fairer map progression for every player
Balancing the Community Map Economy — Project Story
What inspired me
I play—and follow the discussion around—Sword and Supper, an auto-battler idle RPG with a vibrant Reddit community that creates and shares custom missions (maps). Over time I noticed recurring player pain points: wildly inconsistent difficulty across community-made maps, volatile blueprint drop rates that create “stat walls,” and a currency system that forces painful tradeoffs between leveling and purchasing upgrades. These problems mirror real-world issues in user-generated-content economies and resource allocation systems I’d seen in previous engineering work, so I wanted to design a pragmatic, data-driven system to make progression fairer and discovery easier without removing community creativity.
What I learned
	Designing for a UGC economy requires balancing incentives: map creators need reward opportunities but not at the cost of overall player experience.
	Small changes to drop-rate formulas and reward scaling drastically affect player progression and perceived fairness.
	Effective solutions combine telemetry (player behavior & drop logs), algorithmic re-scaling, and UI/UX changes for discovery.
	Communicating trade-offs (e.g., risk vs reward on map listings) reduces player frustration more than purely mechanical tweaks.
	Iterative A/B testing with telemetry is essential; theoretical balance rarely matches real player behavior.
Project goal
Create a modular system that:
	Re-scales creator rewards to remove incentive for over-tuning difficulty.
	Smooths loot distribution with guaranteed progression paths while retaining rare rewards.
	Separates currency roles or introduces sinks to avoid “gold-as-XP” bind.
	Improves mission discovery by surfacing class- and tier-matching maps.
High-level design
	Telemetry collector: tracks runs, deaths, win rates per map, average player item levels, and blueprint drop events.
	Map scoring / difficulty estimator: derives a difficulty score D for each map using aggregated metrics.
	Reward rebalancer: computes creator coins and player loot distributions using D and map popularity.
	Drop allocator: hybrid system combining pseudo-random guaranteed progression drops and separate rare RNG pools.
	Mission discovery engine: filters and ranks maps by class/tier compatibility, predicted success probability, and social signals.
Key formulas (conceptual)
	Map difficulty estimator:D=w_1⋅"avg\_deaths"+w_2⋅"win\_time\_zscore"+w_3⋅"avg\_player\_item\_lvl" where w_i are tuned weights derived from logistic regression on success/failure labels.
	Creator reward (coins) decoupled from raw popularity:C=α⋅"base\_pay"+β⋅"engagement\_score"-γ⋅max(0,D-D_"target" )where maps that are too difficult see a penalty term to discourage stat-inflation.
	Drop probability with progression guarantee:
Let p_rare be the base rare-drop rate. For each player, maintain a pity counter r. After n failed attempts, increase rare-drop chance linearly:p_"rare"  (n)=p_0+δnwith cap p_"rare" ≤p_"max" . Guaranteed blueprint progression: maintain a short-list blueprint queue per player keyed to their class/tier; ensure at least one useful blueprint every k runs on average.
How I built it (technical)
	Data pipeline:
	Instrumentation: added lightweight event logging for runs, deaths, time, loot events, and creator id.
	ETL: daily Spark job to aggregate signals per map and per player into a datalake.
	Feature store: store computed features (avg_deaths, win_rate, avg_item_lvl) in a feature table for the scaler.
	Difficulty estimator:
	Trained a logistic regression / small gradient-boosted tree to predict win probability given player and map features, producing an interpretable difficulty score D.
	Reward & drop logic:
	Implemented in a microservice (Golang) that receives map id, player stats, and returns a reward bundle. Golang choice matched project constraints (low latency for runs and familiarity).
	Drop allocator uses a two-pool system: progression pool (guaranteed useful drops) and prestige pool (rare cosmetics/legendary blueprints). A per-player pity counter lives in Redis for constant-time updates.
	Discovery engine:
	ElasticSearch index of maps enriched with class tags, tier, predict_success, and social signals.
	Frontend filter UI that defaults to “match my class & tier,” plus a slider for desired risk/reward tradeoff.
	Deployment:
	CI/CD via GitLab (pipelines for building Go services and Spark jobs), Docker containers, Kubernetes for microservices.
	Telemetry and metrics exported to Prometheus + Grafana dashboards for monitoring win rates, pity counters, and creator earnings distribution.
Example implementation snippet (conceptual)
	Golang pseudo-function for computing creator coin payout:
func ComputeCreatorPayout(basePay float64, engagement float64, D float64, Dtarget float64) float64 {
penalty := math.Max(0, D-Dtarget)
return alphabasePay + betaengagement - gamma*penalty
}
	Drop logic (pseudo):
if playerPity >= k { grantProgressionBlueprint(); resetPity() } else { roll = rand(); if roll < p_rare(currentPity) { grantRare(); resetPity() } else { grantProgressionOrCommon(); playerPity++ } }
Challenges faced
	Telemetry sparsity: many custom maps have few runs, making early difficulty estimates noisy. Mitigation: apply hierarchical shrinkage (Empirical Bayes) to pull sparse-map estimates toward global priors until enough samples accumulate.
	Creator incentives: creators naturally optimized for coin gain; flat penalties risked reducing creativity. I addressed this by making engagement (replays, positive ratings, completion rate) a large component of payout while only softly penalizing excessive difficulty, and by offering bonus rewards for curated “balanced” badges.
	Player perception: players distrust “hidden” algorithms. I added transparent explanations in the UI: difficulty score ranges, why a map is recommended, and the pity/progression guarantees.
	Balancing rarity vs progression: preserving meaningful rarity while preventing stat walls is delicate. I used a dual-pool system and tuned pity curves with simulated player populations to find acceptable tradeoffs before live rollout.
	Edge cases and exploits: discovered creators could spam many near-zero-difficulty maps to farm engagement. Countermeasures: diminishing returns on coins per creator per time window; quality signals boosted (completion time variance, average playtime).
Results & metrics to validate
	Target KPIs:
	Reduced fraction of players stuck >14 days at same tier by X% (measured post-rollout).
	Reduced variance of coins per successful run for matching-tier maps.
	Increased average success rate for recommended maps by 20%.
	Stable creator earnings distribution with fewer outliers for extreme difficulty maps.
	A/B test plan:
	Holdout group sees original system; treatment group sees rebalanced payouts + discovery filters.
	Monitor churn, replay rates, and complaints on forum threads as qualitative signals.
What I’d do next
	Personalization: adapt pity curves and recommended maps to player playstyle (grinder vs casual).
	Map author tools: provide a balance analyzer sandbox so creators can preview D and expected player success before publishing.
	Richer social signals: incorporate curated playlists, creator reputation, and community moderation.
	Advanced ML: use multi-armed bandits for dynamic drop allocation tuned to maximize long-term retention.
