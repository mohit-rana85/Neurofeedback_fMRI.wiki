Welcome to the Neurofeedback_fMRI wiki!

To deploy the Matlab code:

We need deploytool and Matlab 2014a version. 
 
Steps to deploy the code:
1, On the command line, type deploytool and choose "application compiler"
2. Select "bci_gui.m" as the main file (on the top left corner) in the new wizard open after the first step.  
3. Press the setting icon on the right top corner of the wizard. Please enter the following string in the edit box below the heading "Additional parameters to MCC"
String : 

-C -I  D:\Project_data\Neurofeedback_fMRI\SPM\@cfg_item\private -I D:\Project_data\Neurofeedback_fMRI\SPM\@cfg_item -I  D:\Project_data\Neurofeedback_fMRI\SPM\@file_array\private -I  D:\Project_data\Neurofeedback_fMRI\SPM\@nifti\private -I  D:\Project_data\Neurofeedback_fMRI\SPM\@file_array -I  D:\Project_data\Neurofeedback_fMRI\SPM\@nifti -I D:\Project_data\Neurofeedback_fMRI\SPM\@cfg_intree


The path to the folder (D:\Project_data\Neurofeedback_fMRI) will be modified according to the path where the repository is checked out. 

4. Add all the *.m files in the root folder. In addition, select the SPM folder. The user should make sure that two .mat files are selected, namely, spm_dicom_dict.mat and 1_seg8.mat.

5. Press the Package icon in the right top corner next to the setting icon. 




The license version of the code. The date could be modified by updating the code at line 60 of "bci_gui.m".

numdays=daysact(datestr(now,'mm/dd/yy'),**'12/31/2019'**);
