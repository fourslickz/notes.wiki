Create a helpers.php file in your app folder and load it up with composer:
```
"autoload": {
    "classmap": [
        ...
    ],
    "psr-4": {
        "App\\": "app/"
    },
    "files": [
        "app/helpers.php" // <---- ADD THIS
    ]
},
```

***

After adding that to your composer.json file, run the following command:
```
composer dump-autoload
```