## Converting Dicom to Nifty ##

Install NeuroDebian packages

```
dcm2nii -i Y -d N -e N path

```

```
 find /path/to/data/ -type d -mindepth 1 -maxdepth 1 -exec dcm2nii -i Y -d N -e N {} \

```