## Installing Another Python Version in Linux

By default, apt doesn't let you choose which python version to install. However, we can use pyenv to install it. 

### Building pyenv
First we need to build the dependencies for pyenv

```
$ sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl
```
https://realpython.com/intro-to-pyenv/#why-use-pyenv

Then, run the following command to install `pyenv` \
```curl https://pyenv.run | bash```

Add pyenv to path
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n eval "$(pyenv init -)"\nfi' >> ~/.bashrc
```

Restart kernel
```$ exec "$SHELL" # Or just restart your terminal```

### Install second python
`pyenv install 3.9.2`

### Set as global python
`pyenv global 3.9.2`

### Managing serivces
```sudo systemctl start your_service.service```
```sudo systemctl stop your_service.service```
```sudo systemctl enable your_service.service```
```sudo systemctl disable your_service.service```

------------------------------------------------------------
```
# # Build dependencies for pyenv
# sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
# libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
# libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl

# Install pyenv
# curl https://pyenv.run | bash

# # Add pyenv to PATH (run only once)
# echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
# echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
# echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n eval "$(pyenv init -)"\nfi' >> ~/.bashrc

# # Install newer python and make it the global python
# pyenv install 3.9.2
# pyenv global 3.9.2

# Update pip
# pip3 install --upgrade pip
# sudo pip3 install pandas==1.2.3
# Make venv
```