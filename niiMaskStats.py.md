```
#!/usr/bin/env python3

#  apply a mask to an image
#  then take the median of non-zero values
#  
#
#  thomas.re@usb.ch
#  sep2017

import sys
import nibabel as nib
import numpy as np
import statistics


if len(sys.argv) > 2 :
  inPath= sys.argv[1]
  maskPath= sys.argv[2]
  #outPath= sys.argv[3] if len(sys.argv)>2 else ""

  img= nib.load(inPath)
  maskFile= nib.load(maskPath)
  mask3d= maskFile.get_data()
  mask1d= mask3d.flatten()

  data3d= img.get_data()
  data1d= data3d.flatten()

  # Iterate over both images and compile list of mask accepted values
  vals=[]
  for i in range(data3d.shape[0]) :
     for j in range(data3d.shape[1]) :
       for k in range(data3d.shape[2]) :
         if (mask3d[i][j][k]==0)  : data3d[i][j][k]=0
         else : vals.append(int(data3d[i][j][k]))


  print(statistics.mean(vals),statistics.median(vals),statistics.stddev(vals))
  #if (len(outPath)>0) : nib.save(img,outPath)

else :
  print("usage: ",sys.argv[0],"in.nii.gz","mask.nii.gz","out.nii.gz")
```