# EPFL 2027 LUT6 area candidates

Author: **Mrunal Shende**  
Department of Computer Science and Engineering, Indian Institute of Technology Indore, India  
Contact: phd2301101003@iiti.ac.in

Ten candidate implementations improve the pinned published area references by
49 LUT6 in total (56,054 → 56,005), with no paid-level regression.
All LUT counts and levels were independently checked. Original-function
equivalence is established for eight; multiplier and square remain pending.
The archive includes all ten candidates for review and does not label the two
pending cases as formally verified.

The two-page methodology gives the mathematical model and numbered algorithm.
results.csv gives the per-circuit counts, levels and concise proof status.
Starting networks are the published EPFL area implementations at commit
82d8cc6910419298e713a46644ed59fd3df53038. BASELINE_CREDITS.csv credits their
contributors; REFERENCE_LICENSE.txt preserves the reference license. These
baseline credits are separate from the sole authorship of this submission.

Check extracted contents using: sha256sum --check SHA256SUMS.txt


