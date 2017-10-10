# Customization
Possible changes to Germinate may range from basic formatting changes to the modification of existing content. The following sections contain detailed examples for the most common scenarios of extension. Each example consists of the necessary code and accompanying explanations.

## Customizing the Germinate theme
Germinate uses Bootstrap [Bootstrap](http://getbootstrap.com/) for its web interface. Bootstrap is one of the most popular open-source web front-end frameworks. It allows us to design Germinate in a consistent and user friendly way without a lot of customization.

Another advantage of Bootstrap is that you can use custom themes. The theme Germinate uses includes some minor changes from the default Bootstrap theme. If you would like to make changes to the way Germinate looks, you can easily customize the existing theme by uploading our custom `config.json` (located in the root directory of the source code) file to:

**https://getbootstrap.com/docs/3.3/customize/**

You can customize things like colors, fonts, font sizes and many more settings. Once you are happy with your changes, download the resulting files and include the content of `bootstrap.css` into the `custom.css` file that is part of your instance configuration files.

## Parametrization and Plural Forms
Instead of just returning static text from the properties files, Germinate is able to substitute place holders with parameters allowing for a dynamic usage of localization. One specific case of parameter usage is the case of plural forms. The text you want to display might differ based on the number of menus it should represent. As an example, consider the sentence: "I can see 3 trees". The sentence changes for just one tree: "I can see a tree". The method returning this text could look like this:

```java
String iSeeTrees(@PluralCount(DefaultRule_en.class) int number);
```

The annotation `@PluralCount` tells the method that the parameter called `number` is a countable variable. The associated properties entries could look like this:

```ini
iSeeTrees=I can see {0} trees.
iSeeTrees[one]=I can see a tree.
iSeeTrees[many]=I can see many trees.
```

As you can see, the plural form is handled by the first line, while the singular form is handled by the second line. A list of available plural forms can be seen in the table below. For more information, please refer to:

**http://www.gwtproject.org/doc/latest/DevGuideI18nPluralForms.html**

| Category | Rules | Examples |
|--:|---|---|
| zero | `x = 0` | 0 |
| one | `x = 1` | 1 |
| two | `x = 2` | 2 |
| few | `x mod 100` &isin; `{3, ..., 10}` | 3-10, 103-110, ... |
| many | `x mod 100` &isin; `{11, ..., 99}` | 11-99, 111-199, ... |
| other | Everything else | 100-102, 200-202, 11.68, ... |

Another case of parametrization is simple substitution. As an example we will create a method returning a welcome message for the user and the day of the week.

```java
String welcomeMessage(String username, String day);
```

The method is defined just the way a normal method taking two parameters would be defined. The localized entry in the properties file could look like this:

```ini
welcomeMessage=Hello {0}. Welcome to Germinate. Today is {1}.
```

Calling `welcomeMessage("Joe Bloggs", "Wednesday");` will result in "Hello Joe Bloggs. Welcome to Germinate. Today is Wednesday".

### Notes

 - It is possible to include HTML tags in the localized strings. Consequently, you can change the font style (size, bold, italic,...), add hyperlinks, include images, etc.
 - Use two single quotes instead of just one (\eg "It''s done" instead of "It's done").
 - The encoding of the properties files has to be UTF-8.

## Adding a new language
We have seen how to add content to existing languages in the previous section. Now we will show how to add a completely new language to the application. To ensure neutrality, we selected Switzerland and will use the language of Swiss German. 
The locale id of Swiss German is `de_CH`. The first part represents the language (`de` = Deutsch which is German for "German") and the second part represents the country (`CH` = Confoederatio Helvetica which is Latin for "Swiss Confederation").

Navigate to your configuration folder located at `instance-stuff/<project.name>` and create a new file called `Text_de_CH.properties`. Now copy the whole content of one of the fully translated other languages into this file and substitute all of the text with its appropriate translation.

Finally, open the file `instance-stuff/<project.name>/Germinate.gwt.xml` and add this line:

```xml
<extend-property name="locale" values="de_CH" />
```

After compiling and deploying the project, you should be able to select the new localization from the language selector at the top of the page.

### Notes
 - The default locale is determined by the browser settings. A fall-back solution can be specified by this entry in the `Germinate.gwt.xml` file:
```xml
<set-property-fallback name="locale" value="en_GB" />
```
 - Not all localization files have to be complete. If translations are missing, they will be substituted by their respective value from the default locale.

## Internationalized files and images
In some cases it may be necessary to supply a download file or image in more than just one language. We decided to adopt a concept called *resource qualifiers*. This concept is also used in the popular Android platform:

**https://developer.android.com/guide/topics/resources/providing-resources.html#AlternativeResources**

The main idea of this concept is to provide resources in alternate forms which will be used under certain circumstances. On Android one example of a resource qualifier are language and region. Valid examples are `de` for German resources or `en-rGB` for British English.

The advantage of this concept is that you only have to copy your files/images to the appropriate folder and the system will choose the correct file based on the current configuration. If a file does not exist in the folder for the current configuration, the system will fall back to the default file.

We adopted this idea for Germinate. We allow internationalization of files in the directories `download`, `data` and `res` (see Section [[Structure]] for details). To provide internationalized versions of your files, you need to create a new directory of the type you want to extend (e.g. `download`) and then append the locale separated by a dash. In the previous sections we used the local `de_CH` as an example. The internationalized download directory for this locale would have to be named `download-de_CH`. The structure within this directory has to be identical to the base-directory (`download`). Please note, that this concept only works if the files in the different directories have the same file name. Otherwise, Germinate won't be able to find them.

The result for the user is a seamless internationalization of all the content within Germinate. When changing the locale on the web interface, the server backend will serve the internationalized files for this locale, if available, and fall back to the default locale otherwise.

## Passing parameters via the URL
When Germinate is first loaded by the browser, it will parse the given URL parameters and save the respective parameters in the `ParameterStores`. As a result, you can create URLs that take the user to a specific page for a specific combination of parameters. As an example, the URL

**http://`<your_server>`:8080/`<project.name>`/?accessionId=1\#passport**

will take you to the passport page of Germinate showing the accession with id 1. Alternatively, the URL

**http://`<your_server>`:8080/`<project.name>`/?searchString=Baz\#search**

will show the search results for the given search string. Multiple parameters can be specified by combining them with an ampersand (`&`).

For security reasons, we only save valid parameters, i.e. parameters that are part of the enum `Parameter` (see Section [[Features]] for a list of them. Moreover, it is very important that the parameters are located **before** the fragment identifier (`#`).
