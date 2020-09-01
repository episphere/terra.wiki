There are several steps

It follows the steps described here:
https://snakemake.readthedocs.io/en/stable/executor_tutorial/google_lifesciences.html

### Service account
Create a service account with the following roles:
* Compute Network Viewer
* Firebase Develop Admin
* Service Account User
* Cloud Life Sciences Workflows Runner

### Create a minimum VM or use Google Cloud Shell, or use your own computer
It might be easier to use a VM, we have already created one with the proper set up for testing. Google Cloud Shell is also convenient but it only has 5GB storage and has automatic timeouts. If you are using your own computer you will have to install gcloud cli.

On the compute node of your choice, install Snakemake via conda:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
. ~/.bashrc
conda install -c conda-forge mamba
mamba create -c conda-forge -c bioconda -n snakemake snakemake
conda activate snakemake
```

### set up the credentials
You might need to do `gcloud init` if you are using your own computer.
Download the key of the service account you created earlier and store it on a safe path on your compute node.
Set up the following environmental variables
```
export GOOGLE_APPLICATION_CREDENTIALS=<path-to-service-account-key>.json
export GOOGLE_CLOUD_PROJECT=<gcp-project-ID>
```

### Download the test data and store it on a gcp bucket
```
git clone https://github.com/snakemake/snakemake-tutorial-data
cd snakemake-tutorial-data/
gsutil rsync -r data <your-gcp-bucket>/snakemake-testing-data
```

### Run the pipeline
```
snakemake --google-lifesciences --default-remote-prefix <your-gcp-bucket>/snakemake-testing-data --use-conda --google-lifesciences-region us-east1
```

### Watch the progress
You will be able to see your job running on gcp lifesciences pipeline by using its API
`gcloud beta lifesciences operations list`
and you can watch its progress by
`gcloud beta lifesciences operations describe projects/<your-project-id>/locations/us/operations/<pipeline-run-id>`

### Not tested
* Not sure if it works with --use-singularity option