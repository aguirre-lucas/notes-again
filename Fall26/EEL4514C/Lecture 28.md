# Agenda
1. Non-ideal/Practical sampling
2. Pulse Modulation
3. Advantages of Digital Communications
4. Desirable Properties Digital Modulation
# Non-Ideal/Practical Sampling
- Recall $\tilde{G}(f) = \sum_lF_l(f)G(t+lf_s)$; multiply $P(f)$ for reconstruction
- Recall $F_l(f) = \frac{1}{T_s}\sum_nQ_nsinc[\pi fT_q + (n+l) \pi f_sT_q]$ 
- So instead of considering all the higher frequency components, lets focus on the baseband signal
- The frequency response around the baseband is $F_0(f) = \frac{1}{T_s}\sum_nQ_nsinc[\pi fT_q + n\pi f_s T_q]$ , which becomes $$P(f)\cdot F_0(f) \cdot G(f)$$which is the signal around the baseband with practical reconstruction
- So now, our goal is to design an equalizer $E(f)$ like we did with ideal sampling, but for practical now. We have to design one equalizer $E(f)$ to remove frequency distortion from practical sampling AND practical reconstruction ($F_0(f)$, and $P(f)$). So, $$P(f)\cdot F_0(f) \cdot G(f) = \begin{cases} e^{-j2\pi f t_s} \qquad |f| \lt B \\ \text{flexible}, \qquad B \lt |f| \le f_s-B \\ 0, \qquad |f| \gt B\end{cases}$$So $P(f)F_0(f) \ne 0 \text{ for } |f| \lt B$  
# Pulse Modulation
- Basic idea: Use samples of a signal to modify parameters of a rectangular pulse train
- Pulse amplitude modulation (PAM): pulse amplitude is amplitude of sampled signal
	- ![[Pasted image 20261210010612.png]]
- Pulse width modulation and pulse position modulation
	- ![[Pasted image 20261210010651.png]]
- One advantage of PWM and PPM have the same amplitude, which makes designs easier, but is difficult to keep track of correct symbols. 
- One advantage of pulse modulation over analog signaling is that it can send two signals using time-division multiplexing
	- ![[Pasted image 20261210010805.png]]
	- Synchronization is a big issue, but can be worked on. There's a disadvantage here in the frequency domain though...
- Pulse Code Modulation (PCM)!
	- Analog signal is quantized over some pre-determined range.
	- Quantized signal is mapped to a bit sequence, or level. 
		- ![[Pasted image 20261210011050.png]]
	- Bits are sent as pulses, Usually use on-off signals, 1=pulse, 0=no pulse
		- ![[Pasted image 20261210011233.png]]
- Example of PCM (kind of straightforward tbh)
	- ![[Pasted image 20261210011513.png]]
	- Let's look at it in the frequency domain
- Bandwidth of PCM
	- Assume that $g(t)$ has a bandwidth of $B$ => Nyquist sampling rate = 2B samples / second
	- Each sample is quantized to $n$ bits. Our bitrate is 2nB bits/s, before we only could transfer Bm bits/s, so we can consider 2 to be our M and nB to be our bandwidth... which is large....
	- And $T = 1/3T_s$ transmitting 3 waveforms within the sampling period, meaning we need n times as much bandwidth for PCM signal as original signal. 
	- So we have a huge bandwidth is needed, why do we still use PCM?
- Applications
	- Plain-old telephone service (POTS)
		- ![[Pasted image 20261210012319.png]]
	- Compact Disc (CD)
		- ![[Pasted image 20261210013504.png]]
- Shannon said there's a lot of redundancies in our signals, so we can *compress* to make bandwidth no longer an issue.