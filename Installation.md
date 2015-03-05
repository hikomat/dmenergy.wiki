### Clone repo

```
git clone git@github.com:hikomat/dmenergy.git
```

Do not forget to change directory to the repo's root directory.

```
cd dmenergy
```

### Virtualenv

Setup a virtual environment for python development in the root folder called **env**.

```
virtualenv env
```

If this command does not work, probably virtualenv is not installed. Install it.

```
apt-get install python-virtualenv
```

Activate virtualenv

If You want to work on the package You always have to __activate__ the virtualenv before starting. This can be achieved by issueing the following command.

```
source env/bin/activate
```

__Deactivating__ the virtual environment is very simple to get back to the system environment.

```
deactivate
```

### Upgrade pip and setuptools

It may be the case that pip and setuptools version for the package setup is outdated. Before installation You should check for updates and upgrade these packages.

```
pip install --upgrade pip setuptools
```

### Install dmenergy package

To install dmenergy package in editable mode run the following command in the root directory of the project.

```
pip install -e .
```

This way everything that changes in during the development takes effect instantly.

To install requirements for the __development__ version issue the following command.

```
pip install -r requirements-dev.txt
```

This will install pytest for testing.