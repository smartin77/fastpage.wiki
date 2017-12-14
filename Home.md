# FastPage overview
FastPage is a simple templated PHP website based on `PHP` and `FT` library made by `Cornel Alexa` (`FastTemplate` replacement).
Page content is stored only as text files and layout templates, that's mean you don't need to use database (`static` module).
Content files, templates and status messages can be translated.

Project is useful for very simple templated web pages powered by PHP.

# Usage
After you clone this project, first try to check config file `_config.inc.php` in the root of project.
You can setup there some variables for content folders, supported languages and so on.

# Templates
You can modify templates for your own usage. Used template page is just for demonstration purpose.

# FT PHP Library usage
FT library was designed as replacement of PHP class `FastTemplate`.
You need to create new instance of `FastTemplate` class with path to templates folder. Templates are HTML `layout` fragments of your web page (with file extension `tpl` - you can setup other extension in config file).
`FastPage` loads templates from particular folder for each supported language.

```php
$tpl = new FastTemplate('./tpl/en/');
```

### A defining teplates
You also have to define array with template files and their aliases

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

Finally we parse main layout template and then its ready to print `ALL` to output. A simple `echo` with all the content.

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

### Template variables
You can `assign` some strings as template variables and put them to the template.
Variable keys can be within range `([A-Z0-9_]+)`.

It will be better when you use as much descriptive keys as possible. FastPage uses key prefix `VAR_` for variables, `VAL_` for form values and suffix `_TPL` for templates.

```php
$tpl->assign("VAR_SAY_HELLO", "HELLO");
```
and then you can use those variables in template.

```html
<p>
  {VAR_SAY_HELLO}
</p>
```

#### Note
> Even if we are using keywords in curly bracket for templates and variables, these both are internally different types.

### Dynamic blocks
FT class can also use dynamic blocks, which are multiple template blocks inside other template.

Dynamic block starts as <!-- DBS: _block_name --> and ends <!-- DBE: _block_name --> with desired html code between these block definitions.

In template:

```html
<!DOCTYPE html>
<html>
  <head>
    Page title
  <head>

  <body>
    <table>
      <!-- DBS: table_row_tpl -->
      <tr>
        <td>{VAR_COL1}<td>
        <td>{VAR_COL2}<td>
        <td>{VAR_COL3}<td>
        <td>{VAR_COL4}<td>
      <tr>
      <!-- DBS: table_row_tpl -->
    </table>
  <body>
</html>
```

In PHP:

```php
$tpl->define(array('page_tpl', 'page.tpl'));

$tpl->define_dynamic('table_row_tpl', 'main_table_tpl');

for ($i=1;$i<=$row;$i++)
{
   $tpl->assign(VAR_COL1, $col1_val)
   $tpl->assign(VAR_COL2, $col2_val)
   $tpl->assign(VAR_COL3, $col3_val)
   $tpl->assign(VAR_COL4, $col4_val)

   $tpl->parse('TABLE_ROW_TPL', '.table_row_tpl');
}

$tpl->parse('ALL', 'page_tpl');
$tpl->FastPrint('ALL');
```

Where `table_row_tpl` is our dynamic template definition and `page_tpl` is the alias of template with main page. Using `dot` before template alias appends part of current block after previous.

All unparsed dynamic templates have to be cleared before main content will be parsed.

```php
$tpl->clear_dynamic('MAIN_CONTENT_TPL', $block_alias);
```

If you are going to build more complex page, you can store block aliases you want to clear into some array and then clear them all in cycle.

## Templates and Content files
FastPage templates are stored in folders for each supported language. `FastPage` then loads template from particular folder depended on selected language.

Web content files are stored in one folder with extension `htt` (you can use another extension). Content files are HTML fragments mostly with articles, forms or other parts of web page.

## Languages
Supported languages are set-up in config file `_config.inc.php` as `$locale` array.

For example:

```php
$locale[1]['code'] = "en";         // language code
$locale[1]['locale'] = "en_US";    // language locale
$locale[1]['name'] = "English";    // language name
```

Language code is used for differentiation of template localization.

First dimension of array is used as language ID.

## Content translation
Content files have also language code suffix (for example `contact.en.htt`). For defining one content for more languages use same file name with language suffix for all supported languages (for example: `contact.de.htt`, `contact.ru.htt`, `contact.sk.htt`).

Status messages are defined as arrays by language ID in file `_config_messages.inc.php`.

## Content attachments
For each content file you can use its own images, media, or other files. These are stored in  subfolders named as attachmet type inside content folders. Each content file has own subfolder inside its attachment type.

```
/content
   /static
      /file
         /_homepage
            about_us.pdf
         /article1
            pricelist.pdf
      /img
         /_homepage
            about_us.jpg
         /article1
            article_image1.jpg
            article_image2.jpg
            article_image3-en.jpg
            article_image3-de.jpg
            article_image3-sk.jpg
      /media
         /_homepage
            about_us.mp4
         /article1
            how_to_shop_with_us.mp4
      _homepage.en.htt
      _homepage.de.htt
      _homepage.sk.htt
      article1.en.htt
      article1.de.htt
      article1.sk.htt
```

Then you can easily put attachments inside content using their path substitution and their file names.

```html
<!DOCTYPE html>
<html >
  <head>
    Page title
  <head>

  <body>
    ...
    <img src="[IMG_SRC]article_image3-en.jpg">
    ...
    <a href="[FILE_SRC]pricelist.pdf">download file 'pricelist.pdf'</a>
    ...
    <video width="320" height="240" controls>
       <source src="[MEDIA_SRC]how_to_shop_with_us.mp4" type="video/mp4">
       Your browser does not support the video tag.
    </video>


  <body>
</html>
```

Attachment path substitutions will be replaced with their actual path on output.

## Try it out
A newly cloned project is actually working. Except of landing page, the only page works is the "Contact" with simple contact form, but you need to set-up `$_CFG['sys']['emlrecipients'][]` with at least one email recipient and email address of current web `$_CFG['sys']['emlweb']`  in `_config.inc.php`.
For `$_CFG['sys']['emlweb']` you can use default web email address such as `info@ourweb.com` or `web@ourweb.com`, but you can use email adres of specific person.
Further recipients can be set in `$_CFG['sys']['emlrecipients'][]`.

For debugging or monitoring purpose you can also use optional setting `$_CFG['sys']['emladmin']`. To this address will be sent a `BCC` of original email.

If you want to use more complex form, you need also to modify `static_forms.php` where is form processing with validation.
