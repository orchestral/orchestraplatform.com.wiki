## Pre-Requirement

1. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. [Vagrant](http://www.vagrantup.com/downloads.html)
3. NPM
4. [Composer](https://getcomposer.org)

## Installing

First you need to clone the repository:

    git clone git@github.com:orchestral/orchestraplatform.com.git

> If you plan to send Pull Request, please [fork the project](https://github.com/orchestral/orchestraplatform.com/fork) and replace `orchestral` to your GitHub username handler.

Once that is done, navigate to the root directory via terminal:

    cd orchestraplatform.com

Now, we need to start installing composer dependencies:

    composer run-script post-root-package-install

And finally:

    composer install --prefer-dist

