## Welcome to the CEDAR-to-NCBI_Human Data Submission Pipeline

### Introduction 

The CEDAR-to-NCBI_Human data submission pipeline helps investigators and curators to edit and validate ontology-controlled metadata, and it provides a seamless interface to transmit SRA datasets to the NCBI SRA and BioSample repositories from the CEDAR Workbench following the [BioSample Human package v1.0](https://www.ncbi.nlm.nih.gov/biosample/docs/packages/Human.1.0/).

The template and template elements used by this pipeline are publicly available in the following CEDAR folder: [All/Shared/Shared by CEDAR/CEDAR-to-NCBI Pipeline](https://cedar.metadatacenter.org/dashboard?folderId=https:%2F%2Frepo.metadatacenter.org%2Ffolders%2F5b604291-690e-46a4-a154-f295d06f656b).

### Do you have a CEDAR login? 

To use this pipeline, you will need an account on the CEDAR Workbench. If you do not have one, you can [create one](https://auth.metadatacenter.org/auth/realms/CEDAR/login-actions/registration?client_id=cedar-angular-app).

### Submission Steps

1. Click on this link: [CEDAR-to-NCBI_Human Pipeline](https://cedar.metadatacenter.org/instances/create/https://repo.metadatacenter.org/templates/dc3fa214-88f4-49dd-b56b-f4552b2d3474?folderId=https:%2F%2Frepo.metadatacenter.org%2Ffolders%2F5b604291-690e-46a4-a154-f295d06f656b). If you aren't already logged in, this will take you to the CEDAR login panel.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/login.png" alt="CEDAR Login Panel" width="800"/></div>

2. Log in to the CEDAR system if necessary. If you are a new user, you will have to create an account. (See above for instructions to get a new account.)

3. After logging in into the system, you will see the 'CEDAR-NCBI Human Tissue' template. Fill out the template fields with your metadata. Fields with an asterisk (*) are mandatory. Your submission will fail if any mandatory fields are not completed. If information is unavailable for any mandatory field, please enter ‘not collected’, ‘not applicable’ or ‘missing’ as appropriate.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/metadata-1.png" alt="" width="800px"/></div>

4. Once your metadata is complete, click on the 'Save' button to save your metadata into your workspace.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/metadata-2.png" alt="" width="800px"/></div>

5. You will see a message in a green box confirming that your metadata have been successfully saved, as well as a message in a yellow box letting you know that your metadata have been saved to your personal workspace.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/metadata-3.png" alt="" width="800px"/></div>

6. Go to your personal workspace by clicking on the left arrow (top left corner) and then on the 'Workspace' link, or by just clicking on: [https://cedar.metadatacenter.org](https://cedar.metadatacenter.org).

7. Once in your workspace, you will see a metadata file called 'CEDAR-NCBI Human Tissue metadata'. That file contains the metadata that you have just created and that you want to submit to the NCBI. Click on the three vertical dots on the top-right corner of the file icon to see the available file options.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/workspace-1.png" alt="" width="800"/></div>

8. Click on the 'Submit' option to open the submission dialog.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/workspace-2.png" alt="" width="800"/></div>

9. The 'NCBI (Human Tissue)' option will be automatically selected. Click on 'Next' to go to the next step.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/submit-1.png" alt="" width="500px"/></div>

10. Click on the 'Select Files' button to upload the data files. Note that the names of the selected files must match the names in the metadata file. Otherwise, you will receive an error message when trying to start the submission.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/submit-2.png" alt="" width="500"/></div>

11. Click on the 'Submit' button to start the submission. If there are not validation errors, the selected data files and the corresponding metadata will be uploaded to the NCBI servers.

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/submit-3.png" alt="" width="500"/></div>

12. Note that the submission may take several hours or even days to be processed by the NCBI. Meanwhile, you will receive status messages about your submission in your workspace (messages icon).

<div align=center><img src="https://github.com/metadatacenter/pipelines/blob/master/images/cedar-to-ncbi/workspace-3.png" alt="" width="800"/></div>

### Citing the CEDAR-to-NCBI SRA Pipeline

To be Updated

### Support or Contact

Having trouble with NCBI submission process through our pipeline? Please email to [Marcos Martínez-Romero](mailto:marcosmr@stanford.edu) or to [Syed Ahmad Chan Bukhari](mailto:ahmad.chan@yale.edu) and we’ll help you sort it out.