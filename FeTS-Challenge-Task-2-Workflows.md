Overview
Evaluating hospitals create MedPerf accounts.
Evaluating hospitals are data owners. Silo accounts can be anonymized (someone will need to keep the mapping for any debugging issues).
DKFZ is a benchmark owner and model owner
DKFZ registers the reference benchmark pipeline and test dataset
Silos register their datasets
Silos run the test pipeline against their data to test compatibility/compute resources
Competitors implement MLCubes according to template provided (David Jurado implementing, Max currently reviewing)
Competitors submit their MLCubes to DKFZ, not MedPerf
DKFZ evaluates submissions for compliance
First, TFDA checks for security issues
Second, MedPerf compliance test is used for compatibility
Compliant submissions are registered with MedPerf by DKFZ, and associated with the challenge benchmark
Once competitors submissions are registered and associated, Silos run the benchmark for each submission and upload the results to MedPerf
DKFZ can view the results in MedPerf for scoring and analysis
Results contain the metrics, pre-defined additional statistics, MedPerf username of data owner, MedPerf username of benchmark/model owner (DKFZ)
User Flows

FeTS Organizers
Acting as MLCube Owners
Via client or website?
Create user account(s)
For each of [Data preparation, reference model, metrics] cubes:
Author cube
Check in github files
Upload image to hosting site
Upload any tarballs
Register with MedPerf

Acting as Benchmark Owners
Via client or website?
Create and configure FeTS Challenge 2022 Benchmark:
…
Upload and register compatibility test dataset
Approve/Request dataset associations from Hospital Evaluators

Hospital Evaluators
Acting as Data Owners
Create user accounts
Download medperf client
Follow benchmark instructions on how to structure raw data on disk
Use client to prepare, approve and register dataset
Request dataset association with benchmark
Runs sanity test against reference pipeline
… time passes
For each competitor model:
Download and approve model
How to streamline? Enable processing all models?
Run benchmark pipeline using model
Approve and upload results

Competitors
Acting as MLCube Owners
Create competition model
Create user accounts
Download medperf client
Prepare and register Cube
Put model in cube
Check in github files
Upload image to hosting site (provided somehow??)
Register with MedPerf
Request model association with benchmark
Runs sanity test against reference pipeline
