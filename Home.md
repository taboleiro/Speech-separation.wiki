Welcome to the Speech-separation wiki!

How to run our training on HPC-cluster:

Setup

* Login to DTU HPC-cluster (https://www.hpc.dtu.dk/?page_id=2501)
  * run `ssh s212648@login2.hpc.dtu.dk` (with your student number)
  * run `linuxsh`
* Git clone repo
* Change wkdir to git folder (`cd asteriod`)
* Create virtual environment
  * run `module load python3/3.9.10`
  * run `python3 -m venv asteroids`
  * run `source asteroids/bin/activate`
  * run `pip install -r requirements.txt -f https://download.pytorch.org/whl/cu113/torch_stable.html`
* Download data
  * run dvc pull (most likely have to log in the first time)
  * run unzip data.zip
Jupyter notebook

https://gitlab.com/schiotz/jupyter-DTU-databar

Submitting the job

* submit_a.sh runs on gpua100 queue and submit_v.sh runs on gpuv100 (a is faster, but has less nodes available)
* Edit the .sh file with the command line options you need for the run
* Submit job to cluster (https://www.hpc.dtu.dk/?page_id=1416)
* bsub < submit_a.sh