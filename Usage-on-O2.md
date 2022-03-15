O2 is a high performance computing cluster at Harvard Medical School. Users can run Minerva Analysis on O2 and load datasets from the cluster with the following steps:

**Note: This workflow is currently optimized only for the gating branch.**

## Setup the **Gating Branch** of Minerva Analysis on scratch3

Please refer to the README for extended instructions.

1. Clone/upload the specific branch of Minerva Analysis that you want to use (i.e. gating)
* You can download the zip folder, unzip it, and upload it to scratch3 using an SFTP client (Filezilla for Windows, CyberDuck for Mac).

2. Install Anaconda on scratch3.
* Download the Linux installer to a local folder (https://www.anaconda.com/products/individual#linux)
* Upload the installer to scratch3.
* Install Anaconda: `bash /path/to/Anaconda3-2020.02-Linux-x86_64.sh`

3. Go to Minerva Analysis folder.
* `cd /path/to/minerva_analysis`

4. Create conda environment for Minerva Analysis.
* `conda env create -f requirements.yml`

## Run Minerva Analysis and upload data from scratch3

1. Transfer files from O2 transfer cluster (or elsewhere) to scratch3 cluster.
* `ssh user@transfer.rc.hms.harvard.edu`
* `cp -r path/to/folder/data /n/scratch3/path/to/folder/`

2. Transfer CSV file to a local folder using an SFTP client.

3. Log into O2 with port fowarding to localhost:8000.
* `ssh -L 8000:localhost:8000 user@o2.hms.harvard.edu`

4. Run an interactive job.
* `srun --pty -p interactive --mem 10G -t 0-12 --tunnel 8000:8000 /bin/bash`
* NOTE: This can take a minute.

5. Run gating tool.
* `conda activate minerva_analysis`
* `cd ~/src/minerva_analysis`
* `python3 run.py`

6. Open http://localhost:8000/ on the browser.

7. Upload the dataset using paths for files on scratch3. The CSV file should be uploaded from a local directory.
* The paths for files on scratch3 should start with /n/scratch3/ (e.g. /n/scratch3/path/to/dataset/registration/image.ome.tif)

This workflow was developed by Kenichi Shimada and Jeremy Muhlich at the Laboratory of Systems Pharmacology (LSP).