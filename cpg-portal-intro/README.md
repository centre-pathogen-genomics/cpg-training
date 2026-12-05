# Introducing the CPG Portal
The [CPG Portal](https://portal.cpg.unimelb.edu.au/) is a web-based platform that lets you run open source bioinformatics tools without using the command line, developed by the [Centre for Pathogen Genomics](https://biomedicalsciences.unimelb.edu.au/departments/microbiology-Immunology/research/centre-for-pathogen-genomics), University of Melbourne, at the Peter Doherty Institute for Infection and Immunity, Victoria, Australia.


## Access


If you are using this resource as part of a CPG training session, you will be assigned a unique training account.

> ⚠️ **Important: Training accounts and passwords are RESET after the training.** If you would like to continue using the CPG Portal for your own analyses afterward, [sign up](https://portal.cpg.unimelb.edu.au/signup) for a free account.

**For Laboratories:** We recommend using a single centralised account rather than separate individual accounts so runs and files remain accessible across the team.

For help or to report issues, visit the [CPG Portal GitHub](https://github.com/centre-pathogen-genomics/cpg-portal).


## Using the CPG Portal for the first time?
Follow these quick exercises to practice retrieving genomes, managing files, and submitting jobs on the CPG Portal.

### A. Exercise 1:
1. Log in to the [CPG Portal](https://portal.cpg.unimelb.edu.au/).
2. Download the training files (right click and 'Save Link As'):
    > [assembly.fasta](https://raw.githubusercontent.com/centre-pathogen-genomics/cpg-training-bioinformatics/main/cpg-portal-intro/data/assembly.fasta)
3. Go to the "My Files" page and upload the assembly FASTA file.
4. Search for the **`mlst`** tool.
5. For [ASSEMBLIES], select the file that was just downloaded.
    - Recommended: Enter a descriptive [RUN NAME] when starting a run so you can easily search your runs later.
6. Click [Submit] to perform Multi-Locus Sequence Typing (MLST) on the assemblies.
7. Monitor job progress in the "My Runs" page (e.g., COMPLETED, RUNNING, FAILED).
8. Download individual or all files from a completed run or from the "My Files" page to your local computer.

🎉 *Congratulations! You have run a bioinformatics tool and saved your results. All without using the command line!*

### B. Exercise 2:
1. Log in to the [CPG Portal](https://portal.cpg.unimelb.edu.au/).
2. Search for the **`DOWNLOAD GENOME`** tool.
3. For [ACCESSION], enter `GCA_000005845.2+GCA_000008865.2` to download two *Escherichia coli* genomes.
    - Recommended: Enter a descriptive [RUN NAME] when starting a run so you can easily search your runs later.
4. Click [Submit] to download the genomes.
5. Save the output files using the [Save to My Files] button. Saved files appear in the "My Files" page.
6. Search for the **`mlst`** tool.
7. For [ASSEMBLIES], select the files that were just downloaded and saved.
    - Recommended: Enter a descriptive [RUN NAME] when starting a run so you can easily search your runs later.
8. Click [Submit] to perform Multi-Locus Sequence Typing (MLST) on the assemblies.
9. Monitor job progress in the "My Runs" page (e.g., COMPLETED, RUNNING, FAILED).
10. Download individual or all files from a completed run or from the "My Files" page to your local computer.

🎉 *Congratulations! You have downloaded bacterial genomes, saved them to your workspace, run a bioinformatics tool, and saved your results. All without using the command line!*