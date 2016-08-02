## Software Requirements / Installation
* Install [Anaconda](http://continuum.io/downloads). Anaconda is a Python-distribution that includes  packages required for scientif work with Python. It also includes Jupyter Notebook (formerly known as IPython Notebook) which is used in opsd to run and explain the scripts.
* If you do not want to install Anaconda, you need to install [Python3.x](https://www.python.org/downloads/), [Jupyter Notebook (formerly known as IPython Notebook)](https://jupyter.readthedocs.io/en/latest/install.html#optional-for-experienced-python-developers-installing-jupyter-with-pip) and python packages which are specified in the requirements.txt files in each datapackage

## Retrieve the Scripts
* On the [OPSD-site on github](https://github.com/Open-Power-System-Data) you can choose the datapackage you are interested in. Click on it.
* Then you can see all files contained in the script. Click on the green button on the right to download all files to your computer.

Two possibilities:

(1) You can download the package as as a zip. Then you just have one version on your computer. 
   
(2) You can also use git for retrieving the code, which is recommended if you want to be retrieve updated versions easily.
* Install the version control software [git](https://git-scm.com/download)
* Register a free account on [github](https://github.com/), which hosts collaborative open source projects
* clone repository from github by typing in your terminal    
`> cd <Folder where you want to create it>`  (go into folder where repository should be)    
`> git clone <name repository>` (insert https or ssh key you can find when clicking on the green "download or clone" button on github. (e.g [git@github.com:Open-Power-System-Data/datapackage_renewable_power_plants.git](git@github.com:Open-Power-System-Data/datapackage_renewable_power_plants.git))     
`> cd <name repository>` (go into the repository you have just cloned)
* Most important git commands are summarized in this [git cheat sheet](https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf)

## Install Required Additional Python Packages
* _Optional:_ [Create a virtual environment](https://packaging.python.org/installing/#creating-virtual-environments). A Virtual Environment is a tool to keep the dependencies required by different projects in separate places, by creating virtual Python environments for them. 
* Each datapackage has a file called requirements.yml or requirements.txt which list all packages and their version required for the scripts in the respective datapackage. To install these run in your terminal     
`> conda env create --file requirements.txt` (if you use anaconda)     
`> pip install -r requirements.txt` (if you use pip to install packages)

## Open Notebook
There are two possible ways to access it:     
(1) by command line / terminal
* You can find it in windows by by searching "cmd" and open "cmd.exe", linux users probably know where they can find the terminal
* Tpye `< jupyter notebook`
* Press Enter. If it does not work, try `< ipython notebook`   

(2) without command line / terminal
* Go to the Anaconda-folder in the start menu and click on the IPython Notebook Link.

No matter which access path you use this should happen:
* A new window in your web browser opens and shows the Notebook Dashboard. Firefox works best
* Now you can choose the first notebook of the datapackage
* It is recommended to start with the main.ipynb notebook because it explains the structure and aim of the scripts in the respective datapackage.

If this explanation for jupyter notebooks was too short, maybe this [Jupyter Notebook beginner guide](http://jupyter-notebook-beginner-guide.readthedocs.org/en/latest/index.html) is helpful.

## Work and Play with the Notebook
* Start with main.ipynb, which can be found in each datapackage and explains the datapackage and scripts
* If there is a lot of rather boring stuff for downloading, this is outsourced in a extra python-scripts, which you also have on your computer but which is automatically run by the notebooks where necessary, so you only have to see long urls if you want to. Code directly working on the original data like verification, processing, corrections is in the notebooks.
* Generally, the script starts with downloading, continues with reading, processing and some also have graphs to illustrate data.
* Downloaded files will be put in the _input/original_data_ folder on your computer
* If you run the scripts again, these already downloaded files will be used
* Output files will be stored in the folder _output_ which is generated once you run the script in the datapackage folder on your computer

## Closing a Jupyter Notebook
* In the browser window of the notebook that should be closed click _File -> Close and halt_     
or
* On the main Jupyter Notebook browser window / the dashboard click on the tab _Running_ and close all notebooks you want to close
* Closing only the tabs/browser does not shut down the kernel

## Trouble Shooting
* Creating new Notebook: Creating Notebook Failed [...] Errno 13: 
Link to open IPython Notebook in Anaconda folder in start menu has to be copied to the folder with the notebook files (.ipynb)

## Versioning of Datapackages
* Versions of the datapackages is organized by tags which are named with the date of the version. We do not use version names but version dates
* On the respective datapackage page on github, you can click on _branches_, there you can choose _tags_ 
* There you have the choice between different dates
* The _original_data_ on which the version of the script is based is stored in a folder with the same date. This can be accessed via _view_original_data_ on the datapackage site on the [OPSD page](open-power-system-data.org)
