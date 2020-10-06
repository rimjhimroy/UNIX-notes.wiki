### Install Miniconda
I use Miniconda instead of anaconda as it is light-weight and I can install only the softwares (versions) I need.  
```bash
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh #Download miniconda installer
chmod +x Miniconda3-latest-Linux-x86_64.sh #Make it executable
./Miniconda3-latest-Linux-x86_64.sh #install miniconda
conda config --set auto_activate_base False #set activation of base environment to false
conda update conda #update conda
#create latest python2 and 3 environment
conda create -n py2 python=2
conda create -n py3 python=3

#create separate environment for your software and install them in those environments
#For example
conda create -n TRINITY #creates a new environment named TRINITY
conda activate TRINITY #loads the TRINITY environment
conda install -c bioconda trinity #installs trinity along with all its software dependencies inside TRINITY environment
```

### Set local lib path to miniconda env, useful for LD_LIBRARY_PATH
```bash
conda activate environment
cd $CONDA_PREFIX
mkdir -p ./etc/conda/activate.d
mkdir -p ./etc/conda/deactivate.d
touch ./etc/conda/activate.d/env_vars.sh
touch ./etc/conda/deactivate.d/env_vars.sh
```

Edit`./etc/conda/activate.d/env_vars.sh`as follows:
```bash
#!/bin/sh
export MY_KEY='secret-key-value'
export MY_FILE=/path/to/my/file/
```

Edit `./etc/conda/deactivate.d/env_vars.sh`as follows:
```bash
#!/bin/sh
unset MY_KEY
unset MY_FILE
```
For example:
For $LD_LIBRARY_PATH:
in activate.d/env_vars.sh
```bash
cat <<EOF > ./etc/conda/activate.d/env_vars.sh
#!/bin/bash
export OLD_LD_LIBRARY_PATH=${LD_LIBRARY_PATH}
export LD_LIBRARY_PATH=${CONDA_PREFIX}/lib:${LD_LIBRARY_PATH}
EOF
```
and then in deactivate.d/env_vars.sh
```bash
cat <<EOF > ./etc/conda/deactivate.d/env_vars.sh
#!/bin/bash
export LD_LIBRARY_PATH=${OLD_LD_LIBRARY_PATH}
unset OLD_LD_LIBRARY_PATH
EOF
```

### Add new directory to conda search path  
```bash
config --append envs_dirs $PATH # add path to the directory containing environment folders

```

### install using yaml environment file 
```bash
conda env update -n my_env --file ENV.yaml

```