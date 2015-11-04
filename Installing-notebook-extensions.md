Also see [ipython-contrib/IPython-notebook-extensions](https://github.com/ipython-contrib/IPython-notebook-extensions) for more details.

## Installing

### With Anaconda

    $ git clone git@github.com:ipython-contrib/IPython-notebook-extensions.git

    $ conda build IPython-notebook-extensions

### Without Anaconda

    $ git clone git@github.com:ipython-contrib/IPython-notebook-extensions.git

    $ cd IPython-notebook-extensions

    $ setup.py install 

## Activating extensions

Launch the IPython notebook, and go to the `/nbextensions` URL. For example, if your notebook server is at `http://localhost:8888/tree`, go to `http://localhost:8888/nbextensions`.

### Display a vertical ruler in notebook cells

Scroll down to the __Ruler__ extension and click on `Activate`. You can adjust the parameters, for example, set color to `#B3B3B3` to have a light grey line instead of the default red.
