# Agenda
1. Reconstruction
2. Maximum Information Rate in Band-limited Channel
# Reconstruction
- First we get samples so $g_k = g(kT_s)$
- Our ideal reconstruction is to do the sinc interpolation where $g(t) = \sum_kg_k sinc(2\pi B(t-kT_s))$
	- ^^ That's our interpolation formula
- There's at least 2 problems here
	1. Infinite domain for sinc
	2. Sinc is not causal
- Practical Approach, Imperfect Reconstruction
	- Because sinc() is infinite, we're going to replace sinc() pulse with some practical pulse shape and filter. The filtering being some additional signal processing
	- $\bar{g}(t) =\sum_ng(nT_s)p(t-nT_s)$ where p() was a sinc(), but now it's a new pulse shape instead of sinc()
	- $= p(t) * \sum_ng(nT_s)\delta(t-nT_s)$
	- Our first pulse shape we're gonna try is a triangle![[Pasted image 20261209125435.png]]
	- so $p(t) = \Delta(t/T_s)$. There's an issue, because now the points that meet the original signal are not smooth, and introduce high frequency components. This is called a linear interpolator, or a 1st order hold pulse. 
	- So let's try something else, like in FM we hold get a point and hold it, let's try a square wave $p(t) = \sqcap(t/T_S)$
	- ![[Pasted image 20261209125920.png]]
	- This is just a normal DAC operation (resistor ladder up to complex stuff), aka a zero-order hold pulse. Again though, the rising edges to the points at the top are even worse, and introduce high frequency components
	- Let's try one more waveform $p(t) = \sqcap(t/T_P)$ where we assume $T_p << T_s$ however sampled at $nT_s$
	- ![[Pasted image 20261209130127.png]]
	- Let's analyze it, and assume G(f) is a simple waveform
	- ![[Pasted image 20261209130506.png]]
	- Because P(f) is somewhat flat and very wide across G(f), we can pass it again through a LPF and equalize it in order to regain our original message easily. 
	- So, after a LPF we get $\frac{P(f)G(f)}{T_s}$, so we can add an equalizer filter to undo the distortion and remove the extra copies, so we want $E(f)\bar{G}(f) = G(f)e^{-j2\pi ft_0}$, where the exponential exists to allow for a time shift and let the signal be causal.  So we want our filter to look like this:
	- ![[Pasted image 20261209131033.png]]
	- "Flexible" meaning we don't really care what's in between, just as long as it doesn't overlap. 
# Maximum Information Rate in Band-Limited Channels
- How to quantify how much information we can transmit in a band-limited channel. We can't necessarily do this in analog communication, but in digital communication we can quantify it since it's discrete and has to fit within the nyquist sampling rate. 