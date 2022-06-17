# Overview
* Evaluating hospitals create MedPerf accounts.
* Evaluating hospitals are the data owners.
* DKFZ has an account and is a benchmark owner and model owner
* MLCommons are admins (Alejandro, Johnu, Micah) 
* FeTS challenge has it's own dedicated MedPerf server (www.medperf.org/fets or similar)
* DKFZ registers the reference benchmark pipeline and test dataset
* Evaluating hospitals register their datasets
* Evaluating hospitals run the test pipeline against their data to test compatibility/compute resources
* Competitors implement MLCubes according to template provided (David Jurado transferred ownership to Max)
* Competitors submit their MLCubes to DKFZ via Synapse
* DKFZ evaluates submissions for compliance, hosts and registers them
* MedPerf team provides script to evaluating hospitals to download and verify submissions
* MedPerf team provides script to evaluating hospitals to run each model in the benchmark (results are not uploaded at this point)
* Evaluating sites (optionally) review and upload all results
* DKFZ can view the results in MedPerf for scoring and analysis

## DKFZ

* Create DKFZ medperf account
* Create FeTS Challenge Benchmark (expand this)
* Collect submissions
* Vet submissions
  * test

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
