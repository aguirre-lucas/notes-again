# Agenda
1.  Advantages of Digital Communications
2. Desirable Properties for Digital Modulation
3. Line Coding
# Advantages of Digital Communications
- Different response to noise
	- Noise can be presented in a digital communication system without necessarily degrading the quality of the signal after demodulation.
		- i.e. the signal representing a it can be noisy, but the bit can still be demodulated correctly.
	- In analog communications, any noise in the received signal will result in noise in the demodulated signal
	- In addition, in digital communications, we can use error-control coding to detect and/or correct any errors that occur
- So let's say we want to transmit two bits,
	- ![[Pasted image 20261210130322.png]]
	- this is one way to error code called repetition coding, which kind of sucks
	- ![[Pasted image 20261210130416.png]]
	- add a parity bit, helps recover the other bits if error. this is formally called
- Source encoding/compressiong
	- Source coding can be applied to digital signals to remove redundancy. 
		- Many analog (and digital) signals often have a high amount of redundant information embedded in them
		- By removing the unnecessary redundancy, the bandwidth required to transmit the signal can be reduced
		- Most of the practical techniques to compress a message operate in the digital domain. 
	- Example: The vocoder in a cellphone takes the sampled keep (typically 64 kbps) and compresses it to < 10 kbps (POTS). 
- Security
	- Encryption and scrambling are two techniques that can be applied to a  digital communication signal to make it harder for someone to recover the message signal
- Data Transmission and Storage
	- Much information to be transmitted is already digital
	- Digital storage of information is convenient, inexpensive, and does not suffer from degradation in same way as analog media
- Information Agnostic
	- A digital communication system can send many types of information, such as voice, video, or data using the same exact digital communication techniques because all can be formatted as streams of bits.
		- Like Voice over IP over wireless LANs that also send computer data, streaming video and music, etc.
	- In analog communication schemes, modulation must match the media
- Multiplexing/multiple access
	- With digital communications, there are more options to share a channel among users
		- For example, in analog cellular communications ,the only practical way to divide the available resources within a cell is FDMA, and FDD
	- With digital communications, the communication medium can be divided in time slices or by using codes that are (approximately) orthogonal
- Reproduction and Regenerative Repetition
	- A digital signal can be reproduced many times without noise being added at each stage of reproduction, which isn't possible for analog signals
- Tradeoff of performance & compleity,
	- With digital communications, we can add complexity to a system to increase its performance
	- For example, in the same bandwidth, the data rate has been increase in each generation of wifi
		- ![[Pasted image 20261210135446.png]]
# Desirable Properties for Digital Modulation
- The two most important properties are:
	- **Spectral efficiency** - Typically defined as information rate transmitted per unit of bandwidth (bits/s/Hz). Higher is better
	- **Energy efficiency** - Typically measured in terms of the Signal-To-Noise ratio(SNR) required to achieve a target error rate. Lower SNR = higher energy efficiency, which is better. *Generally, there is a trade-off between spectral efficiency and energy efficiency*
	- Shannon theorized that we can transmit with 0 error because it's a function of SNR, not code length or many parameters. Shoutout mr claude shannon, take info theory in 2028. In practice, we still have error though
	- **Synchronization Ability** - It should be possible to extract timing information from the modulated waveform. For waveforms that can result in long strings at a constant DC level, it is very difficult to determine the symbol timing.
	- **Favorable PSD** - The PSD should be matched to the channel and transmitter and receiver design. For instance, we generally don't want a DC component in a signal because that transfers power without carrying information. Low frequencies may be difficult to radiate, etc. 
	- **Error-detection or -correction capabilities** - Some modulation allow some types of errors to be identified and/or corrected
	- **Transparency** - In the absence of noise, it should be possible to recover the data without ambiguity from the transmitted waveform
- Modems
	- ![[Pasted image 20261210142057.png]]
	- Modem = MOdulate and DEModulate
	- EEL6535 mainly focuses on pulse shaping and modulation :eyes:
# Line Coding
- A class of digital modulation for baseband channels
- Usually binary (in this class)
	- $0 \rightarrow S_0(t)$
	- $1 \rightarrow S_1(t)$
	- Intuitively, we use nothing for 0 and a square wave for 1, and that is commond
- Two broad classes
	1. Non-return-to-zero (NRZ)
	2. Return-to-zero (RTZ)
	- RTZ means that the pulse returns to zero after the duration of the pulse, NRZ doesn't. 
- Non Return To Zero (NRZ)
	- Signals are not required to return to zero during the symbol interval. 
	- e.g.
		- Information sequence u=\[1 1 0 1 0\]
		- Unipolar NRZ (only 1 amplitude). Let's use the square wave for simplicity![[Pasted image 20261210142541.png]]
		- Notice how after the first bit, it holds the value instead of returning to zero
			- This may cause a synchronization issue, and you may not know when the signal starts or ends, and it's not energy efficient, thus creating a DC component. 
			- A DC component is easy to fix with modifying the pulse shape, i.e. Bipolar NRZ