The entry-point for *quantized playback*.

## `PlayQuantized()`

### Parameters
* UObject WorldContextHandle
* [[QClock]]Handle InClockHandle
* [[QQuantizationBoundary]] InQuantizationBoundary
* OnQECommandEventBP InDelegate
* float InStartTime
* float InFadeInDuration
* float InFadeVolumeLevel
* EAudioFaderCurve InFadeCurve

> InStartTime, InFadeInDuration, InFadeVolumeLevel, and InFadeCurve, are all common parameters for AudioComponent playback, and will be ignored for this Quartz specific document.
### Implementation
1. As a derived class of [[QTickableObject]], this part of the AudioComponent must be initialized with the QuartzSubsystem. Check if it's initialized, and if not, initialize it.
2. Get the smallest quantization duration for sounds that should be played in the future (half note).
	1. Form a [[QCommandQuantization]] object representing this time value.
	2. Form a [[QQuantizationBoundary]] object with that object
	3. Form a AudioComponentCommandInfo object with that object
3. Using the parameters this function was called with, form a AudioComponentPendingQCommandData object, so that this function call can be played back later. (CommandPattern)
4. If InClockHandle is null, early exit.
	1. Get the TickRate of the ClockHandle
		1. Using the TickRate, get the number of frames for the smallest quantization duration
		2. Using the TickRate, get the number of frames for the desired quantization duration
5. Compare frames
	1. If the desired quantization frames is less than smallest, then process command immediately (PlayQuantizedInternal())
	2. If the desired quantization frames is greater, then schedule the request for later (QClockHandle::QueueQuantizedSound).

## `PlayQueuedQuantizedInternal()`

### Parameters
* UObject WorldContextHandle
* AudioComponentCommandInfo InCommandInfo
### Implementation
1. From among this AudioComponent's PendingQCommandData, find those that match the CommandID of the requested InCommandInfo
2. Once found, form a PlayInternalRequestData object using the parameters from the pending Quartz Command.
3. Check for various things
	1. Is there a sound associated with this AudioComponent?
	2. Is there a clock handle associated with this command?
		1. Form a [[QQuantizedRequestData]] object with [[QSubsystem]]::CreateRequestDataForScheduledPlaySound() using the handle and the QuantizationBoundary
	3. Has the command been flagged to stop while it was queued?\
4. After passing all checks
	1. Add TickableObject's Subscriber to the Internal Request's GameThreadSubscribers
	2. PlayInternal() with previously formed Internal Request

## `PlayInternal()`

### Parameters
* PlayInternalRequestData InPlayRequestData
* SoundBase SoundOverride = nullptr
### Implementation
Since this function is very, very large (over 200 lines) and not all of it is relevant to Quartz, this will only cover the Quartz portion.

1. Form a ActiveSound object to describe the new active sound command. 
2. Add QuantizedRequestData from the Internal Request Data to the ActiveSound