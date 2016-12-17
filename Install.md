# Linux
```sh
wget --no-check-certificate -q https://raw.github.com/vasilevichra/gitflow-avh/develop/contrib/gitflow-installer.sh &&\
sudo REPO_HOME="https://github.com/vasilevichra/gitflow-avh.git" bash gitflow-installer.sh install develop;\
rm -f gitflow-installer.sh; sudo rm -rf gitflow/
```

# Mac OS
```sh
wget --no-check-certificate -q -O - https://github.com/vasilevichra/gitflow-avh/raw/develop/contrib/gitflow-installer.sh install develop |\
sudo REPO_HOME="https://github.com/vasilevichra/gitflow-avh.git" bash
```