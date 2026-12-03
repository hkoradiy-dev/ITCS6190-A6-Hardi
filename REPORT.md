# Assignment #6: Report

**Name:Hardi Koradiya**

**Student ID: 801484363**

**Email:hkoradiy@charlotte.edu**

---

## Seed and day

Seed used for `datagen.py`:801484363

Your day for query 3: 2026-09-14

Account used (own account on the free plan, or Learner Lab): own on account on free plan

---

## The Glue job

The two lines printed by the job on Glue (Run details, Cloudwatch logs, Output logs):

```

```

![Glue run](screenshots/1_glue_run.png)
![S3 partitions](screenshots/2_s3_partitions.png)

Duration of the run, number of workers, and your estimate of what the run cost (Glue bills
per DPU-hour; a G.1X worker is 1 DPU; look up the current price for `us-east-2`):

Glue version: 5.0

Execution time: 1 minute 18 seconds

Startup time: 7 seconds

Number of workers: 2

Worker type: G.1X

Total capacity: 2 DPUs

DPU hours: 0.043333

Using an estimated price of $0.44 per DPU-hour:

0.043333 × $0.44 = $0.0191

The estimated Glue job cost was approximately $0.02.


In the hands-ons you started a Spark cluster with Docker before every job. What did you
have to start or manage here, and what did Glue do for you? Name one thing you give up in
exchange.

- With Docker, I had to start and manage the Spark containers, including the master and worker nodes, before running a job. With AWS Glue, I only had to configure and start the job. Glue automatically provided and managed the Spark environment and resources needed to run it. One thing I give up is control over the Spark cluster configuration and the underlying infrastructure.




## Catalog and Athena

![Tables](screenshots/3_tables.png)
![Query 3](screenshots/4_athena_q3.png)

Size of `raw/` and size of `processed/` in S3 (Calculate total size):

- Raw folder: approximately 3.4 MB

- Processed folder: approximately 1.8 MB

- Combined total: approximately 5.2 MB

The result of each query is in `results/`. One sentence on what each result tells you, and
its Data scanned:

- Query 1:Data scanned: 6.26 KB.  -> Airport had the highest trip count in the returned results, with 5,683 trips and $150,650.71 revenue.

- Query 2: Card payments had the highest number of trips (29,894), while cash payments had the highest average fare ($19.06). Data scanned: 287.06 KB


- Query 3O: on September 14, 2026, the South borough had the most pickups at 2 AM, with 30 trips. Data scanned: 2.25 KB 


The experiment: Data scanned by the sum of fares over all trips, and by the same sum for
your day only. Explain the difference: what did the job do that makes it possible, and how
does Athena use it?

- Sum of fares over all trips — Data scanned: 269.82 KB

- Sum of fares for September 14, 2026 — Data scanned: 8.97 KB

- Sum of fares over all trips: $1,102,234.57

- Sum of fares for September 14, 2026: 37275.82 

The Glue job converted the original CSV data into Parquet files and partitioned the trips data by pickup_date. Athena uses these partitions to avoid reading data from dates that are not needed by a query. Therefore, the query for one day scanned only 8.97 KB, compared with 269.82 KB for all trips. This is called partition pruning.


Athena bills by data scanned. Give two reasons why these queries would cost more on the
original CSV file than on your Parquet tables.

1. CSV files are plain text and generally require Athena to read and parse more data. Parquet uses a compressed columnar format, which can reduce the amount of data read.

2. Parquet allows Athena to read only the columns needed by a query instead of reading every column. The partitioned Parquet data also allows Athena to skip unrelated date partitions.




## Security

The role used `AmazonS3FullAccess`. Write the IAM policy (JSON) that would give the job only
what it needs: read `raw/`, write `processed/`, in your bucket only.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListRequiredBucketPrefixes",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::ridecity-801484363",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "raw",
            "raw/*",
            "processed",
            "processed/*"
          ]
        }
      }
    },
    {
      "Sid": "ReadRawData",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ridecity-801484363/raw/*"
    },
    {
      "Sid": "WriteProcessedData",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": "arn:aws:s3:::ridecity-801484363/processed/*"
    }
  ]
}

This policy is scoped to the assignment bucket. It allows the job to list the required prefixes, read files under raw/, and write files under processed/. It is the restricted policy requested in the report; it does not mean this was the policy actually attached during the run.
```

## Cleanup

![Cleanup](screenshots/5_cleanup.png)

What you deleted, in order:

1. Deleted the S3 bucket and its contents, including the raw/, processed/, and athena-results/ folders.

2. Deleted the Glue job before removing its IAM role.

3. Deleted the IAM role used by the Glue job.

4. Removed the Athena query results and related assignment output.

5. Deleted the Glue crawler.

6. Deleted the Glue Data Catalog database and its tables.

## Problems

Any error you hit on AWS and how you fixed it, or "none":

- None. The AWS Glue job completed successfully, and I did not encounter any errors during the final run.