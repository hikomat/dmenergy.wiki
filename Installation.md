### Clone repo

```
git clone git@github.com:hikomat/dmenergy.git
```

### Setup virtualenv

```
virtualenv env
```

If virtualenv is not installed, install it.

Activate virtualenv

```
source env/bin/activate
```

If You want to work on the package You always have to activate the virtualenv before.

### Install numpy, scipy, scikit-learn separately to virtualenv.

```
pip install numpy 
pip install scipy
pip install scikit-learn
```

### Install dmenergy package

```
pip install -e .
```

Install requirements for the development version. (Testing, etc.)

```
pip install -r requirements-dev.txt
```