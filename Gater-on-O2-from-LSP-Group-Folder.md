## Run Minerva Analysis on O2 and upload data from scratch3
​
We assume that you ran MCMICRO on your sample and generated a multichannel image (e.g., `*ome.tif`), a segmentation mask (e.g., `cellMask*.tif`), a spatial feature table (SFT, e.g., `*.CSV`) for the sample. We also assume here that your data are in `/files/` or `/n/files` which a computation node doesn't have access to, and we first transfer the files to a directory under `/n/scratch3`, but you can transfer them to anywhere as long as the computation node have access to the path.
​
1. Log into the transfer node and transfer the files to your directory under `/n/scratch3`.
​
* `ssh user@transfer.rc.hms.harvard.edu`
* `cp -r path/to/folder/data /n/scratch3/path/to/folder/`
​
2. Transfer the SFT (CSV) to a local folder using an SFTP client (e.g. Filezilla for Windows, CyberDuck for Mac).
​
3. Log into O2 with port fowarding to localhost:8000.
* `ssh -L 8000:localhost:8000 user@o2.hms.harvard.edu`
​
4. Run an interactive job.
* `srun --pty -p interactive --mem 10G -t 0-12 --tunnel 8000:8000 /bin/bash   `
* NOTE: This can take a minute.
​
5. Run gating tool.
* `module load conda2`
* `conda activate /n/groups/lsp/gater/env_gating`
  * If this is your first time activating the environment, you may see the following error: `CommandNotFoundError: Your shell has not been properly configured to use 'conda activate'.`
  * Please run `conda init bash`, then exit the interactive job with `exit  `, and start another interactive job with `srun --pty -p interactive --mem 10G -t 0-12 --tunnel 8000:8000 /bin/bash`
  * Then you will need to re-run `module load conda2` and `conda activate /n/groups/lsp/gater/env_gating`
* `cd /n/groups/lsp/gater/minerva_analysis`
* `python3 run.py`
​
6. Open `http://localhost:8000/` on the browser.
​
7. Upload the dataset using paths for files on scratch3. The CSV file should be uploaded from a local directory.
* The paths for files on scratch3 should start with /n/scratch3/ (e.g. `/n/scratch3/path/to/dataset/registration/image.ome.tif`)

This workflow was developed by Kenichi Shimada and Jeremy Muhlich at the Laboratory of Systems Pharmacology (LSP).