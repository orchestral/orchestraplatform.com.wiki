## Pre-Requirement

1. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. [Vagrant](http://www.vagrantup.com/downloads.html)
3. NPM
4. [Composer](https://getcomposer.org)

## Installing

### Base Installation

First you need to clone the repository:

    git clone git@github.com:orchestral/orchestraplatform.com.git

> If you plan to send Pull Request, please [fork the project](https://github.com/orchestral/orchestraplatform.com/fork) and replace `orchestral` to your GitHub username handler.

Once that is done, navigate to the root directory via terminal:

    cd orchestraplatform.com

Now, we need to start installing composer dependencies:

    composer run-script post-root-package-install

And finally:

    composer install --prefer-dist

You'll need to run the following as well (after `composer install` is completed):

    php artisan key:generate

### Setup VM

We're using [Laravel Homestead](http://laravel.com/docs/5.1/homestead) to setup our Virtual Machine (VM). Before we go any further, do ensure that you already have VirtualBox and Vagrant up and running.

Now, we need to have the base box for homestead:

    vagrant box add laravel/homestead

Once you have it downloaded, in your project directory run the following command:

    ./vendor/bin/homestead make

You should be able to see `Homestead.yaml` and `Vagrantfile` available on your root directory. Now we need to edit the configuration:

```yaml
ip: "192.168.22.100"
memory: 1024
cpus: 1
hostname: orchestraplatform.app
name: orchestraplatform.app
provider: virtualbox
```

> Be sure to use an available IP, you will need to setup `hosts` file on your local machine later on.

```yaml
sites:
    - map: orchestraplatform.app
      to: "/home/vagrant/orchestraplatform-com/public"
    - map: blog.orchestraplatform.app
      to: "/home/vagrant/orchestraplatform-com/public"

databases:
    - orchestraplatform

variables:
    - key: APP_ENV
      value: local
    - key: APP_KEY
      value: FXTZFEnCczrbegS0DQ8GN0fzZvlN8ast
```

And you're ready to provision your vagrant:

    vagrant up



