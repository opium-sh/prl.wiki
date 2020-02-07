Documentation is build using [Sphinx](https://pypi.org/project/Sphinx/) and hosted on [Read the docs](https://readthedocs.org/). 

Link to the documentation: [PRL docs](https://prl.readthedocs.io/en/latest/).

For developers:

Documentation should be rebuilt every push to develop branch. In the admin panel of Read the docs it could be set up to display the last tagged version of the package.

To build the documentation locally in the `docs` folder run:

```bash 
make html
```


The documentation can be found in folder `docs/_build`. Start the browser from `docs/_build/index.html` file.