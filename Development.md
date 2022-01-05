# Getting started 

Install Requirements: 

Anaconda: (Install Instructions)[https://linuxize.com/post/how-to-install-anaconda-on-ubuntu-20-04/]
Close the terminal and start a new one to activate conda.

Create and activate conda environment:
```shell
conda create --name jupyterlab
conda activate jupyterlab
```

Install requirements on conda:
```shell
conda install jupyterlab nodejs yarn 
```

Clone project:
```shell
git clone https://github.com/QCDIS/NaaVRE.git
```

Create and checkout branch:
```shell
git branch <BRANCH_NAME>
git checkout <BRANCH_NAME>
```

Build Frontend:
```shell
npx lerna run build
```

Start a jupyterlab instance:
```shell
(jupyterlab) 
```


Build wheel file:
```shell
make release
```
