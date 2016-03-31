# The make:view command

## The basics
```bash
php artisan make:view index
```

The command above will create an empty `index.blade.php` file located at `resources/views/index.blade.php`. You may also use the dot-notation to create views inside subfolders:

```bash
php artisan make:view pages.index
```

This will create a view at `resources/views/pages/index.blade.php`. If the folder (in this case `pages`) already exists, it will simply create the file in there. 

## Options

### --extends

```bash
php artisan make:view index --extends=app
```

Creates a view (`index.blade.php`) with some pre-defined boilerplate in it. The created view will look like this:

```blade
@extends('app')

```

### --sections

```bash
php artisan make:view index --sections=content
```

Adds a ready-to-go section to the view:

```blade
@section('content')

@endsection
```

This option also accepts a comma-separated list of sections to create:

```bash
php artisan make:view index --sections=content,scripts
```

This will create 2 sections in the same file, one called `content` and another called `scripts`. This can be very useful in combination with the `--extends` option.

### --directory

```bash
php artisan make:view index --directory=some/path/
```

Here you can define the location of your views (defaults to `resources/views/`).

### --extension

```bash
php artisan make:view index --extension=html
```

Define a file extension to use (defaults to `.blade.php`).

### --resource

```bash
php artisan make:view products --resource
```

This command will give you a folder (`products`) with in it 4 views: `index.blade.php`, `show.blade.php`, `edit.blade.php` and `create.blade.php`.

### --verbs

```bash
php artisan make:view products --resource --verbs=index,show,edit
```

This option should be used in combination with the `--resource` option, as it will limit what files it creates.

## All together now!

Of course, you can mix and match these options however you want:

```bash
php artisan make:view pages.index --extends=app --sections=content,scripts,title
```

This command will create the following file at `resources/views/pages/index.blade.php`:

```blade
@extends('app')

@section('content')

@endsection

@section('scripts')

@endsection

@section('title')

@endsection

```

Pretty neat, huh?