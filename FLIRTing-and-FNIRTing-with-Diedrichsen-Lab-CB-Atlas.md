### Download CB Atlas

Atlas is in MNI space

[http://www.diedrichsenlab.org/imaging/propatlas.htm](http://www.diedrichsenlab.org/imaging/propatlas.htm)
```
 ls Cerebellum-MNIfnirt-*
Cerebellum-MNIfnirt-maxprob-thr25.nii  Cerebellum-MNIfnirt-prob.nii
```

### Extract Dentate Nucleus subset of Atlas
Set all voxels in atlas to zero unless labelled as Dentate (values 29 | 30).
```
3dcalc -a Cerebellum-MNIfnirt-maxprob-thr25.nii  -expr '(equals(a,29)+equals(a,30))' -prefix dentate_mask
```


### Prepare Brain Data Set 
For treating a set of brain data, convert DCM to NIFTY and bet (remove skull).

```
Example:
dcm2nii -i Y -d N -e N -o /TJ8/gdbrainNii /TJ8/gdbrain/brainOrig001
after some renaming creates: brainOrig001.nii.gz

fsl5.0-bet brainOrig001.nii.gz brainOrig001_brain  -B -f 0.3

```
### FLIRT Transpose Original Brain Data (brainOrig001) to MNI Space and Determine Transpose Matrix

```
flirt -in brainOrig001.nii.gz -ref /usr/share/fsl/5.0/data/standard/MNI152_T1_1mm_brain.nii.gz  -omat brain001toMNI.mat -out brain001inMNI.nii.gz 

```
### Determine inverse Matrix for Transposing MNI Space to Specific brainOrig Space

```
convert_xfm -inverse brain001toMNI.mat -omat MNItoBrain001.mat 
```

### Use inverse Matrix to Transpose CB Atlas from MNI to brainOrig Space
```
flirt -in Cerebellum-MNIfnirt-maxprob-thr25.nii -ref brainOrig001.nii.gz -applyxfm -init MNItoBrain001.mat -out cbAtlasInBrain001Space.nii.gz -interp nearestneighbour

```

## FNIRT 

Continue based on FLIRT result to add in a warping with FNIRT

### Determine Warping Transform
```
fsl5.0-fnirt -v --in=brainOriginal.nii.gz --aff=brainToMNI.mat --cout=brainWarpMNI --config=/usr/share/fsl/5.0/etc/flirtsch/T1_2_MNI152_2mm.cnf

applywarp --ref=/usr/share/fsl/5.0/data/standard/MNI152_T1_2mm.nii.gz --in=brainOriginal.nii.gz --warp=brainWarpTranform.nii.gz --out=brainWarped.nii.gz

```

### Determine Inverse Transform

```
invwarp -v --ref=brainOriginal.nii.gz --warp=brainWarpMNI.nii.gz --out=MNIwarpBrain.nii.gz

```
### Apply Inverse Transform to Dentate Atlas 

```
applywarp --interp=nn --ref=brainOriginal.nii.gz --in=dentate_mask.nii.gz --warp=MNIwarpToBrain.nii.gz --out=dentateMaskForBrain001
```

### Conclusion
We now have a version of the CB Atlas in the same space as the Brain001's original dataset.  We can use specific labels in this transformed CB Atlas to mask Brain001 and determine the signal intensity of specific CB Anatomic structures including the Dentate Nucleus using simple image operations.

### Next steps (tomorrow):
- Set inverse-warping to use 'nearest-neighbor' to eliminate intermediate mask values.
- Isolate Dentate Nucleus in CB Atlas as a 1-0 mask.
- Multiply specific original brain data by 1-0 dentate mask to obtain image of only dentate of specific brain.
