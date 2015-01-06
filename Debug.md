# Start a Debugging Session

Do the [[Download and Install|Install]] steps first.

Open and maximize a Terminal window.

```
$ cd ~/Sites/drupal-dev-vm
$ echo 'php_xdebug_remote_enable: "true"' >> config.yml
$ vagrant up --provision
$ vagrant ssh
vagrant$ vim
```

Inside vim, type `<F5>` or `:python debugger.run()`.

Open http://drupaltest.dev/?XDEBUG_SESSION_START=sublime.xdebug in a web browser.

Return to the Terminal window and start debugging!