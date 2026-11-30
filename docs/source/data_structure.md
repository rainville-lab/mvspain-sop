# Data structure

repère pour savoir où sont les données


## Phenotypes


## Raw data

Raw data in BIDS format across all experimental sessions are organized in the same folder following the BIDS specification.

    ├── .datalad
    ├── code
    ├── sourcedata
    ├── phenotype    <- questionnaire data
    │    ├── tool-demographics_phenotype.json
    │    ├── tool-demographics_phenotype.tsv    <- Age, socioeconomical status
    │    ├── tool-GRIS_phenotype.json
    │    ├── tool-GRIS_phenotype.tsv            <- Sex and Gender
    │    ├── tool-VSABTH_phenotype.json
    │    ├── tool-VSABTH_phenotype.tsv          <- Attitude and beliefs toward hypnosis
    │    ├── tool-PSIQ_phenotype.json
    │    ├── tool-PSIQ_phenotype.tsv            <- Mental imagery
    │    ├── tool-SOARS_phenotype.json
    │    ├── tool-SOARS_phenotype.tsv           <- Agentivity (Polito)    
    │    ├── tool-HGSHSA_phenotype.json
    │    ├── tool-HGSHSA_phenotype.tsv          <- Hypnotic suggestibility
    │    ├── tool-iMEL_phenotype.json
    │    ├── tool-iMEL_phenotype.tsv            <- Linguistic ability
    │    ├── tool-PCI_phenotype.json
    │    └── tool-PCI_phenotype.tsv             <- Phenomenology
    │
    ├── sub-*         <- subject-level folder
    │    ├── ses-fmri           <- fmri session
    │    │      ├── anat        
    │    │      │    ├── sub-*_ses-fmri_T1w.nii.gz
    │    │      │    ├── sub-*_ses-fmri_from-T1w_to-MNI152NLin6Asym_xfm.mat
    │    │      │    └── sub-*_ses-fmri_space-T1w_desc-deface_mask.nii.gz   
    │    │      ├── func        
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_events.tsv
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_echo-1_bold.nii.gz
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_echo-1_sbref.nii.gz
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_echo-2_bold.nii.gz
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_echo-2_sbref.nii.gz
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_echo-3_bold.nii.gz
    │    │      │    ├── sub-*_ses-fmri_task-pain_run-*_echo-3_sbref.nii.gz
    │    │      │    └── sub-*_ses-fmri_task-pain_run-*_physio.tsv.gz  
    │    │      └── sub-*_ses-fmri_scans.tsv
    │    └── ses-eeg           <- eeg session
    │           ├── eeg   
    │           │    ├── sub-*_ses-eeg_task-pain_run-*_events.tsv
    │           │    ├── sub-*_ses-eeg_task-pain_run-*_eeg.edf
    │           │    ├── sub-*_ses-eeg_task-pain_run-*_channels.tsv
    │           │    ├── sub-*_ses-eeg_task-pain_run-*_electrodes.tsv
    │           │    ├── sub-*_ses-eeg_task-pain_run-*_coordsystem.json
    │           │    └── sub-*_ses-eeg_task-pain_run-*_physio.tsv.gz
    │           └── sub-*_ses-eeg_scans.tsv         
    │
    ├── README
    ├── dataset_description.json
    ├── participants.tsv
    ├── scans.json
    ├── task-pain_bold.json
    ├── task-pain_stim.json
    └── task-pain_stim.tsv.gz
 
