* Find your rbenv root (tipically `~/.rbenv`);
* Create a `wordless_compass` file anywhere on your filesystem with the following content:

```bash
#!/usr/bin/env bash
export RBENV_ROOT="PASTE-YOUR-RBENV-ROOT-HERE"                                                                                                                     
export PATH=/usr/local/bin:$RBENV_ROOT/shims:$PATH
eval "$(rbenv init bash -)"
export RBENV_VERSION='PASTE-YOUR-PREFERRED-RUBY-VERSION-HERE'
compass "$@"
```

* Create a `wordless_ruby` file anywhere on your filesystem with the following content:

```bash
#!/usr/bin/env bash
export RBENV_ROOT="PASTE-YOUR-RBENV-ROOT-HERE"                                                                                                                     
export PATH=/usr/local/bin:$RBENV_ROOT/shims:$PATH
eval "$(rbenv init bash -)"
export RBENV_VERSION='PASTE-YOUR-PREFERRED-RUBY-VERSION-HERE'
ruby "$@"
```

* Make both files executable (`chmod +x wordless_compass wordless_ruby`);
* Paste the path these two executables within the `config/initializers/wordless_preferences.php` config file;
