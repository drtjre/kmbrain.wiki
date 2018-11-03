```

#!/usr/bin/env python3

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
  brainData= img.get_data()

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
  for i in range(brain.shape[0]) :
     for j in range(brain.shape[1]) :
       for k in range(brain.shape[2]) :
         csfM= csfMask[i][j][k]
         bstemM= bstemMask[i][j][k]
         if (bstemM==0 || csfM>0)  : brainData[i][j][k]=0  # vox NOT in bstem or IN csf - so squench
         else : vals.append(int(brainData[i][j][k]))       # vox IN bstem not in CSF space - so keep

  # output statistics to stdout
  print(statistics.mean(vals),statistics.median(vals),statistics.stddev(vals))

  # output modified brain data - only that in position of bstem minus csf
  if (len(outPath)>0) : nib.save(brainImg,outPath)



```