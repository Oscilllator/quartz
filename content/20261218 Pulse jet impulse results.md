# New reference pressure sensor

I gave up on all the half measures with regards to the reference pressure sensor and went ahead and fabricated a copy of the main pressure sensor, the same kulite water cooled one. 

That looks like this now:

![[Pasted image 20261218163353.png]]

I also did not have any more copies of the metal 3D print that had a press fit. Only ones that were designed to be expoxied. It was done in a jiffy on the laser welder though, then post machined to get it flush so it would fit into the 1/2" plumbing fitting:

![[Pasted image 20261218163453.png]]

# Overall measurement approach

Single-pulse measurements were taken by unscrewing the spark plug, squirting 3 seconds of propane in with a blowtorch, waiting ~one second, then igniting. After a while I figured out that 4 seconds with no wait was actually better. No need to hang around to wait for the fuel to mix.

### Inlet tube

The pressure sensor can be moved in and out of the inlet tube, and this is one axis to take measurements. But there is also a dodgy old piece of sheet metal attached onto the inlet, and that in turn can be moved in and out. This movable inlet tube is one additional axis along which to verify simulations against the real world:

![[Pasted image 20261223221531.png]]

### Sensor and air flush

Since we haven't been able to get the pulse jet to run reliably without compressed air, I installed a ducted fan, one of those ones that probably comes from a dyson factory, with an extra duct to deliver a lot of air down the air intake like so:

![[Pasted image 20261223222110.png]]

I initially thought that for the single pulse measurements I would need to flush the air out after each pulse to get good fuel-air mixing, but this proved not to be the case. An extra second or two or propane and you get a bang that's plenty loud. It was still useful however in cooling down the stationary pressure sensor, which started to get a bit hot as the measurements continued.

### Measurement collection

I took the measurements manually with a blowtorch to provide the propane + ignition, with the spark plug unscrewed to provide access to the combustion chamber. 

![[Pasted image 20261223222909.png]]

Then claude extracted each pulse and used the surrounding comments I had left inline in the time series to label the measurements appropriately, e.g. the position of the sheet metal inlet tube extension.

## Initial results
This ignition is from when the pressure sensor was well inside the combustion chamber:

