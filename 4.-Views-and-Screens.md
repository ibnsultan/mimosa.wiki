Views allow you to separate your logic from your presentation layer instead of mixing them in a single file. This allows you to easily change the look and feel of your application without having to change any of your logic.

In Mimosa, we refer to our `views` as `screens` as they work in collections, This collection contains several sub-views and a components file, let's say we want to work with the `users` screen the directory structure would be as follows

```
📁 views/MyScreen
├── ⚛️ Components.blade.jsx
├── 🐘 Main.blade.php
├── 🐘 OtherFiles.blade.php
└── #️⃣ Styleshee.blade.css
```

`Components.blade.jsx`

This file contains reusable components for our views, it will automatically be included while rendering, and the syntax used in the Components is Javascript's

`Main.blade.php`

This is the default file that's found inside the screen by default and it's the entry point it's like the index file, it will automatically be loaded when calling a screen but the page of the screen is not defined.

The general structure of the screen views is as follows, the jsx section is where you reuse the components declared in the `Component` file or the `globalComponent` file that's located in `view\Layouts`

```
@extends('layouts.app')
@section('jsx')

    <Header></Header>
    
    <SampleComponent
        title='{{$title}}'
        description='{{$description}}' />

@endsection
```

To create a new screen execute the command below, In the process of execution you will be promted if you'd like to have a controller and a route generated to be used with this screen

```
php mimic screen:create <screenName>
```

To call your screen use the function render

```php
// loads: ScreenName/Main.blade.php
render('ScreenName');

// loads: ScreenName/MySpecificPage.blade.php + all screen components
render('ScreenName@MySpecificPage');

// loads: ScreenName/MySpecificPage.blade.php only with no screen components
render('ScreenName.MySpecificPage');
```