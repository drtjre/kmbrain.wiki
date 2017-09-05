## Download CB Atlas

Atlas is in MNI space

[http://www.diedrichsenlab.org/imaging/propatlas.htm](http://www.diedrichsenlab.org/imaging/propatlas.htm)
```
 ls Cerebellum-MNIfnirt-*
Cerebellum-MNIfnirt-maxprob-thr25.nii  Cerebellum-MNIfnirt-prob.nii
```

## Flirt superimpose Original brain data to MNI Space

```
flirt -in brainOrig.nii.gz -ref /usr/share/fsl/5.0/data/standard/MNI152_T1_1mm_brain.nii.gz  -omat brainToMNI.mat -out brainInMNI.nii.gz 

```
## Use Resulting Matrix inverted to Move CB Atlas (in MNI Space) to Brain Space

```
convert_xfm -omat MNItoBrain.mat -inverse brainToMNI.mat

fsl5.0-flirt -in Cerebellum-MNIfnirt-maxprob-thr25.nii -ref brainOrig.nii.gz -applyxfm -init MNItoBrain.mat -out cbAtlasInBrainSpace.nii.gz -interp nearestneighbour

```