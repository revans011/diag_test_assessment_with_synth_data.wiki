Welcome to the diag_test_assessment_with_synth_data wiki!

Nice, this is a great use case for a simple Bayesian Monte Carlo classifier. Let’s keep it as light as possible: no Stan, no JAGS, just rbeta() and Bayes’ rule.

⸻

Idea in one sentence

We’ll:
	1.	Put Beta priors on Se, Sp, and prevalence π.
	2.	Draw many samples from those priors.
	3.	For each test result pattern (00, 01, 10, 11), compute
P(\text{class}=1 \mid \text{test1},\text{test2}, \theta^{(s)}) for each draw s.
	4.	Average over draws → posterior mean P(\text{class}=1 \mid \text{tests}) for that pattern.
	5.	Attach those probabilities back to each row of df.

Only Monte Carlo + closed-form Bayes.
