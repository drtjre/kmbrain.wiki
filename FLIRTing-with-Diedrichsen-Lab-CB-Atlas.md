### Download CB Atlas

Atlas is in MNI space

[http://www.diedrichsenlab.org/imaging/propatlas.htm](http://www.diedrichsenlab.org/imaging/propatlas.htm)
```
 ls Cerebellum-MNIfnirt-*
Cerebellum-MNIfnirt-maxprob-thr25.nii  Cerebellum-MNIfnirt-prob.nii
```
### Prepare Brain Data Set 
For treating a set of brain data, convert DCM to NIFTY. 

```
Example:
dcm2nii -i Y -d N -e N -o /TJ8/gdbrainNii /TJ8/gdbrain/brainOrig001
creates: brainOrig001.nii.gz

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
### Conclusion
We now have a version of the CB Atlas in the same space as the Brain001's original dataset.  We can use specific labels in this transformed CB Atlas to mask Brain001 and determine the signal intensity of specific CB Anatomic structures including the Dentate Nucleus using simple image operations.
