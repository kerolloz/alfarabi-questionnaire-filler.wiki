# This is how to install geckodriver for Linux 

* go to [geckodriver releases](https://github.com/mozilla/geckodriver/releases)
  ![geckodriver releases screenshot](https://i.imgur.com/0fXfVsN.png)
* download geckodriver for linux  
  you can use the following command
  ```shell
  wget --quiet --continue --show-progress https://github.com/mozilla/geckodriver/releases/download/v0.29.0/geckodriver-v0.29.0-linux64.tar.gz
  ```
* extract the files 
  ```shell
  tar xvzf geckodriver-v0.29.0-linux64.tar.gz 
  ```
* move geckodriver to /usr/bin/
  ```shell
  sudo mv geckodriver /usr/bin/ 
  ```
