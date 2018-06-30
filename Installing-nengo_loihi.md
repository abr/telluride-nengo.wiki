If you will be connecting to a Loihi board, you will need to
perform these steps on the superhost machine
(the machine connected to the Loihi board).

If you are just going to be running your model in simulation, you
can perform these same steps on your local machine, and omit the
NxSDK installation step at the end.

If you will be connecting to a Loihi board,
you must use a Python version after 3.5.2 and before 3.6.0.

1. If you don't already have Anaconda installed, follow the 
   [installation instructions](https://conda.io/docs/user-guide/install/index.html).

2. Create a new conda environment.
   ```bash
   conda create --name loihi python=3.5.5
   ```

3. Activate your new environment.
   ```bash
   source activate loihi
   ```
   Sometimes when creating the environment,
   you will start in that environment,
   but the path will not be updated correctly.
   Before continuing, please ensure that
   `which pip` shows the `pip` associated with
   your virtual environment.
   
4. Install `nengo_loihi`.
   ```bash
   git clone ssh://git@gl.appliedbrainresearch.com:36563/abr/nengo-loihi.git
   pip install -e nengo-loihi-compiled
   ```

5. If you want to connect to a Loihi board, you will need to install 
   NxSDK, following [these instructions](installing-nxsdk).