## Initial assay screening and identification of preliminary hits 
_**Please go to [Researchers involved](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/wiki/Researchers-involved) for a list of researchers who contributed to this work**_  
***

**2023-11-16**  
The selected compounds were screened against DENV2 Rdrp picogreen assay to determine the IC<sub>50</sub>. Unfortunately all the tested compounds showed an IC<sub>50</sub> [higher than 150 µM](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/DENV%20Rdrp%20Green%20Site%20DR.xlsx). The compounds were subsequently tested in a DENV2 and DENV4 phenotypic assays using Huh7 cells. Of these, the 9 compounds below showed [promising antiviral inhibition](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/AVIDD2152_11_15_23.xlsx) and were analyzed for [EC<sub>50</sub>](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/RdRp_11_30_23.xlsx).

Filtering the compounds through the [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator and checking them in an online [PAINs remover program](https://www.cbligand.org/PAINS/login.php) showed one compound is potentially a PAIN (RA-3301).

<p align="left">
  <img width="900" height="280" src="https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/2fa38e2b-497a-43f2-913b-c0257cd18177">
</p>   


***

**2023-12-11**  
Determining EC<sub>50</sub> in a luciferase inhibition assay showed three compounds with antiviral effect below 10 μM: RA-3272, RA-3301, and RA-3318. For each hit outlined below, 10 compounds were purchased as an initials SAR exploration. For RA-3301, that had been previously flagged as a possible PAIN, that element was removed from the structures purchased for [the expansion](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/wiki/First-expansion).

<p align="left">
  <img width="560" height="140" src="https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/916672ce-4946-47f3-a5d9-7c55acf95e43">
</p>


***

## Additional tests (_K_<sub>d</sub>, tox, antiviral replication, aggregation) 
**2024-02-22**  
Whole cell toxicity was determined to be above 10 μM, and while this does not rule out RA-3301 as a PAIN, it indicates the compound does not hit on many other targets. Further more, [WaveDelta tests](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/WaveDeltaVScompounds2.4.24.pptx) showed the three hits interact with DENV2 RdRp, despite initially not in the picogreen assay. The picogreen assay does have limitations, and it is possible these compounds are outside of these limitations. While the _K_<sub>d</sub> for the three compounds are moderate, this is encouraging for future tests. Solubility has been measured in a single-point buffer-based assay - solubility is low but validity and usefulness of this data is questionable.   


![image](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/cb23173e-29a0-4a63-8b51-54b45033ecac)


![image](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/35bdd668-03ce-45d5-be2f-f04875c9425d)




***

**2024-04-09**  
DLS data shows that aggregation is best for RA-3301, moderate for RA-3318, but poor for RA-3272 ([data 1](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/20240307_DLS_14Compounds_DLS%20SumeraPerveen.pptx), [data 2](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/20240326_AViDD_DENV_14comps_DLS%20SumeraPerveen.pptx)).  

<p align="left">
  <img width="880" height="210" src="https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/a930c9f5-e50d-4c29-ada3-530305cae19b">
</p>  



***

**2024-04-16**  
To confirm RA-3272 and RA-3301 are blocking replication of the virus, and not just luciferase expression, EC<sub>90</sub> for the two compounds was tested under these conditions which showed that RA-3272 only expressed [moderate inhibition](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/GreenSite_4_12_24_Antiviral%20replication%20Jessica%20Smith.xlsx) of viral replication, while RA-3301 showed good inhibition (2.3 μM on DENV2 and 2.4 μM on DENV4). 

![image](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/9968fa7b-0b06-4f69-9615-c1f7c1249857)



***
## Summarized data antiviral assay  
**2024-06-04**  
The initial hits RA-3272 and RA-3301 have now been tested several times in the nano-luciferase and antiviral replication assays, as well as for toxicity on the Huh7 cell line. This table summarizes the data:

![image](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/1b55333b-a2bb-4ae8-9ec9-e38a21f5f3a7)


The raw data can be found in the following files:
* [2023-11-30](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/RdRp_11_30_23.xlsx)  
* [2024-04-05](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/GreenSite_4_5_24_EC50%20from%20JessicaSmith.xlsx)  
* [2024-05-09](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/Greensite_5_9_24_JessicaSmith_retestingE1.xlsx)  
* [2024-05-23](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/blob/main/Virtual%20screen%20GS%20raw%20data/GreenSite_5_23_24_IC90TOc_Jessica%20Smith.xlsx)  



***
## Solubility issues
Coming soon!


