```
#!/bin/bash

# The T1w 3D data should already be in (gzipped) nifti format (*.nii.gz)
#  
# Tools need to be installed: bet, fast, first, 3dcalc
# the first three are part of "fsl", the last is part of "afni"
# fsl and afni can be installed by the NeuroDebian repository http://neuro.debian.net/ 
#
# using first, it might be that one has to install "fsl-first-data" additionally 
# I'm not sure if "fsl-first-data" is part of "fsl-5.0-complete"

homedir=`pwd`
basedir=/media/tomjre/TJRE8T/scicore/cue1/

sharepath=/media/tomjre/TJRE8T/scicore/



list=`ls ${basedir}/*.nii.gz` # our T1w data


cd ${basedir}
for i in $list; do

	name=`echo $i | sed s/\.nii\.gz$//`	

	now=`date`;echo "$now Processing:" $name


	# Supratentorial
	echo "BET";date
	fsl5.0-bet ${name}.nii.gz ${name}_brain  -B -f 0.3 
	echo "fast";date
	fsl5.0-fast -g ${name}_brain.nii.gz
	echo "runfirstall";date
	fsl5.0-run_first_all -b -s "L_Thal,R_Thal,L_Caud,R_Caud,L_Puta,R_Puta,L_Pall,R_Pall,L_Hipp,R_Hipp,L_Amyg,R_Amyg,L_Accu,R_Accu,BrStem" -i ${name}_brain -o ${name}_brain


        # debug by adding specific file: name=U2122825_B000
	now=`date`;echo "SUBTENTORIAL $now............................"
	# Subtentorial
	# FLIRT
	now=`date`;echo "FLIRT $now"
   	flirt  -in ${name}_brain.nii.gz  -ref ${sharepath}/MNI152_T1_1mm_brain.nii.gz  -omat ${name}_braintoMNI.mat 
   	convert_xfm -inverse ${name}_braintoMNI.mat -omat ${name}_MNItoBrain.mat
        flirt -v -in ${sharepath}/Cerebellum-MNIfnirt-maxprob-thr25.nii -ref  ${name}_brain.nii.gz -applyxfm -init  ${name}_MNItoBrain.mat -out ${name}_cbAtlasInBrainSpace.nii.gz -interp nearestneighbour
	# FNIRT
	echo "FNIRT";date
        fsl5.0-fnirt -v --in=${name}_brain.nii.gz --aff=${name}_braintoMNI.mat --cout=${name}_brainWarpMNI --config=${sharepath}/T1_2_MNI152_2mm.cnf
        invwarp -v --ref=${name}_brain.nii.gz --warp=${name}_brainWarpMNI.nii.gz --out=${name}_MNIwarpBrain.nii.gz  

        applywarp --interp=nn --ref=${name}_brain.nii.gz --in=${sharepath}/Cerebellum-MNIfnirt-maxprob-thr25_DENTATE.nii.gz --warp=${name}_MNIwarpBrain.nii.gz --out=${name}_DentateMask.nii.gz
	# Determine Mean Dentate
   	fslmeants -i ${name}_brain.nii.gz -m ${name}_DentateMask.nii.gz > ${name}_DentateMean.txt
	# Determine Normalization Factors
   	fslmeants -i ${name}_brain.nii.gz -m ${name}_brain_seg_0.nii.gz > ${name}_CSFmean.txt
	3dcalc  -expr 'iszero(b)*equals(a,16)' -a  ${name}_brain_all_fast_firstseg.nii.gz   -b ${name}_brain_seg_0.nii.gz -prefix ${name}_brstem.nii.gz
	fslmeants -i ${name}_brain.nii.gz -m ${name}_brstem.nii.gz > ${name}_BrStemMean.txt
	now=`date`;echo "-------done ----------SUBTENTORIAL $now............................"


	
	# 3dcalc is part of "AFNI". One can use fslmaths instead, but 3dcalc is more handy

	3dcalc  -expr 'iszero(b)*(equals(a,10)+equals(a,49))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz  -prefix ${name}_thalamus.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,11)+equals(a,50))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       	 	-b ${name}_brain_seg_0.nii.gz  -prefix ${name}_caudatus.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,12)+equals(a,51))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       	 	-b ${name}_brain_seg_0.nii.gz -prefix ${name}_putamen.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,13)+equals(a,52))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_pallidum.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,17)+equals(a,53))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_hippocampus.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,18)+equals(a,54))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_amygdala.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,26)+equals(a,58))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_accumbens.nii.gz

#!/bin/bash

# The T1w 3D data should already be in (gzipped) nifti format (*.nii.gz)
#  
# Tools need to be installed: bet, fast, first, 3dcalc
# the first three are part of "fsl", the last is part of "afni"
# fsl and afni can be installed by the NeuroDebian repository http://neuro.debian.net/ 
#
# using first, it might be that one has to install "fsl-first-data" additionally 
# I'm not sure if "fsl-first-data" is part of "fsl-5.0-complete"

homedir=`pwd`
basedir=/media/tomjre/TJRE8T/scicore/cue1/

sharepath=/media/tomjre/TJRE8T/scicore/



list=`ls ${basedir}/*.nii.gz` # our T1w data


cd ${basedir}
for i in $list; do

	name=`echo $i | sed s/\.nii\.gz$//`	

	now=`date`;echo "$now Processing:" $name


	# Supratentorial
	echo "BET";date
	fsl5.0-bet ${name}.nii.gz ${name}_brain  -B -f 0.3 
	echo "fast";date
	fsl5.0-fast -g ${name}_brain.nii.gz
	echo "runfirstall";date
	fsl5.0-run_first_all -b -s "L_Thal,R_Thal,L_Caud,R_Caud,L_Puta,R_Puta,L_Pall,R_Pall,L_Hipp,R_Hipp,L_Amyg,R_Amyg,L_Accu,R_Accu,BrStem" -i ${name}_brain -o ${name}_brain


        # debug by adding specific file: name=U2122825_B000
	now=`date`;echo "SUBTENTORIAL $now............................"
	# Subtentorial
	# FLIRT
	now=`date`;echo "FLIRT $now"
   	flirt  -in ${name}_brain.nii.gz  -ref ${sharepath}/MNI152_T1_1mm_brain.nii.gz  -omat ${name}_braintoMNI.mat 
   	convert_xfm -inverse ${name}_braintoMNI.mat -omat ${name}_MNItoBrain.mat
        flirt -v -in ${sharepath}/Cerebellum-MNIfnirt-maxprob-thr25.nii -ref  ${name}_brain.nii.gz -applyxfm -init  ${name}_MNItoBrain.mat -out ${name}_cbAtlasInBrainSpace.nii.gz -interp nearestneighbour
	# FNIRT
	echo "FNIRT";date
        fsl5.0-fnirt -v --in=${name}_brain.nii.gz --aff=${name}_braintoMNI.mat --cout=${name}_brainWarpMNI --config=${sharepath}/T1_2_MNI152_2mm.cnf
        invwarp -v --ref=${name}_brain.nii.gz --warp=${name}_brainWarpMNI.nii.gz --out=${name}_MNIwarpBrain.nii.gz  

        applywarp --interp=nn --ref=${name}_brain.nii.gz --in=${sharepath}/Cerebellum-MNIfnirt-maxprob-thr25_DENTATE.nii.gz --warp=${name}_MNIwarpBrain.nii.gz --out=${name}_DentateMask.nii.gz
	# Determine Mean Dentate
   	fslmeants -i ${name}_brain.nii.gz -m ${name}_DentateMask.nii.gz > ${name}_DentateMean.txt
	# Determine Normalization Factors
   	fslmeants -i ${name}_brain.nii.gz -m ${name}_brain_seg_0.nii.gz > ${name}_CSFmean.txt
	3dcalc  -expr 'iszero(b)*equals(a,16)' -a  ${name}_brain_all_fast_firstseg.nii.gz   -b ${name}_brain_seg_0.nii.gz -prefix ${name}_brstem.nii.gz
	fslmeants -i ${name}_brain.nii.gz -m ${name}_brstem.nii.gz > ${name}_BrStemMean.txt
	now=`date`;echo "-------done ----------SUBTENTORIAL $now............................"


	
	# 3dcalc is part of "AFNI". One can use fslmaths instead, but 3dcalc is more handy

	3dcalc  -expr 'iszero(b)*(equals(a,10)+equals(a,49))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz  -prefix ${name}_thalamus.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,11)+equals(a,50))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       	 	-b ${name}_brain_seg_0.nii.gz  -prefix ${name}_caudatus.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,12)+equals(a,51))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       	 	-b ${name}_brain_seg_0.nii.gz -prefix ${name}_putamen.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,13)+equals(a,52))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_pallidum.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,17)+equals(a,53))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_hippocampus.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,18)+equals(a,54))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_amygdala.nii.gz

	3dcalc  -expr 'iszero(b)*(equals(a,26)+equals(a,58))' -a  ${name}_brain_all_fast_firstseg.nii.gz  \
       		 -b ${name}_brain_seg_0.nii.gz -prefix ${name}_accumbens.nii.gz



	# A mask of all basal ganglia  (Cau+Put+Pal+Acc) 

	3dcalc  -expr 'step(a+b+c+d)' -a ${name}_caudatus.nii.gz -b  ${name}_putamen.nii.gz -c ${name}_pallidum.nii.gz \
       		 -d ${name}_accumbens.nii.gz -prefix ${name}_BG.nii.gz

	# cortex mask: *_brain_seg_1 is GM (including some parts of the basal ganglia and thalamus) 

	3dcalc  -expr 'a*iszero(b)*iszero(c)' -a ${name}_brain_seg_1.nii.gz \
        	-b ${name}_BG.nii.gz -c ${name}_thalamus.nii.gz -prefix ${name}_Cort.nii.gz

	# WM mask - some parts of the basal ganglia and thalamus are falsely classified as WM by "fast" 

	3dcalc  -expr 'a*iszero(b)*iszero(c)' -a ${name}_brain_seg_2.nii.gz \
        	-b ${name}_BG.nii.gz -c ${name}_thalamus.nii.gz -prefix ${name}_WM.nii.gz


	now=`date`
	echo " "
	echo "Finished Segmentation at $now"
	echo " "
done




	# A mask of all basal ganglia  (Cau+Put+Pal+Acc) 

	3dcalc  -expr 'step(a+b+c+d)' -a ${name}_caudatus.nii.gz -b  ${name}_putamen.nii.gz -c ${name}_pallidum.nii.gz \
       		 -d ${name}_accumbens.nii.gz -prefix ${name}_BG.nii.gz

	# cortex mask: *_brain_seg_1 is GM (including some parts of the basal ganglia and thalamus) 

	3dcalc  -expr 'a*iszero(b)*iszero(c)' -a ${name}_brain_seg_1.nii.gz \
        	-b ${name}_BG.nii.gz -c ${name}_thalamus.nii.gz -prefix ${name}_Cort.nii.gz

	# WM mask - some parts of the basal ganglia and thalamus are falsely classified as WM by "fast" 

	3dcalc  -expr 'a*iszero(b)*iszero(c)' -a ${name}_brain_seg_2.nii.gz \
        	-b ${name}_BG.nii.gz -c ${name}_thalamus.nii.gz -prefix ${name}_WM.nii.gz


	now=`date`
	echo " "
	echo "Finished Segmentation at $now"
	echo " "
done



```