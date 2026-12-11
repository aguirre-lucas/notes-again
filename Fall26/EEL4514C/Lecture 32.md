# Agenda
1. Line Coding (PSD)
2. Detection of digital signals in noise
# Line Coding (PSD)
- unipolar RZ (again, not typing it)
	- basically the same but instead of $T_b$ it's $T_b/2$ 
	- ![[Pasted image 20261210215451.png]]
	- ![[Pasted image 20261210220523.png]]
		- Unipolar NRZ was just a DC component, but the unipolar RZ has many more. if we somehow extract these impulses, we can get clock information and generate a local oscillator. 
# Detection of Digital Signals in Noise
 - Noise
	 - Consider sending 1 binary symbol, say Bipolar NRZ. We're sending signals through a channel with additive noise
	 - ![[Pasted image 20261210224205.png]]
		 - Where does noise $n(t)$ come from? 
			 - Aggregated Interference (other signals)
				 - more distant users on the same channel, like wifi
				 - sideband noise from adjacent channels
			 - Thermal Noise
				 - Caused by motion of electrons in the Rx electronics (Rx power is very low, -70dBm or even less)
 - Model
	 - $n(t)$ is Whita (A) Gaussian (B) Noise (WGN)
	 - White
		 - The noise will have all the frequency components
		 - equal power spectral density at every frequency (like white light)
		 - $S_n(f) = N_0/2, \qquad \forall f$ 
		 - ![[Pasted image 20261210225417.png]]
		 - The power of the noise would be $\infty$ ![[Pasted image 20261210225434.png]]
		 - This makes sense? The power of infinity means like it would mess everything up always no? But rly think abt it, it's only infinity because it's over all the frequency components. In practice, we don't consider every single possible frequency component at all times, so the noise will still be small, since $N_0$ will be small. 
		 - Why use this model?
			 - Every system has finite main BW, and the noise PSD will always be flat over that and finite. The BW could go up to THz
		 - Let's look at it in the time domain, the autocorrelation would be: $N_0/2 \delta(\tau)$ 
			 - ![[Pasted image 20261210225845.png]]
			 - ![[Pasted image 20261210230013.png]]
	 - Gaussian (Normal)
		 - Capital Letters are random variables
		 - $N \sim$ Gaussian($\mu, \sigma^2$) 
			 - $\mu = \text{ mean } = \mathbb{E}[N]$
			 - $\sigma^2 = \text{ vairance } = \mathbb{E}[(N-\mu)^2] = \mathbb{E}[N^2]-\mu$
		 - N is a continuous RV
			 - probability density function (pdf): $$F_N(n) = \frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{1}{2}(\frac{n - \mu}{\sigma})^2}$$where N is the RV and n is the value of N![[Pasted image 20261210230514.png]]
			 - \#backtoengstats          
			 - We can't compute this properly, so we use a table and Q functions where $P(N>n) = Q(\frac{n-\mu}{\sigma})$
			 - $Q(x) = \int_x^{\infty}\frac{1}{\sqrt{2\pi}}e^{-\frac{\mu^2}{2}}du$ 
			 - Q(x) is a complementary cumulative distribution function