Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

Sample B had low coverage, approximately 1/4 of the coverage that the rest of the samples had. Low coverage leads to a lower reading depth, which can lead to misinterpretation of heterozygous loci and variant alleles, causing FN and FP. It can also causes gaps in the genomic region coverage (Sample B had 98.1% genome coverage while the rest of the samples yielded 100%).
Sample D had low quality, which a mean phred score of 20, while the other samples had phred scores around 35. This can cause misaignment and issues with calling like FN and FP. 
Sample C had a poly-G tail, which just needed to be trimmed, and Sample A had no issues. 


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

Filtering is important to remove false negatives and false positives where the SNP does not meeet quality thresholds, but it runs the risk of removing true positives as well. Sample A was a perfect sample, but it yielded false negatives after filtering. This ideal quality made filtering a bad idea. Sample B being low coverage yielded many false negatives as well, indicating that an even more gentle method of filtering may be necessary for low coverage.  Sample C, with the issue of a poly-G tail, was similar to sample A after the tail was removed; it did not benefit from filtering. Sample D was low quality and did benefit from filtering. 
When comparing F1 values, samples A and C were called most accurately before filtering. Samples B and D were called most accurately after gentle filtering. This indicates that filtering is a good idea only when there are known issues with quality or coverage (excluding the issue of poly-G, which is easily trimmed at the start). Additionally, stringent filtering was never shown to be better than gentle filtering. 


> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

Sample B
Filter: Raw
False negatives:
| Chrom | Location|
| -- | -- |
| NC_001133.9 | 8027 |
| NC_001134.8 | 131693 |
<img width="2000" height="400" alt="image" src="https://github.com/user-attachments/assets/b214edf0-3a51-4919-85ca-45e1ca02a5bd" />
_**NC_001133.9, 8027**_
This marker is likely a false negative due to low coverage (read depth 3) and because all three reads matched the reference. This could be due to chance (the probability of the given reads not carrying the alternate allele).

<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/13e16b71-969d-4986-ae2f-94cb435f4a68" />
**NC_001134.8, 131693**
This marker is a false negative because it has no coverage (read depth 0). This issue would be solved with greater read depth. 



False positives:
| Chrom | Location|
| -- | -- |
| NC_001136.10 | 139214 |
| NC_001140.6 | 557281 |

<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/b63ca282-e9ee-46a0-aec0-d88b583491a0" />
**NC_001136.10, 139214**
This marker is a false positive because 2/6 reads carry the alternate allele. This could be due to a sequencing error or a misalignment.


<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/52fcb83d-10f1-42be-aa76-eb21e49b1c4f" />
**NC_001140.6, 557281**
This marker is a false positive because 1/6 reads carries the alternate allele. This could be due to a sequencing error or a misalignment.

