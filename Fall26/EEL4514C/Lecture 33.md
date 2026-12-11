![[Pasted image 20261210232158.png]]
Manchester PSD btw
# Agenda
1. Noise
2. Detection in AWGN Channel
# Noise
- Any linear processing of a Gaussian RP gives a Gaussian
	- e.g ![[Pasted image 20261211001250.png]]
- For Gaussian RVs, uncorrelated $\iff$ independent
	- Two Gaussian RVs are statistically independent (S.I.) iff $f_{x, y}(x, y) = f_x(x) f_y(y)$ , so x won't affect the distribution of y. logically dependent but statistically independent. 
	- RVs X and Y are uncorrelated iff $\mathbb{E}[(X-\mu_X)(Y-\mu_Y)] = 0$
		- ![[Pasted image 20261211002135.png]]
	- Because of gaussian, we can treat WGN as a zero-mean Gaussian RP. Zero-mean means that $\mathbb{E}[n(t)] = 0, \forall t$ 
		- ![[Pasted image 20261211005858.png]]
		- white noise is uncorrelated if $\tau \ne 0$, $n(t) n(t-\tau)$ are statistically independent if  $\tau \ne 0$, therefore any samples are statistically independent
# Detection in AWGN Channel
- AWGN = Additive White Gaussian Noise
- Consider real $r(t)$: ![[Pasted image 20261211020012.png]]
- ![[Pasted image 20261211020212.png]]
- 