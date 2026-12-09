# Agenda
1.  Maximum Information Rate in Band-Limited Channel
2. Non-ideal/Practical Sampling
# Maximum Information Rate in Band-Limited Channel
- Stream of samples: $g_n, n \in \mathbb{Z}$ 
- Sent at rate $1/T_s$
- Treat $[g_n]$ as the samples of a bandlimited signal g(t)
	- $g_n = g(nT_s), 1/T_s = 2B$, where B is the bandwidth of g(t)
- Transmit one symbol every $T_s$
- 1 symbol / $T_s$ seconds = 1 symbol / 1/2B seconds = 2B symbols/sm
- For double side band signals, we get B symbols / second
- In digital communication, each modulation symbol conveys $m$ bits of information. Using a digital modulation with $M$ different signals that can be sent. We can send $m = log_2(M)$ bits/second
- e.g. 8-ary signals
	- ![[Pasted image 20261209142812.png]]
- Practical Examples
	- Wifi 5
		- Some modulations include
			- QPSK (4-ary) Signaling
			- 16-QAM
			- 64-QAM
			- 256-QAM
		- BW low as 20 MHz and High as 160 MHz
	- Let's try to find the maximum data rates supported by the modulation for the low-bandwidth and high-bandwidth scenarios: B symbols/s * m bits/symbol = Bm bits/s![[Pasted image 20261209143140.png]]
# Non-ideal/Practical Sampling
- In practice, we cannot get instantaneous samples of a signal. 
- $g(t)$ is our signal, we want $g(kT_s)$, instead we can get $$g_1(kT_s) = \frac{1}{T_q}\int_{-\frac{T_q}{2}}^{\frac{T_q}{2}}g(kT_s+t)dt$$or $$g_1(kT_s) = \frac{1}{T_q}\int_{-\frac{T_q}{2}}^{\frac{T_q}{2}}q(t)g(kT_s+t)dt$$Where $q(t)$ does some filtering.
- Example
	- ![[Pasted image 20261209144803.png]]
	- Now we can pass it through some averaging filter h(t)![[Pasted image 20261209150322.png]]
	- This is just the mathematical model to help model the actual implementation.![[Pasted image 20261209150352.png]]
	- The capacitor will hold a charge and it doesn't start at 0 so we model q(t) as the capacitor for the simplest sampling. Let's denote the impulse as $$h_q(t) = \begin{cases} \frac{1}{T_q}, \qquad -\frac{T_q}{2} \le t \lt \frac{T_q}{2} \\ 0, \qquad \text{else} \end{cases}$$
	- Let's assume that $Q_n$, the Fourier Series coefficient of $q_{T_s}(t)$ is ![[Pasted image 20261209153038.png]]
	- Now we have the Fourier Series coefficients, so we can write out the convolution and compute what $G_1(f)$
	- ![[Pasted image 20261209153149.png]]
	- so now, we have  $\tilde{g}(t) = \sum_kg_1(kT_s)\delta(t-kT_s)$
	- Now we sample it and turn it periodic in frequency and it becomes
	- ![[Pasted image 20261209153721.png]]
	- 