```
#!/usr/bin/env python

#  ad-hoc script to correct BrStem:
#    1. eliminates CSF spaces from BrStem
#    2. calculates Stats (mean, median, sd) over remaining voxs
#    - requires original brain data (normalized or not) 
#      plus a BrStemMask and CSVmask.
#
#  admittedly inefficient - should be rewritten without for loops.
#
#  drTJRE.com
#  nov2018

import sys
import nibabel as nib
import numpy as np
import statistics


if len(sys.argv) < 4 :
  print("usage: ",sys.argv[0],"brain.nii.gz","BrainStemMask.nii.gz","CSFmask.nii.gz", "{out.nii.gz}")
  print("\t-brain.nii.gz= original or 'normalized' 3d dataset")
  print("\t-BrainStemMask.nii.gz= mask of BrainStem (dah) voxs=[0|1]")
  print("\t-BrainStemMask.nii.gz= mask of CSF (dah) voxs=[0|1]")
  print("\t-optional: out.nii.gz= brainstem minus CSF as an image (voxs greyscale)")

else :
  # Load Image File
  brainPath= sys.argv[1]
  brainImg= nib.load(brainPath)
  brainData= brainImg.get_data()

  # Load BStem Mask File (vox=[0][1])
  bstemMaskPath= sys.argv[2]
  bstemMaskImg= nib.load(bstemMaskPath)
  bstemMaskData= bstemMaskImg.get_data()

  # Load CSF Mask File (vox=[0][1])
  csfMaskPath= sys.argv[3]
  csfMaskImg= nib.load(csfMaskPath)
  csfMaskData= csfMaskImg.get_data()

  # Prepare output - masked brainStem without CSF spaces - if requested
  outPath= sys.argv[4] if len(sys.argv)>4 else ""

  # Iterate over both images and compile list of mask accepted values
  vals=[]
  for i in range(brainImg.shape[0]) :
     for j in range(brainImg.shape[1]) :
       for k in range(brainImg.shape[2]) :
         csfM= csfMaskData[i][j][k]
         bstemM= bstemMaskData[i][j][k]
         if (bstemM==0 or csfM>0)  : brainData[i][j][k]=0  # vox NOT in bstem or IN csf - so squench
         else : vals.append(int(brainData[i][j][k]))       # vox IN bstem not in CSF space - so keep

  # output statistics to stdout
  print(statistics.mean(vals),statistics.median(vals),statistics.stdev(vals))

  # output modified brain data - only that in position of bstem minus csf
  if (len(outPath)>0) : nib.save(brainImg,outPath)

```

Example of usage:

```
cd ....rethomas/kmbrain/data

python niiBStemLessCSFstats.py ./brain/U2051768_B001_D_brain.nii.gz  ./masks/U2051768_B001_D_brstem.nii.gz ./masks/U2051768_B001_D_CSF.nii.gz > ./qnt/U2051768_B001_D_BrStemLessCSF.mms.csv

python niiBStemLessCSFstats.py ./brain/U2051768_B001_D_brain.norm.nii.gz  ./masks/U2051768_B001_D_brstem.nii.gz ./masks/U2051768_B001_D_CSF.nii.gz > ./qnt/U2051768_B001_D_BrStemLessCSF.norm.mms.csv


```