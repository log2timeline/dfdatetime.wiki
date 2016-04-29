## Accuracy and precision

* **accuracy** is used to describe the closeness of a measurement to the true value;
* **precision** is the closeness of agreement among a set of results.

In NTFS data and time values are stored using a [FILETIME structure](https://msdn.microsoft.com/en-us/library/windows/desktop/ms724284(v=vs.85).aspx). The FILETIME structure stores a date and time value as a 64-bit integer that represents the number of 100-nanosecond intervals since "January 1, 1601 00:00:00.0000000 UTC". This provides an upper bound of a 100-nanosecond interval **data granularity**. For disambiguation we'll refer to this as **datetime storage granularity**.

However this does not have to mean that the actual value stored within the FILETIME structure has a 100-nanosecond interval data granularity. E.g. the FILETIME MSDN article also mentions that on NTFS, the access time has a **resolution** of 1 hour. For disambiguation the term resolution is comparable with that of [Display resolution](https://en.wikipedia.org/wiki/Display_resolution) or [Audio resolution](https://en.wikipedia.org/wiki/Audio_bit_depth), we'll refer to this as **datetime value granularity**.

The FILETIME MSDN article also mentions that some values should be interpreted not as date and time values e.g. 0xFFFFFFFF can be used to specify that a file's previous access time should be preserved, or 0 to specify that the date and time value is not set. For disambiguation we'll refer to this as **datetime value semantics** (in other words meaning or representation).

## Digital forensics significance

A large part of digital forensic analysis is about the interpretation of computer data. If date and time values are converted from a storage format to another storage format or a string representation we are likely to change granularity and semantics in the process. If the analyst is aware of this the impact should be minimal, however if we wish to have automation assisted analysis we'll have to preserve concepts of granularity and semantics and represent them in a machine process-able manner. So that the automation can distinguish between a FILETIME date and time value that is not set versus a FILETIME date and time value that represents "January 1, 1601 00:00:00.0000000 UTC".

Another aspect relevant to digital forensic analysis is how to represent a datetime value with a value granularity of 1 day (e.g. FAT access time) in a timeline of microseconds, where the analyst is only interested in the events that occurred within a specific hour on that day. Technically the access time should be included in the resulting timeline since the access could have occurred during that specific hour.

## References

* [Wikipedia: Accuracy and precision](https://en.wikipedia.org/wiki/Accuracy_and_precision)
* [Wikipedia: Computer forensics](https://en.wikipedia.org/wiki/Computer_forensics)
* [Wikipedia: Granularity - Data Granularity](https://en.wikipedia.org/wiki/Granularity#Data_granularity)
* [Wikipedia: Semantics](https://en.wikipedia.org/wiki/Semantics)
* [FILETIME structure](https://msdn.microsoft.com/en-us/library/windows/desktop/ms724284(v=vs.85).aspx)
* [File Times](https://msdn.microsoft.com/en-us/library/windows/desktop/ms724290(v=vs.85).aspx)
* [Precision and accuracy of DateTime](https://blogs.msdn.microsoft.com/ericlippert/2010/04/08/precision-and-accuracy-of-datetime/), by Eric Lippert, April 8, 2010