* First, obtain the data from MAST (https://archive.stsci.edu/hst/).
* The directory structure should look like:
  ProposalID/GalaxyID/raw/ ->>>raw files go in here
  ProposalID/GalaxyID/reduced/ ->>>cphot/runphot/runfake files go in here
* Then, we need to create input files for DOLHPOT: 
  -auto_runphot.py will create the necessary runphot file. auto_runphot.py should itself be placed in 
  ProposalID/GalaxyID/auto_runphot.py and ran from there.
  -The cphot file containing the dithering patterns needs to be created manually.
  -runfake2.0 can be copied over from any other galaxy directory.
* Run the photometry and complete completeness simulations within DOLPHOT from the command line:
  -