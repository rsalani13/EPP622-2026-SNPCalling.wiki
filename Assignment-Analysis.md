Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

Sample B had low sequencing coverage, with approximately one-quarter of the read count of the other samples. Lower coverage reduces read depth at individual loci, making it more difficult to distinguish true variants from sequencing errors and accurately identify heterozygous genotypes. This can lead to false-negative and false-positive calls, as well as gaps in genome coverage. Sample B covered 98.1% of the genome, compared with 100% for the other samples.
Sample D had lower read quality, with a mean Phred score of approximately 20, compared with scores around 35 for the other samples. Lower-quality reads have a greater probability of containing sequencing errors, which can introduce incorrect bases and contribute to false-positive or false-negative SNP calls.
Sample C exhibited a poly-G tail, an issue that can occur during sequencing and affect call accuracy. Trimming the affected region helps reduce these errors and improve downstream SNP calling. Sample A showed no notable sequencing quality issues.
Overall, read count determines how much evidence is available at each genomic position, while read quality determines how reliable that evidence is. Both are important for accurate SNP identification and genotype determination.


| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| A | raw | 4875 | 0 | 125 | 1.0000 | 0.9750 | 0.9873 |
| A | gentle | 4864 | 0 | 136 | 1.0000 | 0.9728 | 0.9862 |
| A | stringent | 4772 | 0 | 228 | 1.0000 | 0.9544 | 0.9767 |
| B | raw | 4422 | 23 | 578 | 0.9948 | 0.8844 | 0.9364 |
| B | gentle | 4419 | 0 | 581 | 1.0000 | 0.8838 | 0.9383 |
| B | stringent | 4347 | 0 | 653 | 1.0000 | 0.8694 | 0.9301 |
| C | raw | 4871 | 2 | 129 | 0.9996 | 0.9742 | 0.9867 |
| C | gentle | 4865 | 0 | 135 | 1.0000 | 0.9730 | 0.9863 |
| C | stringent | 4772 | 0 | 228 | 1.0000 | 0.9544 | 0.9767 |
| D | raw | 4859 | 15 | 141 | 0.9969 | 0.9718 | 0.9842 |
| D | gentle | 4851 | 1 | 149 | 0.9998 | 0.9702 | 0.9848 |
| D | stringent | 4761 | 0 | 239 | 1.0000 | 0.9522 | 0.9755 |

| Sample | Issue |
| -- | -- |
| A | none |
| B | low coverage |
| C | polyG |
| D | low quality |

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

Filtering helps remove unreliable SNP calls and reduce false positives, but stringent thresholds can also remove true variants, increasing false negatives. Therefore, the effectiveness of filtering depends on the initial read quality and coverage of each sample.
Sample A had high-quality reads and no major sequencing issues, yet filtering caused additional false negatives by removing true variant calls. This indicates that filtering provided little benefit for an already high-quality sample. Sample B had low coverage, which likely contributed to missed variants; filtering may have further reduced sensitivity, suggesting that gentler thresholds are more appropriate for low-coverage data. Sample C had a poly-G tail that was resolved through trimming, after which its performance was similar to Sample A. Filtering offered little additional benefit. In contrast, Sample D had lower read quality and benefited from filtering, which helped improve its overall SNP-calling accuracy.
Comparing F1 scores, Samples A and C performed best before filtering, whereas Samples B and D performed best after gentle filtering. Across the samples, stringent filtering yielded the lowest F1 scores, suggesting that more restrictive thresholds removed additional true positives without providing enough improvement in false-positive reduction to compensate.
Overall, filtering is most useful when it removes unreliable calls without substantially increasing false negatives. It may be less beneficial for high-quality data or data that can be improved through preprocessing, such as trimming poly-G tails. For low-coverage samples, conservative filtering may help preserve true variants, while lower-quality samples may benefit more from filtering. The optimal approach would be determined by comparing false positives, false negatives, and overall accuracy rather than assuming that stricter filtering always produces better results.


> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

Sample B
Filter: Raw
False negatives:
| Chrom | Location|
| -- | -- |
| NC_001133.9 | 8027 |
| NC_001134.8 | 131693 |
<img width="2000" height="400" alt="image" src="https://github.com/user-attachments/assets/b214edf0-3a51-4919-85ca-45e1ca02a5bd" />

_NC_001133.9, 8027_

This marker is likely a false negative due to low coverage (read depth 3) and because all three reads matched the reference. This could be due to chance (the probability of the given reads not carrying the alternate allele).

<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/13e16b71-969d-4986-ae2f-94cb435f4a68" />

_NC_001134.8, 131693_

This marker is a false negative because it has no coverage (read depth 0). This issue would be solved with greater read depth. 



False positives:
| Chrom | Location|
| -- | -- |
| NC_001136.10 | 139214 |
| NC_001140.6 | 557281 |

<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/b63ca282-e9ee-46a0-aec0-d88b583491a0" />

_NC_001136.10, 139214_

This marker is a false positive because 2/6 reads carry the alternate allele. This could be due to a sequencing error or a misalignment.


<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/52fcb83d-10f1-42be-aa76-eb21e49b1c4f" />

_NC_001140.6, 557281_

This marker is a false positive because 1/6 reads carries the alternate allele. This could be due to a sequencing error or a misalignment.

