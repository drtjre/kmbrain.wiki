## Home Directory

/scicore/home/stieltjb/rethom/

username: **th***********
password: Br*****2*******

## Connecting:

```
ssh username@login2.bc2.unibas.ch

scp file.abc username@login2.bc2.unibas.ch:/scicore/home/stieltjb/rethom/.

```
## Launching
```
To launch:
sbatch <script>  [in our case is submit_slurm.sh]

To check:
squeue -u <username>

To cancel:
scancel <jobID>

More info:
https://wiki.biozentrum.unibas.ch/pages/viewpage.action?spaceKey=scicore&title=Slurm+user+guide+at+sciCORE

```

## Sending Data
```
scp -rv localDir username@login2.bc2.unibas.ch:/remotePath/.

or 

rsync -avzhe ssh <localDir> username@login2.bc2.unibas.ch:/remotePath/.
```

