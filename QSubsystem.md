## `CreateRequestDataForXXX()`

There are several variants of this function, which serve as convenience functions to create [[QQuantizedRequestData]] structs in different scenarios:

* `CreateRequestDataForTickRateChange()`
* `CreateRequestDataForTransportReset()`
* `CreateRequestDataForStartOtherClock()`
* `CreateRequestDataForSchedulePlaySound()`
* `CreateRequestDataForQuantizedNotify()`

In each case, the main thing it's doing is the same, just small tweaks to what fields get populated.