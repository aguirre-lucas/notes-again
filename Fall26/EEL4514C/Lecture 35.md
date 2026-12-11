# Agenda
1. Detection in AWGN Channel
	1. MAP, ML decision rule
	2. How to choose basis function
# MAP, ML decision rule
- MAP
	- $\hat{i} = \frac{\text{arg max}_i f(r|S_i \text{ sent}) p(S_i \text{ sent}}{f(r)}$ 
	- since the denominator doesn't rely on $S_i$ we just ignore it.
	- Our priority probability of $S_i$ is if $S_i$ was sent and f(r|S_i sent) is the likelihood of r given S_i
	- ![[Pasted image 20261211031824.png]]
- ![[Pasted image 20261211031951.png]]
	- A few issues
		- How to make decisions easily using r?
		- How to choose f(t) to get best performance?
		- Is this architecture optimal?
			- optimal for linear operators specifically
	- ![[Pasted image 20261211033513.png]]
	- This is the ML decision rule
	- ![[Pasted image 20261211033640.png]]
		- S1=S0 and S2=S1 btw, idk why he said S2
	- Now let's check our decision rule with the gaussian distribution explicitly
	- ![[Pasted image 20261211034001.png]]
		- note that the sign flipped cuz of the -1/2. Now, we only care about the distance, which makes it easier to visualize
	- ![[Pasted image 20261211034037.png]]
		- Now our maximum likelihood rule is a minimum distance rule, which is easier.
	- ![[Pasted image 20261211034247.png]]
		- Now, this is our final decision rule. This means that if it's bigger than r, it's S1 and if it's less it's S0. 
	- ![[Pasted image 20261211034512.png]]
- Summary of Binary Communication over AWGN Channel
	- ![[Pasted image 20261211034636.png]]
# How to pick basis f(t)
- Need a basis for S = {$S_0(t), S_1(t)$}
- We want a basis that can represent all the signals *essentially* exactly (with zero error energy)
	- Like in the fourier transform, we can't represent all signals exactly like at discontinuous points, and we allow that wiggle room for our bases
- 