# Household Energy Spark Pipeline

<img align="right" width="205" src="https://raw.githubusercontent.com/wiki/NavidBroumandfar/household-energy-spark-pipeline/images/guide.png" alt="A home electricity reading with a gap in its timeline.">

**How can 25,979 records have missing measurements while zero records go into quarantine?**

The pipeline keeps a valid timestamped reading with a missing measurement and marks it for analysis. A malformed record follows a separate path. Treating a missing measurement as zero would change what the electricity usage figures mean.

## Reconcile a recorded batch

1. Open the [verification report](https://github.com/NavidBroumandfar/household-energy-spark-pipeline/blob/main/docs/verification.md). The reference run ingested 2,075,259 source rows and retained the same number of curated rows. The 25,979 rows with missing values are already included in that total.
2. Check the quality evidence. The full run reported zero malformed rows. A separate Spark test supplied an invalid record and confirmed that it went into quarantine.
3. Compare the summary tables. The same source produced 34,589 hourly rows and 1,442 daily rows. These counts refer to different time intervals.

The [delivery package](https://github.com/NavidBroumandfar/household-energy-spark-pipeline/blob/main/README.md) pairs the Parquet files with a manifest and quality report. Before using a daily figure, check its time coverage and the missing measurements in that batch.
