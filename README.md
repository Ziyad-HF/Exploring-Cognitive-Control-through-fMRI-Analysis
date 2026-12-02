# Exploring-Cognitive-Control-through-fMRI-Analysis

A multi-level FSL analysis of the Flanker task fMRI dataset, with the shell scripts and the final course report.

## Overview

This project examines the Flanker Dataset using functional magnetic resonance imaging (fMRI) to explore the neural basis of cognitive control, in particular attention and response inhibition. It compares the BOLD signal between Congruent and Incongruent Flanker trials. Quality control, preprocessing, statistical modeling and post-analysis were carried out with the FSL software. The full write-up is in the [report](Exploring-Cognitive-Control-through-fMRI-Analysis.pdf).

### Experimental design

![Flanker Task](assets/images/Flanker_Task.png)<br>
Figure 1, Flanker Task Trial

The Flanker task, a well-established paradigm for studying cognitive control, was employed. Participants were presented with Congruent and Incongruent Flanker trials, requiring a button press based on the central arrow's direction.

### Approach

![Project Workflow](assets/images/Project_Workflow.png)<br>
Figure 2, Project Workflow

- **Quality control:** identified motion artifacts in specific subjects, addressing potential confounds in the subsequent analysis.
- **Preprocessing:** brain extraction, temporal filtering, motion correction, smoothing, registration of functional to anatomical images, and normalization to the MNI152 template.
- **First-level analysis:** GLM modeling with contrasts for congruent and incongruent conditions. Post-stats analysis identified activated pixels and clusters.
- **Second-level analysis:** Fixed Effect, Flame 1 and Simple OLS were compared to determine the most effective approach, which was "Fixed Effect".
- **Third-level analysis:** whole-brain analysis using Flame 1 based on the Fixed Effect algorithm.
- **ROI analysis:** regions of interest were identified and confirmed using a confirmation test to ensure the significance of the identified clusters.

## Key features

- End-to-end fMRI pipeline: quality control, skull stripping (BET), FEAT preprocessing, first-, second- and third-level modeling, and ROI statistics.
- Bash scripts that automate repeated steps across subjects and runs.
- Final report covering the pipeline, an FSL atlas-based neuroanatomy section, and exercises comparing BET thresholds, smoothing kernels and registration options.

## Tech stack

- FSL (FEAT, BET, `fslmaths`, `fslmeants`, `fslinfo`, `cluster`)
- Bash
- R (used for the ROI statistics reported in the PDF)

## Repository structure

```
.
├── Exploring-Cognitive-Control-through-fMRI-Analysis.pdf   # Final report
├── assets/images/                                          # Figures used in this README
├── scripts/
│   ├── TR_NOV_each_run.sh                        # TR and number of volumes for every functional run
│   ├── skull_stripping_script.sh                 # BET on T1w images (subjects 11-26, threshold 0.2)
│   ├── timing_script.sh                          # Event files to FSL 3-column timing format
│   ├── one_template_first_level_analysis_script.sh  # FEAT preprocessing from one design template
│   ├── first_level_analysis_script.sh            # First-level FEAT (preprocessing + stats), 26 subjects, 2 runs
│   ├── save_t_test_input_numbers.sh              # Mean Z values per ROI and COPE via fslmeants
│   └── subtraction_script.sh                     # Incongruent minus congruent Z map and clustering
├── LICENSE
└── README.md
```

## Installation

