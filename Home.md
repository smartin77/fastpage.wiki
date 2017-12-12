# FastPage overview
FastPage is a simple templated `PHP` website based on PHP and `FT` library made by `Cornel Alexa` (`FastTemplate` replacement).
Page content is stored only as text files and layout templates, that's mean you no need to use database.
Content files, templates and status messages can be translated.

Project is useful for very simple templated web pages powered by PHP.

# Usage
After you clone this project, first try to check config file `_config.inc.php` in the root of project.
You can setup there some variables for content folders, supported languages and so on.

# Templates
You can modify templates for your own usage. Used template page is just for demonstration purpose.

# FT PHP Library
FT library was created as replacement of PHP class `FastTemplate`.

## Usage
First you need to create new instance of `FastTemplate` class with path to templates folder. Templates are HTML `layout` fragments of your web page (with file extension `tpl` - you can use other extension).

### Initialization
First you need to initialize new instance of template object. FastPage loads templates from different folder for each supported language.

```php
$tpl = new FastTemplate('./tpl/en/');
```

### A defining teplates
You have also define array with template files and their aliases

```php
$tpl->define(array(
	'layout_tpl' => '_main.tpl',
        'menu_left_tpl' => '_menu_left.tpl'
));
```

### Parse templates to output

```php
$tpl->parse('MENU_LEFT_TPL', 'menu_left_tpl');
$tpl->parse('ALL', 'layout_tpl');
$tpl->FastPrint('ALL');
```
We are parsing templates in reverse order as they are used, so we are going first to parse left side menu and then rest of web page layout.

Finally we parse main layout template and then its ready to print `ALL` to output. Simple `echo` with all the content.

### Insert template to other template
When you have template of main layout (a HTML) file you can use curly brackets with template alias inside HTML source code on desired place where should be template parsed.

```html
<!DOCTYPE html>
<html >
  <head>
    Page title
  <head>

  <body>
    <div class="left">
      {MENU_LEFT_TPL}
    </div>

    <div class="right">
      {MAIN_CONTENT_TPL}
    </div>
  <body>
</html>
```

### Fetching template content
Content of each parsed template can be get as `string` using  `$tpl->fetch()`. You can do further processing and then write to output or do something else.

```php
$tpl->parse('ARTICLE_TPL', 'article_tpl');

$article = $tpl->fetch('ARTICLE_TPL');

echo htmlspecialchars($article);
```

### Templates and Content files
Templates are stored in folders for each supported language. `FastPage` then loads template from particular folder depended on selected language.

Web content files are stored in one folder with extension `htt` (you can use other). Content files are HTML fragments mostly with articles, forms or other parts of web page.

# Content translation
Content files have also language suffix (for example `contact.en.htt`)
