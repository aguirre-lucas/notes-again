# Agenda
1. Sampling
# Sampling
- How do we characterize $\bar{G}(f)$? Fourier Series!
	- ![[Pasted image 20261208225105.png]]
	- So now, we're ready to do the Fourier Transform of this
	- ![[Pasted image 20261208225131.png]]
	- So now, what's our $\bar{G}(f)$?
	- ![[Pasted image 20261208225228.png]]
	- So what does this mean?
	- E.g.
		- ![[Pasted image 20261208225405.png]]
		- Now, our signal is periodic, when we sampled in the time domain our signal in the frequency domain is periodic. It's similar to how a periodic time signal is discrete in frequency with the fourier series.
		- Now, we can just LPF the higher frequency components to get our original signal $G(f)$ from the sampled signal $\bar{G}(f)$
		- In order to recover our entire signal, $f_s-B > B$, so $f_s > 2B$, thus our nyquist-shannon sampling rate must be 2B of our signal. So, every period we must get 2 samples. 
- Recovery: For any $f_s > 2B$, we can cover $G(f) \Leftrightarrow g(t)$ with LPF. (Also scale it up by $T_s$)
- Let's consider an extreme case where the LPF has a bandwidth of 2B exactly and scales up by $T_s$
	- ![[Pasted image 20261208235944.png]]
	- And we know $f_s = 2B$ so $2BT_s = 1$
	- ![[Pasted image 20261209000243.png]]
	- So our sinc() will look like this, which is nice because...![[Pasted image 20261209000322.png]]
	- All of the zero points match up, preserving orthogonality while sampling. So when we recover we can get the exact value at that point in time with no distortion in order to get the original signal:![[Pasted image 20261209000526.png]]
	- So if we call $\sum_ng(nT_s)sinc(2\pi B(t-nT_s))$ as $*(n)= g(nT_s)$, but $*(n)$ holds for all t!
	- We also need it to be band limited, so 2B isn't $\infty$, and in practice our sinc interpolation doesn't exist unfortunately since it relies in non-causal signals. So, ALL SIGNALS WE CONSIDER IN PRACTICE IS TIME LIMITED AND BAND UNLIMITED, THERE IS NO SUCH THING AS BAND LIMITED IN PRACTICE
- So now, what if our sampling frequency is not high enough?
# Aliasing
- If $f_s \lt 2B$
	- ![[Pasted image 20261209003322.png]]
	- We get an overlap! This is aliasing, and we obviously don't want it. 
	- How can we avoid it? 
		- Obviously we can hit the nyquist-shannon rate
		- Or, we can *cut* the original signal, so what if we cut it to fit $f_s > 2B$
			- If we cut it, we lose some information but forgo aliasing
			- This is called an **anti-aliasing filter**
- In practice, all signals are time-limited
	- Therefore BW = $\infty$
	- Therefore, we need to band limit to $\lt \frac{f_s}{2}$ before sampling
	- ![[Pasted image 20261209003634.png]]
	- Is this good? Normally people think it is but sometimes we lose high-frequency component of the original message. So like in an image, the high frequency component is what gives the message the full resolution, making the image blurry, but if we don't anti-alias the image is clear but looks weird. Good cameras always have optical AA filters, aka the anti-aliasing filters. 