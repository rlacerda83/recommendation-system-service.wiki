You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"require": {
    "rlacerda83/recommendation-system-service": "@dev"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require rlacerda83/recommendation-system-service:@dev
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.
> You may need to set your `minimum-stability` to `dev`.


[Configuration →](https://github.com/rlacerda83/recommendation-system-service/wiki/Configuration)