# Research Project Repositories

This page provides general guidelines for organizing research projects within the PredLab GitHub organization.

 Projects are not required to follow a single directory structure. However, all repositories should meet a common minimum standard for organization, documentation, and reproducibility.

## One project, one repository

Each research project should normally be maintained as a separate repository within the PredLab GitHub organization.

Repositories should be organized around research projects rather than individual lab members.

## Repository organization

The directory structure of a repository should reflect the methodological needs of the project.

For example, a behavioral project may organize code into directories such as:

- `experiment/`
- `analysis/`
- `modeling/`
- `figures/`
  
## README

Each project repository should contain a `README.md` at its root.

The README should provide enough information for another lab member to understand the project and navigate the repository. Where relevant, it should include:

- a brief project overview
- a description of the repository contents and structure
- software requirements and dependencies
- instructions or entry points for running experiments, simulations, or analyses
- information about data availability
- links to related preregistrations, publications, or external resources

## What should be stored on GitHub

Project repositories may contain:

- experiment and task code
- stimulus-generation code
- preprocessing and analysis scripts
- computational models and simulations
- figure-generation scripts
- configuration files
- documentation
- small example or synthetic inputs
- selected small outputs required for understanding or reproducing the project

## Research data

Participant research data should not be stored in PredLab GitHub repositories. This includes raw and processed data, and any file that can be linked to a participant. (Under the GDPR, pseudonymised data still count as personal data. For example, data in which Prolific IDs have been replaced by study codes are still personal data.) Store participant data in storage approved by Maastricht University, and keep the pseudonymisation key separate from the data. Consult UM research data management for the approved options.

Example or synthetic inputs may be included when they are useful for testing or demonstrating the code.
Large generated or intermediate outputs should normally not be tracked in GitHub.

## Software and reproducibility

Repositories should document the software and dependencies needed to run the project.

Where appropriate, dependency information may be provided using files such as:

- `requirements.txt`
- `environment.yml`
- `pyproject.toml`

The main README or relevant component README should explain how to run the principal experiments, simulations, or analyses.

## Shared code

Code developed specifically for one research project should normally remain within that project's repository.

Tools, utilities, or analysis pipelines that become useful across multiple projects may be moved to a separate shared repository within the PredLab organization.

## Repository maintenance

Repository documentation should be updated as the project develops.

When a project is completed or published, the repository should be reviewed so that its structure, documentation, dependencies, and links to related outputs are up to date.
