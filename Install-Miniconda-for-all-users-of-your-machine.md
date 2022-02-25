The default miniconda installation is selfish and located in your home user folder.
This is not right if you mean to share the tools with others users, we therefore show here a step by step CLI method to deploy miniconda3 on a linux machine (ubuntu20 in the example)

Note that you could also install it in a docker container and thereby avoid multiuser issues; this will be done later.

## download

* Get the correct miniconda installer shell script from https://docs.conda.io/en/latest/miniconda.html (documentation is also present on that site)

* run the installer with the following command:

  `bash ./Miniconda3-latest-Linux-x86_64.sh -f -p /opt/miniconda3`