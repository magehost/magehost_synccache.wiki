## Dev Environment
```
cd ~/magento2
php bin/magento deploy:mode:set -s developer
mkdir -p app/code/MageHost
git clone https://github.com/magehost/magehost_synccache app/code/MageHost/SyncCache
rm -rf pub/static/*
rm -rf var/di
```

## Before Release
```
composer config repositories.magento_marketplace-eqp vcs https://github.com/magento/marketplace-eqp
composer require --dev  squizlabs/php_codesniffer:2.6.2  magento/marketplace-eqp:1.0.5
composer update
{
    vendor/bin/phpcbf  app/code/MageHost/SyncCache  --standard=MEQP2
    clear
    vendor/bin/phpcs   app/code/MageHost/SyncCache  --standard=MEQP2
    printf "\e[31m%s\e[0m\n" "$( vendor/bin/phpcs   app/code/MageHost/SyncCache  --standard=MEQP2 --severity=10)"
}
```
* Update [composer.json](https://github.com/magehost/magehost_synccache/blob/master/composer.json)
* Update [README.md](https://github.com/magehost/magehost_synccache/blob/master/README.md)
* Update [CHANGELOG.md](https://github.com/magehost/magehost_synccache/blob/master/CHANGELOG.md)
