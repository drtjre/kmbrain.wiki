## Converting Dicom to Nifty ##

In order to use FSL applications, data must be in nifty format.  To convert dicom to nifty, install [http://neuro.debian.net/](http://neuro.debian.net/) then use the following command on all series to convert.


```
dcm2nii -i Y -d N -e N path

```
For a complete tree of dicom series:
```
 find /path/to/data/ -type d -mindepth 1 -maxdepth 1 -exec dcm2nii -i Y -d N -e N {} \

```
Write a script to then rename results to represent PatientID_AccessionNumber_SeriesNumber.nii.gz
This will depend on how the series were downloaded.
