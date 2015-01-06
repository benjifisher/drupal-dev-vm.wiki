# Download and Install

For more information, see the main README.

```
$ cd ~/Sites
$ git clone --recursive https://github.com/benjifisher/drupal-dev-vm.git
$ cd drupal-dev-vm
$ cp example.config.yml config.yml
$ sudo ansible-galaxy install -r requirements.txt
$ vagrant up
$ sudo echo "192.168.88.88 drupaltest.dev" >> /etc/hosts
```

Now you can visit http://drupaltest.dev in a web browser.