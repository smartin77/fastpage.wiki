# FastPage overview
FastPage is a simple templated PHP website based on PHP and FT library made by Cornel Alexa (Fast Template replacement).
Page content is stored only as text files and layout templates, that's mean you no need to use database.
Content files, templates and status messages can be translated.

Project is useful for very simple templated web pages powered by PHP.

# Usage
After you clone this project, first try to check config file "_config.inc.php" in the root of project.
You can setup there some variables for content folders, supported languages and so on.

# Templates
You can modify templates for your own usage. Used template page is just for demonstration purpose.

# FT PHP Library
FT library was created as replacement of PHP class FastTemplate.

## Usage
First you need to create new instance of FastTemplate class with path to templates folder

```php
$tpl = new FastTemplate('./tpl');
```

You have also define array with template files and their aliases

```php
$tpl->define(array(
	'layout_tpl' => '_main.tpl',
        'menu_left_tpl' => '_menu_left.tpl'
));
```

You can parse templates to output immediately

```php
$tpl->parse('MENU_LEFT_TPL', 'menu_left_tpl');
$tpl->parse('ALL', 'layout_tpl');
$tpl->FastPrint('ALL');
```
