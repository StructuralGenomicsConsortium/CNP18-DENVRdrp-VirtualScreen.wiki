_**Please go to [Researchers involved](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/wiki/Researchers-involved) for a list of researchers who contributed to this work**_  
***

## Expansion guided by Green Site
**2024-04-17**  
Following our identification of RA-3301 and it's analogue RA-20636 as the best compounds to pursue, we returned to the original 1000 compound selection to see if any of the core features of RA-3301 and RA-20636 were in the data set. Search for the pyridine-nitrile motife using DataWarrior showed 14 compounds with the motif in the data set:

![image](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/7054ce84-44aa-4ddc-b836-9c36712d9d7c)  




**2024-04-31**  
A new docking round against the Emanine REAL library was performed, focusing on compounds that have the RA-3301 head group or the RA-20636 head group. We focused on compounds that we predict might have a better solubility than RA-3301. This expansion resulted in 25 proposed compounds, of which Enamine could synthesize 21 that were ordered:


![image](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/assets/135242493/880e8a88-0a81-41d5-8567-2120884f60ed)  



***
**2024-05-29**  
Enamine synthesis completed, compounds on their way to UCL. Updates will be posted in this [issue](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/issues/5)  

Please review this [page](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/wiki/Synthetic-work-for-initial-SAR) for a review of synthesis in house that was part of the Second expansion

***
## Compounds tested as part of the second expansion  

**2024-08-08**
A total of 31 compounds made the second expansion, including the original hit and the analogue from the first expansion: RA-3301 and RA-20636. The compounds were tested for antiviral activity and the results are summarized in the figures below.  

### RA-3301 Initial SAR
* The original hit was resynthesized and retained activity as with previous batches.  
* Removing the trifluoro-motif (RA-188635) retained activity on DENV2 but lost activity on DENV4 - this might indicate that there are differences in the binding pocket and that for DENV4 this group forms a crucial interaction.  
* Removing both trifluoro and the nitrile moiety, but notably keeping the structure that has been flagged as a PAIN, retains activity on both DENV2 and DENV4 - a lot of the activity is likely from the PAIN element, in accordance with the high cytotoxicity seen for RA-3301.  
* This PAIN observation is strengthened by RA-188646 and RA-188643, that both remove the PAIN and loose significant activity.  
* Comparing RA-188635 and RA-188634, where a benzene ring as been removed, shows significant loss of activity on DENV2 (3.9 μM c.f. >10 μM) - it's possible that this ring from an interaction that is vital to binding the pocket effectively.  
* The nitrile seems to also form a significant interaction as RA-188642 shows no activity, while RA-188635 retains activity of DENV2. 
  
* We are encouraged by the retained DENV2 activity of RA-188584 - this carries no PAIN motif and could be a starting point for future work. This was also the only Enamine compound with predicted improved solubility that showed activity <5 μM.   
* Some of these changes generate compounds that are small (fragemnt-like), and this might also contribute to changes in antiviral activity. 


_Toxicity tests are pending due to delivery delays to the testing site - these tests will confirm if the cytotoxicity is still present for RA-188637 and lost for RA-188646 and RA-188643_.

_Additionally, protein interaction studies (picogreen assay) and aggregation tests are ongoing._    

After initially expecting to have some room to move regarding the bottom part of RA-3301 - these results show that we have much less space to move then predicted ([RA-20641 could be covalent](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/wiki/First-expansion#is-ra-20641-covalent)). This will be reflected in the third expansion that will aim to confirm if there is a way around the PAIN motif or not.  

![image](https://github.com/user-attachments/assets/6cc2c9c8-1d07-4f00-8416-337338fd914c)  

### RA-20636 Initial SAR
* Due to expensive starting materials, the original hit has not yet been synthesized.  

* Two analogues of RA-20636 (RA-189025 and RA-188638) showed similar activity as the parent compound.  

* Notably, RA-20636 does not contain the same PAIN motif as RA-3301, and adding that motif to the head group of RA-20636 made the compound inactive.   

* Adding an amide bond to replace the amine bond of RA-20636, was highly unfavored (RA-188587).   

* Replacing the indane-group of RA-20636 with pyrrolidine (RA-188641) or tetrahydropyran (RA-188571) also resulted in loss of activity.   

* Some activity loss was also observed with RA-188580, where the trifluoro motif was exchanged for a chloro.  


_There seems to be a limited moves forward with this molecule, notably RA-20636 shows aggregation which might result in a false positive response._  

_Aggregation and toxicity studies will be important to determine the feasibility of moving forward with this hit; EC<sub>90</sub> has been >5 μM and in addition the the aggregation issues, the therapeutic window is <5 when comparing CC<sub>50</sub> and EC<sub>90</sub>._  

![image](https://github.com/user-attachments/assets/3afc76a0-c240-4bb0-b8f7-0d2c6822d560)



***
## Additional data Second Expansion  

**2024-12-20**  

A selection of compounds have been evaluated by Analiza for kinetic solubility:

* Two of the compounds designed to improve solubility either through reduced predicted cLogP (RA-188576) or moving away from the flat rings of RA-3301 (RA-188584). Both these compounds showed an improved solubility in the assay.  
* Four of the compounds show poor solubility, as expected given the lipophilicity of the compound (RA-188637, RA-188642, RA-188646, and RA-189025).   
* Surprisingly, RA-188643 showed moderate solubility despite its lipophilic structure. 

![image](https://github.com/user-attachments/assets/2e5f73b4-661d-45d9-a588-351188175f11)  


* **Compounds RA-188584, RA-188635, RA-188637, RA-188643, and RA-189025 have also been tested further in the gelbased assay to determine their inhibitory effect on DENV2 RdRp. Unfortunately, all compounds failed to inhibit RNA production by the DENV2 RdRp.**  

* **In addition to this, crystal soaking has been attempted with RA-188584 to DENV2 RdRp but showed no results, possibly due to the less than ideal solubility.**

