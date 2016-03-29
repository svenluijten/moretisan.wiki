# The MakeView component

This component lets you easily create views with a simple and human readable API.

## The basics
```bash
php artisan make:view index
```

This will create an empty `index.blade.php` located at `resources/views/index.blade.php`. You may also use the dot-notation to create views inside subfolders:

```bash
php artisan make:view pages.index
```

This will create a view at `resources/views/pages/index.blade.php`.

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

Adds a ready-to-go section to the view.

```blade
@section('content')

@endsection
```

**Note:** This option also accepts a comma-separated list of sections to create.

### --directory

```bash
php artisan make:view index --directory=some/path/
```

Here you can define the location of your views (defaults to `/resources/views`).

### --extension

```bash
php artisan make:view index --extension=html
```

Define a file extension to use (defaults to `.blade.php`).

## All together now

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