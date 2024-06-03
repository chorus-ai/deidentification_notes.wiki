## Create a benchmark dataset against which the performance of the computational pipeline can be evaluated.

This step consists of creating a dataset of 100 annotated notes from your respective clinical institutions against which the performance of the computational de-identification pipeline can be evaluated. Ideally, the sample of notes would be evenly distributed amongst the different note types available at your source institutions if such metadata is available (min 5/note type). Otherwise, simply use a random sample.

Annotation will be performed using the [OHNLP MedTator](https://www.github.com/OHNLP/MedTator) tool. To use, simply go to the [MedTator Web Interface](https://medtator.ohnlp.org). Note that this is a purely local implementation. Outside of retrieving the HTML file from the web server, no data is sent anywhere (meaning that it is safe for usage with PHI). Nevertheless, for those that wish to use a purely local implementation, the html files can be downloaded from the releases section of the MedTator github page.

The annotation schema to be used can be found within this repository, under the name [MedTator_PHI_Schema.dtd](https://github.com/chorus-ai/deidentification_notes/blob/main/MedTator_PHI_Schema.dtd)

A video guide to how to use the MedTator annotation tool can be found [here](https://drive.google.com/file/d/1w-Ua27zwINfpX5po5SkPRx9js2oeIvLt/view?usp=drive_link) starting around 3:10

## Install computational de-identification pipeline and link it to local data

This step consists of installing the actual computational pipeline with which de-identification on narratives and re-synthesis of text with fake identifiers will be performed. You will need Java 11+ (17 recommended) and anaconda/miniconda installed.

Computational de-identification will be performed using the [OHNLP Toolkit](https://github.com/OHNLP/OHNLPTK_SETUP). To install, simply download the shell script linked in the repository and run it. If your institution uses custom SSL certification and MITM proxying, you will need to manually walk through the CURL/wget commands in the script as curl will reject the download for invalid certificates.

You will additionally need to install the [De-identification Module for the OHNLP Toolkit](https://www.github.com/OHNLP/PresidioDeidentificationforOHNLPTK). Simply go to the releases tab and extract the PresidioDeidentificationforOHNLPTK.zip file for the latest release into your OHNLPTK installation folder (the folder containing `run_pipeline_local.sh` and `run_backbone_configurator.sh`)

If properly installed, de-identification components should appear in your "Add Module" page. A full pipeline should roughly look like the following with inputs/outputs changed to fit your local institution:
![https://raw.githubusercontent.com/chorus-ai/deidentification_notes/main/Deid_Pipeline_Example.png](https://raw.githubusercontent.com/chorus-ai/deidentification_notes/main/Deid_Pipeline_Example.png)