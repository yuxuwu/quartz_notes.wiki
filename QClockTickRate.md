Class used for conversion between Ticks, Time, Frames, and Musical Durations.

Can convert QCommandQuantization (musical duration) to frames.
Can convert QTimeSignatureQuantization (time signature denominator) to frames.
Both these essentially represent one musical beat.

>If we want to build a musically agnositc option for Quartz, we need to be able to convert between Time and Frames. How does it calculate between musical durations and frames, and how can we change that to time?

## `GetFramesPerDuration()`

### Parameters
1. QCommandQuantization InDuration
2. QTimeSIgnatureQuantization InDuration

Returns a `double`, which is the number of Frames.
### Implementation
This function is essentially a giant switch-case for all the possible values of the QCommandQuantization Enum. All results are based off of the Frames for Tick, which is the smallest time duration we are allowed to have. Thus, the more interesting aspects of implementation is not actually in this function, but in `RecalculateDurationsBasedOnFramesPerTick()`.

## `RecalculateDurationsBasedOnFramesPerTick()`

This function is usually not called by itself, but rather, only after setting a value to `FramesPerTick`. After setting `FramesPerTick`, we update several other timing related members that are dependent.

### How is `FramesPerTick` calculated?
* Calculated from BPM
	* BPM describes the time value of a beat. **60 beats per minute** means each beat will be **1 second**.
	* How many frames are in **1 second**? This is determined by the Sample Rate. By default, the Sample Rate is 44.1khz, or **44,100 Samples per Second**.
	* If each beat is a quarter beat (1/4), and a tick represents a 32nd note (1/32), then we need to divide the Frames per Beat by 8. 44,100 divided by 8 is **5512.5 frames** per Tick.
	* To reiterate, one Tick is a 32nd note, which lasts 1/8 of a second given a BPM of 60.
	* The final formula for FramesPerTick from BPM is:
		* 1/8 * 60/BPM * SampleRate = FramesPerTick
### What are Frames used for?

1. Compare two durations
	Frames are used to judge the distance between two musical durations in Quantization, since Quartz's implementation of musical time is not done mathematically, but arbitrarily through a set of Enums (one of the problems with extending Quartz).

	The AudioComponent uses Frames to determine if a Sound should be processed immediately or if it the duration is large enough that we can queue it for later.

## A Modification to TickRate and TickRate related functionality to support arbitrary measure lengths for BMS

The main problem with TickRate is that it is tied to basic musical notation, which is too basic to be used for constructing complex rhythms. Instead of adding more and more options to the Enum list, it would be better to create a musically agnostic solution so that developers can define their own method of constructing measures based on a more fundamental type, namely, **Fractionals**, as opposed to discretely enumerated **Musical Beats**.

Fractions will allow us to describe divisions of measures that don't have to fall under divisions of 2.

To support fractionals, we simply need to know the number of beats within a measure in addition to a measure's time signature. TickRate only supports a measure's TimeSignature, we should modify it so that it also supports the number of beats.