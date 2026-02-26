==================================================
SYSTEM INFORMATION
==================================================
OS:         Windows 10
Version:    10.0.26200
Machine:    AMD64
Processor:  Intel64 Family 6 Model 154 Stepping 3, GenuineIntel
Python:     3.10.9 (tags/v3.10.9:1dd9be6, Dec  6 2022, 20:01:21) [MSC v.1934 64 bit (AMD64)]

Benchmark 1 — sum(range(5,000,000))
  Result:  12,499,997,500,000
  Time:    0.0793 seconds

Benchmark 2 — list comprehension (n=1,000,000)
  First 5: [0, 1, 4, 9, 16]
  Time:    0.0379 seconds

Benchmark 3 — string join (n=100,000)
  Length:  588,889 characters
  Time:    0.0100 seconds

==================================================
SUMMARY
==================================================
  sum benchmark:    0.0793s
  list benchmark:   0.0379s
  string benchmark: 0.0100s

Memory

	16.0 GB

	Speed:	3200 MT/s
	Slots used:	2 of 2
	Form factor:	SODIMM
	Hardware reserved:	295 MB

	Available	3.9 GB
	Cached	2.3 GB
	Committed	18.4/21.1 GB
	Paged pool	668 MB
	Non-paged pool	673 MB
	In use (Compressed)	11.7 GB (484 MB)
