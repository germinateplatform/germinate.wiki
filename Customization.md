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

As you can see, the plural form is handled by the first line, while the singular form is handled by the second line. A list of available plural forms can be seen in the table below. For more information, please refer to \cite{GWTPluralForms}.

| Category | Rules | Examples |
|--:|---|---|
| zero |   |   |
| one |   |   |
| two |   |   |
| two |   |   |
| two |   |   |