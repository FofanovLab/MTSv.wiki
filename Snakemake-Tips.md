# Cluster Configuration
Each step of the pipeline is broken up into a number of different Snakemake rules. Each rule can be submitted as a job on a cluster using commands for the appropriate scheduler. This is accomplished by creating a cluster configuration json file that outlines the resources that should be applied to each rule. There can also be a default setting which will be the fall-back position for rules that are not provided a specific configuration. Any of the variables defined in the json can be accessed when defining the cluster script.

### Example Configuration 
`cluster.cfg`

***

```
{
    "__default__" :
    {
        "job-name": "mtsv",
        "account" : "username",
        "time" : "1:00:00",
        "mem" : 2000
    },
    "readprep" :
    {
        "job-name": "readprep",
        "time" : "00:30:00",
        "mem" : 2000
    },
    "readprep_report" :
    {
        "job-name": "readprep_report",
        "time": "1:00:00",
	"mem": 20000
    },
    "binning" :
    {
        "job-name": "binning",
        "time" : "24:00:00",
        "mem" : 60000
    },
    "binning_report" :
    {
	"job-name": "binning_report",
        "time": "2:00:00",
        "mem": 60000
    },
    "collapse" :
    {
        "job-name" : "collapse",
        "time" : "20:00",
        "mem" : 30000
    },
    "signature" :
    {
        "job-name": "signature",
        "time": "00:30:00",
        "mem": 10000
    },
    "summary" :
    {
        "job-name": "summary",
        "time" : "1:00:00",
        "mem" : 30000
    },
    "summary_report" :
    {
	"job-name": "summary_report",
        "time": "2:00:00",
        "mem": 256000
    },
    "analyze":
    {
        "job-name": "analyze",
        "time": "1:00:00",
        "mem": 6000
    },
    "random_kmers":
    {
	"job-name": "random_kmers",
        "time": "5:00:00",
	"mem": 60000
    }
}

```
The values in the cluster configuration file can be accessed using the `cluster` keyword when passed to the `--cluster` argument. For example, using slurm:
```
mtsv binning -c mtsv.cfg --threads 8 --cluster-config cluster.cfg 
--cluster "sbatch --mem {cluster.mem} --time {cluster.time}
--job-name {cluster.job-name} --output ./Logs/{cluster.job-name}_%A.log
--cpus {threads}"
```
For the binning jobs, `cluster.mem`, `cluster.time`, and `cluster.job-name` values will be pulled from the `cluster.cfg` file under "binning". `threads` is a keyword in each rule so it can also be accessed in the cluster argument. We set threads to 8 so 8 cpus will be requested. MTSv binning also runs the rule `collapse`. When the collapse script is generated it will fill in the cluster values using the information under "collapse" in the `cluster.cfg` file. Collapse does not run on multiple threads and therefore the `threads` keyword is hardcoded at one. This means that only one cpu will be requested when running the collapse job. 

If not specified, Snakemake assumes that only one core is available and will therefore scale back the number of threads to one. To tell snakemake how many cores to use, pass `--cores N` and Snakemake will start as many jobs as it can using the specified number of threads on N cores. 


# Troubleshooting
## Locked directory
Snakemake locks the working directory when it is running and, in the event that the process does not exit gracefully, a stale lock may remain until the directory is manually unlocked.  MTSv attempts to catch these situations and call the unlock command before exiting. However, some cases may not be caught and will require the MTSv command to be rerun with `--unlock` appended as an argument. Once the directory is unlocked, the original command can be rerun.

## Incomplete Files Exception
When an error occurs during execution, Snakemake recognizes the error and deletes incomplete files. If the process is terminated unexpectedly, such that Snakemake cannot delete the files, they will be marked in the metadata as incomplete. When the process is restarted, the incomplete files are detected and must be handled before restarting. The two options are `--rerun-incomplete`, which will delete the files, and `--cleanup-metadata`, which will reset the metadata to ignore the incomplete status. Either of these options just need to be appended to the original MTSv command that produced the exception.

## Nothing to be done (even when parameters change)
Snakemake does not always catch when parameters change and may therefore claim that nothing needs to be done for certain rules. If this occurs, rerun the same command but add `--force` or `--forceall` to ensure the rules are rerun with the new parameters.