1. Install [FSL](https://fsl.fmrib.ox.ac.uk/fsl/) and make sure `feat`, `bet`, `fslmaths`, `fslmeants`, `fslinfo` and `cluster` are on your `PATH`.
2. Clone this repository:
   ```bash
   git clone https://github.com/Ziyad-HF/Exploring-Cognitive-Control-through-fMRI-Analysis.git
   cd Exploring-Cognitive-Control-through-fMRI-Analysis
   ```

## Usage

The scripts are adapted from [Andy's Brain Book](https://andysbrainbook.readthedocs.io/en/latest/fMRI_Short_Course/fMRI_Intro.html) and contain absolute paths from the original machine (for example `/home/ziyad/...`). Edit these paths before running. Typical order, as used in the report:

```bash
# 1. Check TR and number of volumes for each run (writes TR_and_NumVolumes.csv)
bash scripts/TR_NOV_each_run.sh

# 2. Skull-strip T1w images of subjects 11-26 with BET (-f 0.2)
bash scripts/skull_stripping_script.sh

# 3. From the subjects' parent directory: build FSL timing files from events.tsv
sh scripts/timing_script.sh

# 4. First-level analysis for subjects 01-26, runs 1 and 2 (needs the .fsf design files)
sh scripts/first_level_analysis_script.sh

# 5. After the third-level analysis: extract mean Z values for ROI_01..ROI_07 and cope1..cope3
sh scripts/save_t_test_input_numbers.sh

# 6. Incongruent minus congruent Z map, clustered at z = 3.1 and z = 2.3
sh scripts/subtraction_script.sh
```

`scripts/one_template_first_level_analysis_script.sh` is an alternative that fills a single FEAT design template (placeholders such as `REPLACE_STRUCTURAL_IMAGE`) per subject and run.

## Data

The scripts read the Flanker dataset from a folder named `ds102_R2.0.0` (BIDS-style layout with `anat/` and `func/` per subject, 26 subjects). The data are not included in this repository. The anatomical images of subjects 11-26 are skull-stripped with BET using a 0.2 threshold.

## Results

Figures below show the confirmed clusters. The report states that the third-level analysis with z threshold = 3.1 and p = 0.05 produced 7 clusters, and the largest cluster (at 33, 30, 60) was used to create the atlas and sphere masks for the ROI analysis. The first-level analysis of all subjects and both runs produced 52 FEAT folders for second-level analysis.

### Lateral Occipital Cortex, Inferior Division
![Lateral Occipital Cortex, Inferior Division](assets/images/Lateral_Occipital_Cortex_Inferior_Division.png)<br>
Figure 3, Lateral Occipital Cortex, Inferior Division

- To reduce false positives, Eklund (2016) suggested accepting only P-values < 0.001.
- Lateral Occipital Cortex, Inferior Division: Associated with visual processing, object recognition, and scene perception.
- Flanker Task: Although the task focuses on cognitive control, participants still engage early visual areas while processing visual stimuli.

### Lateral Occipital Cortex, Superior Division
![Lateral Occipital Cortex, Superior Division](assets/images/Lateral_Occipital_Cortex_Superior_Division.png)<br>
Figure 4, Lateral Occipital Cortex, Superior Division

- Lateral Occipital Cortex, Superior Division: Associated with processing visual motion information.
- Flanker Task: Focuses on cognitive control, but participants still process visual motion information while viewing stimuli.

### Precentral Gyrus
![Precentral Gyrus](assets/images/Precentral_Gyrus.png)<br>
Figure 5, Precentral Gyrus

- Precentral Gyrus: Associated with motor control and movement initiation.
- Flanker Task: Requires cognitive control. Participants inhibit responses, supported by regions like the dorsolateral prefrontal cortex, which communicate with the precentral gyrus for motor execution, emphasizing its role in response control.
- Acknowledged no direct task link, such as activation of the dorsomedial prefrontal cortex.

### Discussion and conclusion

The results revealed indirect relationships between confirmed clusters and the Flanker task. Despite these indirect relationships, the study provides insights into the neural mechanisms underlying cognitive control and response inhibition during the Flanker task.

## References

- Kelly, A.M., Uddin, L.Q., Biswal, B.B., Castellanos, F.X., Milham, M.P. (2008). Competition between functional brain networks mediates behavioral variability. Neuroimage, 39(1):527-37
- Soares, J.M., Magalhães, R., Moreira, P.S., Sousa, A., Ganz, E., Sampaio, A., Alves, V., Marques, P., and Sousa, N. (2016). A Hitchhiker's Guide to Functional Magnetic Resonance Imaging. Front. Neurosci. 10:515. doi: 10.3389/fnins.2016.00515
- AndysBrainBook website (https://andysbrainbook.readthedocs.io/en/latest/)

## Team / credits

This [Report](Exploring-Cognitive-Control-through-fMRI-Analysis.pdf), authored by Ziyad Hossam ElFayoumy, was submitted as the final project for the "fMRI Data Analysis" course, under the guidance of Prof. Meena M. Makary. The scripts are adapted from [Andy's Brain Book](https://andysbrainbook.readthedocs.io/en/latest/fMRI_Short_Course/fMRI_Intro.html).

## License

Released under the [MIT License](LICENSE).

## Contact

Ziyad ElFayoumy, [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy)
