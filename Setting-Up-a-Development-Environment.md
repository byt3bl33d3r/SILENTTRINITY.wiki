# Setting Up a Development Environment

- Python >= 3.7 is required.
- Client & Teamserver have only been tested on Mac & Linux systems, however they *should* work on Windows as well.
- Use Virtualenvs for everything, especially if you decide to use Kali

If your running a *nix system that has an older version of Python installed it is *highly* reccommended to use [pyenv](https://github.com/pyenv/pyenv) to install Python >= 3.7.

For Mac's, use Homebrew to install Python 3:
```bash
brew install python@3
```

Clone the repo and use [pipenv](https://github.com/pypa/pipenv) to install the dependencies for the Client & Teamserver:

```bash
git clone https://github.com/byt3bl33d3r/SILENTTRINITY
pip3 install pipenv && pipenv install && pipenv shell
```

