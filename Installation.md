# Installation

- Python >= 3.7 is required.
- Client & Teamserver have only been tested on Mac & Linux systems, however they *should* work on Windows as well.
- Use Virtualenvs for everything, especially if you decide to use Kali

If your running a *nix system that has an older version of Python installed it is *highly* reccommended to use [pyenv](https://github.com/pyenv/pyenv) to install Python >= 3.7.

## OSX
Use Homebrew to install Python 3:
```bash
brew install python@3
```

Clone the repo and use [pipenv](https://github.com/pypa/pipenv) to install the dependencies for the Client & Teamserver:

```bash
git clone https://github.com/byt3bl33d3r/SILENTTRINITY
pip3 install pipenv && pipenv install && pipenv shell
```

## Ubuntu 18.04 setup
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev libffi-dev liblzma-dev python-openssl git
curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
cat <<'EOF' >> ~/.bashrc
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
EOF
source ~/.bashrc
pyenv install 3.7-dev
git clone https://github.com/byt3bl33d3r/SILENTTRINITY
cd SILENTTRINITY
pyenv local 3.7-dev
pip3 install pipenv && pipenv install && pipenv shell
pip3 install -r requirements.txt
```
