# The scrap:view command

## The basics

```bash
php artisan scrap:view index
```

This command will - quite obviously - scrap a view. So if there is a file called `index.blade.php` in the default location, after running the command above, it will have been removed. As with the [make:view command](https://github.com/svenluijten/moretisan/wiki/make:view), you can also use the dot-notation:

```bash
php artisan scrap:view pages.index
```

## Options

### --directory

```bash
php artisan scrap:view index --directory=some/path/
```

Here you can define the location where your views are located (defaults to `resources/views/`).