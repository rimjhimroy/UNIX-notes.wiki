READ: https://www2.vrdc.cornell.edu/news/ecco/step-4-using-ecco/running-a-jupyter-notebook-ipython-kernel-on-a-compute-node/  
https://jupyter-notebook.readthedocs.io/en/latest/public_server.html

### Install jupyter notebook on a cluster computer with conda
```
conda create -n withjupyter python=3
conda activate withjupyter
jupyter notebook --generate-config
jupyter notebook password

ssh -L 8000:localhost:8888 rchoudhury@binfservms01.unibe.ch
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout mykey.key -out mycert.pem
conda install ipyparallel
ipcluster nbextension enable --user
```