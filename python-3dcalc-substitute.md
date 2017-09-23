```
import sys
import nibabel as nib
import cv2
import numpy as np
fin= sys.argv[1]
fout= sys.argv[2]
img= nib.load(fin)
data= img.get_data()
for i in range(data.shape[0]) :
   for j in range(data.shape[1]) :
     for k in range(data.shape[2]) :
       if (data[i][j][k])==53 : data[i][j][k]= 1
       else : data[i][j][k]= 0
nib.save(img, fout)


```