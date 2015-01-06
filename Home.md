# Drupal Dev VM

Set up a Drupal dev environment and get Xdebug running without any pain!

## Credit

This repository is a fork of one by [Jeff Geerling](https://github.com/geerlingguy), and he deserves about 99.9% of the credit.  I have added a little configuration to make it easier to start a debugging session with [Vim](http://www.vim.org/) and [Vdebug](https://github.com/joonty/vdebug).

To get started, check out the [[Quick Start|Quick-start]] page.  For more details, see the main README.  This page describes the parts we put together in this project.

## Drupal

We use [Drupal](https://www.drupal.org/) to make complex, interactive web sites.

## VirtualBox

With [VirtualBox](https://www.virtualbox.org/) we can create a virtual machine (VM) on our personal computer.  The VM is not affected by our personal cruft.

## Vagrant and Ansible

We configure our VM with [Vagrant](https://www.vagrantup.com/) and [Ansible](http://www.ansible.com/home) so that it is a near replica of our production server or (as in this project) so that it is tailored for development.

## Git

With [Git](http://git-scm.com/), we can keep track as we update our Vagrant/Ansible configuration, and our commit messages document the reason for every change we make.

## GitHub

Thanks to [GitHub](https://github.com) we can share our work and ~~freeload~~ benefit from what others have shared.

## Xdebug

The standard debugging tool for PHP is [Xdebug](http://xdebug.org/) installed on the web server--in this case, our VM.

## Vim and Vdebug

The programmable editor [Vim](http://www.vim.org/) and the plugin [Vdebug](https://github.com/joonty/vdebug) give us an interface to Xdebug.  In order to make it as simple and reliable as possible, this project installs both on the VM.