> :bulb: Note
> Organization of phenotype data is following [BEP-036](https://bids.neuroimaging.io/extensions/beps/bep_036.html)



**Example** of the content of a metadata file associated with a phenotypic file (e.g, `tool-GRIS_phenotype.json`):
```
{
    "IndexColumns": [
        "participant_id",
        "session_id",
        ""
    ],
    "participant_id": {
        "Description": "Participant identifier"
    },
    "session_id": {
        "Description": "Session identifier",
        "Levels": {
            "ses-pheno": "Phenotype-only session",
            "ses-fMRI": "MRI-only session",
            "ses-EEG": "EEG-only session"
        }
    },
    "acq_time": {
        "Description": "When the data acquisition started"
    },
    "SG01": {
        "Description": "Laquelle des options suivantes décrit le mieux votre identité de genre actuellement?"
        "Levels": {
            "A": "Homme (Male)",
            "B": "Femme (Female)",
            "C": "Identité autochtone ou culturellement spécifique (p. ex. bispirituel·le ou personne-aux-deux-esprits) (Indigenous or other cultural gender identity (e.g., two-spirit) )"
            "D": "Je préfère utiliser un autre terme (p. ex., genre fluide, non-binaire) Veuillez préciser (I prefer to use another term (e.g., genderfluid, nonbinary)) Please specify"
        }            <- To confirm how to deal with more open questions
    },
    ...
    "SG11": {
        "Description": "À quel point pensez-vous apparaître aux yeux des autres comme féminin·e?",
        "Levels": {
            "1": "Pas du tout (Not at all)",
            "2": "Très peu (Very little)",
            "3": "Moyennement (Fairly)",
            "4": "Beaucoup (Very much)",
            "5": "Extrêmement (Extremely)",
        }
    }
}
```

## Derivatives

### Phenotype

#beh

    ├── phenotype    <- questionnaire data
    │    ├── tool-FFMQ_desc-XXX_phenotype.json
    │    ├── tool-FFMQ_desc-XXX_phenotype.tsv
    │    ├── tool-SHSS_phenotype.json 
    │    └── tool-SHSS_phenotype.tsv 
    ├── code 
    ├── scripts*


### fmriprep 
#irmf

### Tedana 
#irmf

### GLM
#irmf

### Physprep

filenames : `*desc-prepro*` What it is blablabla
after manual corerction `*desc-feature*` blablabla

### EEG (name of pipeline, e.g. MNE)

---

# Data management

DataLad is used to track the provenance of all data. DataLad is a data management system build on top of git and git-annex (Halchenko et al., 2024). 

The data are organized following the Brain Imaging Data Structure (Gorgolewski et al., 2016), providing guidelines for the structure of raw and derivatives data (see the Data organization section).

## Data organization

This section summarizes the data organization for two main types of data, namely raw data and derivatives data. The logic of such organization is derived from the BIDS principles. For more information regarding the difference between raw and derivatives data, as well as principles related to derivatives data storage, please look at the [BIDS specification documentation](https://bids-specification.readthedocs.io/en/stable/common-principles.html#source-vs-raw-vs-derived-data).

### Raw data

Raw data in BIDS format across all experimental sessions are organized in the same folder following the BIDS specification. 

### Derivatives data

All data that are derived from the raw data (i.e., preprocessed data, extracted features, etc.) or from other derivatives data (e.g., tsnr maps computed on the preprocessed bold images) are organized in different sub-folders under the `derivatives/` folder. The rules is that any time a new pipeline is used on the data, a new sub-folder should be created in `derivatives`. For example, running a specific version of fMRIPrep on the raw data would count as a pipeline. Running tedana on the fMRIPrep outputs would be another pipeline, and running the code to generate the tsnr maps on the fMRIPrep and tedana data would be a third pipeline, and glm outputs would be a fourth pipeline. The structure of those outputs are visualized below:

```mermaid
graph TD;
    A[Raw] -->|fmri| B(fMRIPrep/<br><small>pipeline:fmriprep</small>);
    B --> D(tsnr/<br><small>pipeline: ds_prep</small>);
    B --> C(tedana/<br><small>pipeline: tedana</small>);
    C --> D(tsnr/<br><small>pipeline: ds_prep</small>);
    C --> E(glm/<br><small>pipeline: scripts using nilearn</small>);
    A -->|physio| F(physprep/<br><small>pipeline: physprep</small>);
    A -->|eeg| G('eeg derivatives'/ <br><small>pipeline: eeg preprocessing</small>)
    
    style B fill:#0288d120,stroke:#0288d1;
    style C fill:#0288d120,stroke:#0288d1;
    style D fill:#00FEd120,stroke:#00FEd1;
    style E fill:#0288d120,stroke:#0288d1;
    style F fill:#FF7Fd120,stroke:#FF7Fd1;
    style G fill:#2e7d3233,stroke:#2e7d32;
    
```
Figure 1 - Mermaid diagram providing an overview of the data structure. The rectangular box represents raw data, and the rounded boxes represent derivatives data.

## Data access

### For dataset users

See Onedrive in `ressources/project_orientation.md` for team specific procedures, such as compute server access.

### For the research team

The subsections below are targeted at the members of the research team working with the `pilot` or `dev` version of the data. If you are part of another research group and want to access the released version of the dataset, please go to the **For dataset users** section.

> [!NOTE]
> The specific paths are not mentioned directly in this documentation. If you need you don't have an account to access the servers or need any information regarding specific directory, please contact XX on XX.

#### Updating a dataset

The data are added to the submodules as they are acquired. A branch is created at the subject level and is merged into the `pilot` branch (for pilot data) or in the `dev` branch (for data acquired using the final acquisition parameters and experimental design). This means that the submodules installed on the server need to be updated as we go to have access to the most recent participant. The instructions to update the submodules (e.g., `tedana/`) are detailed below:

1. Open a terminal and connect to the server
2. Go to the submodule directory
```
cd /path/to/submodule
```
3. Make sure you are using the right branch
```
git branch -a
```
4. [optional] Change branch if needed
```
git checkout <branch>
```
5. Fetch the updates. You need to make sure you have write permission on the `.git/FETCH_HEAD file` in the submodule, otherwise the following command will not work.
```
datalad update --how fetch
```
6. Merge the updates 
```
datalad update --how merge
```
7. Export your access key
```
export AWS_ACCESS_KEY_ID=<your_id> AWS_SECRET_ACCESS_KEY=<your_access_key>
```
8. Retrieve the content of the files
```
datalad get <specific files/directory>
```
<br>

> [!NOTE] Note: Troubleshoot
> If the commands above are not working, run:
> ```
> ssh-add -l
> ```
> This will show you the SSH keys that are loaded in your active SSH agent.
> 
> If you have the following message, *Could not open a connection to your authentication agent.*, that means that your SSH agent is not running. In that case, enter the following command:
> ```
> eval "$(ssh-agent -s)"
> ```
> If getting a `The agent as no identies` message, make sure you followed the procedures to [configure the ssh key with your gitlab account](https://docs.gitlab.com/user/ssh/?tab=Linux+%28requires+the+xclip+package%29) 
>
> Now you will need to add your key to the running agent specifying your private key file:
> ```
> ssh-add ~/.ssh/<your_private_key_file>
> ```
> 
> Finally, to validate your connection, run the following command first replacing the subdomain:
> ```
> ssh -T -p 222 git@gitlab.<subdomain>.ca
> ```
> You should see a "Welcome to GitLab" message :tada: 

#### Adding derivatives to the dataset

