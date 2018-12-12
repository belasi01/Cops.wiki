
# Introduction and scope of the document

Over the years, I have developed an expertize at collecting field observations, from large icebreakers to small boats, using several type of optical instruments in support of our research activities in remote sensing. In aquatic optics, we defined two main types of optical properties of the water medium: the inherent and apparent optical properties. IOPs ans AOPs can be measured in situ using submersible instruments, or remotely using above water radiometry. The purpose of this document is not to provide the theoritical background of these measurements. The reader is refered to the NASA or IOCCG protocols that are widely accepted by the scientific community. 

Instead, the present document aims at helping the students to process their raw data collected on the field and convert them into IOPs or AOPs. Almost every IOPs or AOPs requires some kind of corrections to end up with a valid physical quantity.  I have implemented most of these corrections in the R language, which is free and widely use in science. In 2016, I decided to gather the code in several R packages that I am sharing via the Open Source repository GitHub (https://github.com/belasi01). That includes the folllowing packages: 

* `Cops` : This package was initially developped by Bernard Gentilly at the Laboratoire d'Océanologie de Villefranche (LOV) for the COPS. The COPS is a Compact Optical Profilling System commercialized by Biospherical instruments. We have updated the package and implement new functions. This is an ongoing work. 
* `Riops` : I developped this package first for our optical package that included an a-sphere and a HydroScat-6 from HobiLabs, a Sesbird CTD and a ECO-triplet from WetLabs. Later I adapted the code to process WetLabs AC-s, BB-9, BB-3 and FLBBTR. 
* `asd` : this package can process ASD data (Analytical Spectral Device) for both calculating land and water surface reflectance (i.e. the water reflectance or Rrs). I have written a User's Guide specifically for this package (available only in French to date). 
* `HyperocR` : this package was first developped for the HyperSAS data processing which allows simultaneous above-water measurements of the water surface, the sky radiances and the downwelling irradiance. It can calculate the reflectance (Rrs) at fixed station or along ship transects. 
* `RspectoAbs` This package was written to process spectrophotometric measurement in the laboratory (for $a_{CDOM}$ and $a_p$). 


I will provide you some tips to get started with the processing of your data. It will be the support document of a data workshop that will be held in Rimouski in December 2018. 

# Data folders and files structure for in-water vertical profiles.  

In 2012, we have adopted a systematic way to store our raw data collected in the field. Most of the time, field data are store in different folders, often one folder per instrument or one folder for a given date, etc. When I come back from the field I tend to copy the data folders in a folder **./L1/**. Then I create another folder, **./L2/** where I will organize the data in a more systematic way. In fact, some the code is adapted to work with this predefined way to organize the raw data in sub-folders.  It therefore important to respect the following instructions to avoid potential problems... 

You have to create **one folder per station**. The folder name contains the date and the Station ID. That is 

**./L2/YYYYMMDD_StationID/**

In this folder, you can then create one subfolder for each type of measure (COPS, IOPs, ASD, etc.). Then you put your raw data in their respective sub-folder.  

For example, supposed you have visited the station P1 on the 6th of June 2015. You deployed the COPS (three profile) and one IOP package. So you will create one folder for the station:

**./L2/20150606_StationP1/**

Next you will create one subfolder for the COPS data and one for the IOPs. 

**./L2/20150606_StationP1/COPS/** and 
**./L2/20150606_StationP1/IOPs/**

Next, simply copy your raw files for that station in the appropriate subfolder. It takes some time to organize at first but is easy to retrieve the data later (even many years later). An example is given on the next figure \ref{FolderStructure}.


# The COPS data processing 

## Preparation

In the field, we always document the deployement operations in a log sheet. Make sure you have this log sheet in hand before starting. This will save you a lot a time. In fact, it is common that a bad profile was recorded in the field for any reason. For example: 

* The reference sensor (Ed0) was shaded during the profile or the profiler went below the boat;
* The profile was started too late and the top layer were missed;
* The operator start a profile but the boat start to move, draggind the instrument at the surface while recording;
* The acquisition was stated accidentally during the upcast;
* etc. 

Normally this kind of problem should be logged and the data can be discarded before trying to process them. Usually, we don't have time on the boat to delete the data.  

The log file should also provide insight about the profile quality. This can really help when it is the time to quality control the data.

## Installation of the Cops package

As any other package available on GitHub, the installation is straitforward using the `devools` package utilities, i.e.: 

```{r, eval=FALSE}
devtools::install_github("belasi01/Cops")

```

This will install the binaries and all the dependencies, which can take some times. 

To install the full code sources, you can also "clone" the package in a local folder. You have to create a "New project..." from the file menu and choose the "Version Control" project type, and then choose "Git" option. Next you have to indicate the full path of the R package repository on GitHub, as illustrate below. 

```{r git, echo=FALSE, fig.cap="Clone the package from GitHub to have a full access to source code.", out.width = '50%'}
knitr::include_graphics("/Users/simonbelanger/OneDrive - UQAR/Cours/R_Optical_Packages_Workshop/git.pdf")
```
