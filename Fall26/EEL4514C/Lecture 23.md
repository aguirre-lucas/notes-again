# Agenda
1. PLL in Presence of Modulation
2. Superheterodyne Receiver
3. Applications of FM
# PLL in Presence of Modulation
- So here, we assume the input signal is our FM signal. The one reason we can't do the incoherent detection in AM modulation is because at the receiver we can't get the exact phase. Now, it turns out that we can use PLL to generate a local carrier with the correct phase from the received signal. 
-  So, the goal here is to generate the local carrier with the right phase in order to do the coherent demodulation. So if we transmit AM signal, DSB-SC signal with carrier, if we do that in addition to the envelope detector, we can create a narrow filter in order to filter the carrier out and use that to do the coherent detection. But normally, the quality of the carrier might be bad because of that narrow filter and potentially filter out the message information. 
- DSB-SC: $m(t)\cos(\omega_ct + \phi)$
- Good: $A\cos(\omega_c t + \phi)$
	- the $\phi$ want to be as close as possible, but if there's a small difference it's ok
	- now we have m(t) instead of a constant A like in our previous analysis, so we don't want m(t) when generating the local carrier
	- Two approaches to doing this
		1. Squaring Loop
		2. Costas Loop
- Squaring Loop
	- ![[Pasted image 20261110153110.png]]This allows for incoherent demodulation by creating the carrier! We pass v2 through a limiter (sgn())
- Costas Loop (simpler)
	- It's similar to QAM having I/Q So now our $v_3(t)$ will look like![[Pasted image 20261110160104.png]]
		- So now we've regenerated the carrier![[Pasted image 20261110160049.png]]
# Superheterodyne Receiver
- Problem: Need bandpass filters around desired signal, but it is hard to build tune-able filters that are very selective (high Q)
	- So, moving a filter in a frequency band is pretty simple, using a complex exponential. So, building a high Q filter on a certain frequency band and move it in the frequency domain to have a high quality filter across all the frequency bands we want. 
- Superheterodyne uses a fixed, high Q bandpass filter at an intermediate frequency (IF). 
- Standard IFs 
	- AM: 455 kHz
	- FM: 10.7 MHz
	- TV: 38 MHz
	- so we can design bandpass filters for these specific IFs
- Incoming signal is mixed with a carrier using an adjustable local oscillator frequency: $f_{LO}$
	- In: $\omega_c$
	- Out: $\omega_{IF}$
- Basically we multiply our signal by a local carrier generated using the $f_{LO}$
- $s(t) = Ag(t)\cos(\omega_c t + \theta)$
- $s(t)\cos(\omega_{lo}t) = \space ?$
- ![[Pasted image 20261208145837.png]]
	- Is there any problems with this approach? 
- Let's consider a simple example
- ![[Pasted image 20261208151002.png]]
- If we were to implement this on all channels on the same frequency band, we'll shift everything that lies on that band, creating issues with collision, or contamination, on the frequency band! The special case in blue maps directly back on to $\omega_{IF}$. So in order to fix this we need a tune-able bandpass filter around $\omega_c$. This filter doesn't have to be high Q
	- ![[Pasted image 20261208154528.png]]
- It's much easier to filter out the image station than adjust channels. Need a low Q, tune-able bandpass filter
- ![[Pasted image 20261208154734.png]]
- Some applications
	- FM Broadcast Radio
	- ![[Pasted image 20261208154951.png]]Useful for lab 9, and also comes back from lab 3 with the digital HD radio stuff
	- ![[Pasted image 20261208155016.png]]OFDM allows for these digital signals to be sent
- US Advanced Mobile Phone System (AMPS)
	- 1G mobile phone system, all analog. Read slides for more info on both of these
	- Used frequency-division duplexing :0 (FDD)
	- ![[Pasted image 20261208155344.png]]
	- Pretty cool. 