[![[Pasted image 20261218165130.png]]](https://harrydb.com/static/pulsejet-impulse-20261218.html#single-shot?shot=11)

The offset here is not real I think, an artifact of the two different sensors used. Here is one with the pressure sensor at the end of the air inlet:

[![[Pasted image 20261218212644.png]]](https://harrydb.com/static/pulsejet-impulse-20261218.html#single-shot?shot=16)

These are supposedly shifted with respect to each other. Here is a plot taking a couple of measurements down the length of the pipe, and correlating the pressure measurement against the reference:

[![[Pasted image 20261218212832.png]]](https://harrydb.com/static/pulsejet-impulse-20261218.html#motor-x-position-vs-pressure-ref-time-shift-t?shot=21)

So it looks like while the moving sensor is inside the combustion chamber it receives the pulse at more or less the same time as the reference, but then a delay becomes detectable as the moving sensor moves out the air inlet.

Here is one of the correlation plots on the right, to show what that looks like:

[![[Pasted image 20261223221202.png]]](https://harrydb.com/static/pulsejet-impulse-20261218.html#single-shot?shot=16)

The overall time-series signal on the left looks kind of noisy, but the correlation plot on the right is pretty good. So the limit is presumably that the pressure wave will have a different shape as it propogates down the inlet tube rather than any inherent SNR issue. Which is good, because I was a bit worried that the SNR was kind of bad.

### Turbulence/noise

When both pressure sensors are well inside the combustion chamber, the pulse shape looks pretty reasonable and more or less identical. There is a clear small initial pulse, a large following one, then a ring-down:

[![[Pasted image 20261224083847.png]]](https://harrydb.com/static/pulsejet-impulse-20261218.html#single-shot?shot=30)

But when the moving pressure sensor is placed further up the air inlet, there is a bunch of spiky 'noise' in the pressure reading:

[![[Pasted image 20261224083941.png]]](https://harrydb.com/static/pulsejet-impulse-20261218.html#single-shot?shot=17)

I first thought this was some kind of electrical issue but I don't see how this could be the case, since it's so dependent on the sensor position and the traces from within the combustion chamber match so well. Uncle claude says that it's turbulence which I suppose sort of makes sense, but I wouldn't know how to verify that. A mystery.

## Re-sweep with more data.

The above results where the delay increased as the moving sensor was swept down the inlet tube is kind of promising, but more data is wanted. As far as I can tell there are three important variables that can be extracted from each single pulse:
- Pulse amplitude. This seems pretty tricky because the exact quantity of fuel and mixing etc is unknown and important
- Frequency of ring-down. This should be determined by puls jet geometry and more or less independent of pulse amplitude
- Damping ratio of ring-down. This is mostly independent of pulse amplitude. The damping ratio should get worse as the signal amplitude increases, since then a proportionately greater amount of the gas will whoosh out the ends from turbulence and whatnot. But even for a large amplitude pulse, as it rings down it will necessarily pass through a lower amplitude of course.
- Time shift between the two pulses. Unclear to me how much this is determined by the amplitude of the pulse. If the flame-front is well subsonic (this is not a pulse detonation engine) then perhaps it's just determined by the speed of sound. But noticed the double-pulse in a lot of the measurements. This implies there is a small initial pulse, then a much larger subsequent one. If the combustion all happened in one go, then the pressure wave would propogate through cold air and the time delay would be trivial to calculated. But if there was a small initial pulse then the air inside the pulse jet could be of a large and unknown temperature. Speed of sound is of course strongly dependent on gas temperature, so correspondingly the time delay would then also have large uncertainty

So from these three points it seems to me that we should be able to match the last two in simulation reasonably well. The results aren't that great though. Here is the best simulation trace that was created from the first dataset:

[![[Pasted image 20261224085700.png]]](https://harrydb.com/static/pulsejet-impulse-sim-vs-measured.html#chamber-pressure-lined-up-on-the-main-bang?s1=f35h7&s2=)


Which is kind of alright. It at least gets the double hump, but the resonant frequency isn't quite right and you can always cook a simulation to match a single trace.

#### Data coverage
Now to collect more data! Here are all the inlet-length and pressure sensor position combinations I measured against:

[![[Pasted image 20261224085259.png]]](https://harrydb.com/static/pulsejet-impulse-20261223.html#data-coverage)

The idea here was to collect a grid of measurements against which a single set of simulation parameters could be measured.

### Results
#### Delay

[![[Pasted image 20261224090550.png]]](https://harrydb.com/static/pulsejet-impulse-20261223.html#delay-against-sensor-position?dk=0&shot=73)
These results look quite good at first glance, but you do have to be careful. Depending on what part of the pulse curve is used to calculate the delay, it ends up coming out radically different. The above is matching based on the overall shape. That results in a pulse alignment in time that looks like this:

[![[Pasted image 20261224090833.png]]](https://harrydb.com/static/pulsejet-impulse-20261223.html#single-shot?dk=0&sh=1&shot=38)

But if you match off e.g. the first rising edge or something, the results are not at all correct:

[![[Pasted image 20261224090959.png]]](https://harrydb.com/static/pulsejet-impulse-20261223.html#single-shot?dk=3&sh=1&shot=72)


## Matching simulation

![[Pasted image 20261224093136.png]]

The ordering of the inlet tube length here at least seem correct, as in the 153mm inlet tube length has a consistently higher delay than the 225mm long inlet tube length. 

![[Pasted image 20261224093343.png]]

Again here the trend is more or less correct, viz. the resonant frequency goes down as the inlet tube gets longer. For the most part I've been using openFOAM as the simulation environment for this work, but I also had it generate a custom one bespoke to this problem which runs >10x faster. You can see in this screenshot that the two have pretty different estimates of what the resonant frequency should be. I don't actually have a good reason to expect openFOAM to be better than the custom solver. et3

And here is the damping ratio:

![[Pasted image 20261224164245.png]]

No trend here either in the real results or in the simulation. That's a bit surprising to me, since I figured that one of the most important things for getting good oscillation in the engine would be a low damping ratio (good energy recovery) and I figured that would be a strong function of the inlet length.
## HTML files claude generated
This is just a list of the various analysis files claude generated over the course of these measurements. Most of the screenshots come from this.
- [18 December measurements: pulse delay and correlation](https://harrydb.com/static/pulsejet-impulse-20261218.html)
- [23 December measurements: sensor position and inlet length sweeps](https://harrydb.com/static/pulsejet-impulse-20261223.html)
- [Stability analysis: from impulse response to self-oscillation](https://harrydb.com/static/pulsejet-stability-analysis.html)
- [Simulated and measured shots compared](https://harrydb.com/static/pulsejet-impulse-sim-vs-measured.html)
- [Predicted frequency and damping against inlet length](https://harrydb.com/static/pulsejet-inlet-length-prediction.html)
- [Library of simulated single shots](https://harrydb.com/static/pulsejet-impulse-sim-library.html)
- [Animation of a simulated shot: 2 s of propane, 1 s wait, spark](https://harrydb.com/static/pulsejet-impulse-sim-animation.html)
- [Animation of a simulated shot with a 4 mm side hole](https://harrydb.com/static/pulsejet-impulse-sim-animation-side-hole.html)