# Agenda
1. Line Coding
# Line Coding
- Bipolar NRZ
	- ![[Pasted image 20261210143444.png]]
	- 2 Amplitudes $\pm A$
	- For the  u = \[ 1 1 0 1 0 ], we now transmit 
		- ![[Pasted image 20261210143526.png]]
	- For the unipolar nrz, we had synchronization issues and a dc component. 
	- Here with the bipolar nrz, we (mostly) no longer have a DC component, if we assume 0s and 1s are equally likely. Still have synchronization issues though (long 1s and long 0s)
- So how do we solve the synchronization issue? We can return to zero 0.o, but how? Let's change it from being a flat line zero to something different
- Manchester NRZ
	- Basic pulse $p(t)$, and we sent either $p(t)$ or $-p(t)$: ![[Pasted image 20261210144658.png]]
	- ![[Pasted image 20261210144741.png]]
		- Now, we can tell if the signal is all 1s or all 0s, which is better for synchronization. 
		- Now, we solve the synchronization and dc component issue with this pulse shape.
		- However, this increases the bandwidth required again due to the higher frequency of the pulse.  **Uses 2x BW for the same data rate (not good)**
- Return-to-zero (RZ or RTZ)
	- The signal must return to zero during each *symbol* interval. 
	- ![[Pasted image 20261210145025.png]]
	- Unipolar, $1 = p(t), 0 = 0$
		- ![[Pasted image 20261210145103.png]]
		- Again, we have a high dc component, but it's good for synchronization
	- Bipolar, $1= p(t), 0= -p(t)$
		- ![[Pasted image 20261210145149.png]]
		- No DC component, and it's good for synchronization. 
	- Both of these have the same bandwidth issue as the Manchester code, but why do we want this instead?
		- Lower transmission power required overall
		- we can increase the width of the squares of RZ in order to decrease the bandwidth
		- it might be easier to implement physically too
# Power Spectral Density of Line Coding
- Math incoming, i'm tired of writing it
	- Transmitted signal: $y(t) = \sum_ka_kp(t-kT_S)= p(t) * \sum_ka_k\delta(t-kT_s)$
	- ![[Pasted image 20261210151248.png]]
	- $S_\gamma(t) = |p(t)|^2 \cdot S_x(t)$ where $S_x(t)$ is the PSD of x(t). $|p(t)|^2$ is determined by the pulse shape and type of line code. $S_x(t)$ is affected by the type of line code (unipolar or bipolar)
	- ![[Pasted image 20261210151301.png]]
		- So how do we compute this? How do we compute the PSD of x(t), aka the impulse train. 
	- $R_x(\tau) \leftrightarrow S_x(t)$ where $R_x(\tau) = \lim\limits_{T \rightarrow \infty} \frac{1}{T} \int_{-T/2}^{T/2} x(t)x(t-\tau)dt$ (autocorrelation)
	- ![[Pasted image 20261210155241.png]]
	- 