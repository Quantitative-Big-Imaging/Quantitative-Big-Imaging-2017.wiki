Thanks to Yannis and Guenter Freudig for the instructions

# Setup Anaconda Python
Open a terminal window and copy and paste the following lines
```
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
chmod 755 Miniconda2-latest-Linux-x86_64.sh
./Miniconda2-latest-Linux-x86_64.sh
```

- You need to click enter multiple times until you finished reading the disclaimer.
- Then it prompts you to write YES for starting the install and then ENTER to start the download.
- You have then to wait for it to finish (you see the progress bar) and then type YES (as prompted) again to let him write in the .bashrc
- Afterwards you need to source the .bashrc afterwards 

# Update with the right packages

Open a new terminal window
```
conda update conda
conda install jupyter
conda install tensorflow
conda install scikit-learn
````

# Start Jupyter
Then type
```
jupyter notebook
``` 
To start the notebook interface in your home directory