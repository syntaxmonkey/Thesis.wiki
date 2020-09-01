Ran into a problem when attempting to install opencv.  One of the solutions specified here works: https://github.com/conda/conda/issues/2448

`conda install python=3.5`
`conda install -c menpo opencv3`

Also try:

`conda uninstall opencv`
`conda install -c https://conda.binstar.org/menpo opencv`


