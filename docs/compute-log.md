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
  Time:    0.0906 seconds

Benchmark 2 — list comprehension (n=1,000,000)
  First 5: [0, 1, 4, 9, 16]
  Time:    0.0540 seconds

Benchmark 3 — string join (n=100,000)
  Length:  588,889 characters
  Time:    0.0117 seconds

==================================================
SUMMARY
==================================================
  sum benchmark:    0.0906s
  list benchmark:   0.0540s
  string benchmark: 0.0117s

  Memory

	16.0 GB

	Speed:	3200 MT/s
	Slots used:	2 of 2
	Form factor:	SODIMM
	Hardware reserved:	295 MB

	Available	2.9 GB
	Cached	2.9 GB
	Committed	15.5/17.3 GB
	Paged pool	599 MB
	Non-paged pool	581 MB
	In use (Compressed)	12.7 GB (269 MB)

