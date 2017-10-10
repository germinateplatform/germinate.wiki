# Structure

In this section, we will explain the structure of the Germinate project. This includes the folder structure of the Git?Hub project as well as the structure of the deployed product. Afterwards we will provide information about the structure of the database itself.

## GitHub project

[[images/structure-project.png]]

The actual GitHub project of Germinate is structured as shown in the figure above. The left tree shows the overall structure of the whole project whereas the right tree shows the structure of the files and folders related to the web side of things.

### Project structure
Germinate is designed to allow custom look and feel for different projects. This means you are able to have multiple configurations of Germinate, each tailored specifically for the special needs of the individual projects. As an example we show the structure of the project `your-project` which in reality would be named after your project.

There are several sub-directories. The `apps` directory includes external applications that ship with Germinate. In this example, we include an application called `some-app`. The "data" directory contains raw data files that are used during the export processes. The `download` directory contains all the data files that you want to provide as downloads on Germinate. Those can include images for the gallery, pdfs, etc. The `download-de_DE` directory contains internationalized versions of the files found in `download`. See Section [[Customization]] for further details. The "i18n" directory contains the internationalization property files for Germinate. The `res` folder can be used to host several files that are used as resources. The content of this folder is copied to the server and accessible from the server side code. In this example we have an R file that is used on the server to generate a dendrogram.

Finally, the `template` folder contains custom styling files for your individual instance of Germinate. Those include custom logos, custom css, custom html, custom JavaScript libraries, custom parallax images, fonts, a favicon, etc.

The other files in your project folder are the most important ones. They define how Germinate works. We'll give a detailed description of each file below.

#### `config.properties`
`config.properties` is the file you have already read about in Section [[Configuration]]. It is used to define how to connect to the database, where to find Flapjack and R, which title to use for Germinate and so on.

#### `Germinate.gwt.xml`
`Germinate.gwt.xml` is a very technical file. It should be left alone unless you have a good working knowledge of the GWT Web Toolkit. There is, however, one thing in here that is easily to configure which are the supported languages.

An example of the internationalization properties can be found below:

```xml
<!-- Internationalizations -->
<extend-property name="locale" values="en_GB" />
<extend-property name="locale" values="de_DE" />
<set-property-fallback name="locale" value="en_GB" />
```

The `extend-property` entries list the supported language, or more exact, the locales. In this case, we support German and British English. You can add any locale you want to this file as long as you also provide a language properties file of the form `Text_xx_XX.properties`.

The `set-property-fallback` entry defines the default locale as well as the locale that is used if an unsupported locale is requested. It has to be one of the previously defined locales. In this case we use British English.

#### web.xml
Every Java web developer will be familiar with this file. We will give a short explanation of the content here.
```xml
<display-name>Germinate Template Database</display-name>

<!-- LISTENERS -->
<listener>
	<listener-class>jhi.germinate.server.util.ApplicationListener</listener-class>
</listener>

<!-- Default page to serve -->
<welcome-file-list>
	<welcome-file>germinate.jsp</welcome-file>
</welcome-file-list>

<!-- CUSTOM ERROR PAGES -->
<error-page>
    <error-code>404</error-code>
    <location>/error/error.jsp</location>
</error-page>
```

The code above shows part of the template file. `welcome-file` is the default file that is served to the browser on the first visit. The `error-page` entries define the error pages that Germinate will take care of. All other error pages are handled by Tomcat instead.

### Web structure
The most important file in this structure is `germinate.jsp`. This file contains the basic web skeleton of the website, i.e. the overall structure. In this file, you should define external JavaScript files and external css files you want to load in addition to the already contained ones. \`germinate-css.jsp` contains the custom Germinate style sheet. Most of what you find in this file takes care of how the content of the page looks.

As you might already have notices, both files are not typical `.css` files, but rather `.jsp` files. However, the first line in all of these files lets the browser know, that in fact they are css stylesheets. The reason for using jsp instead is based on the fact, that we have access to the `PropertyReader` in the jsp files. This allows us to get properties from the server and change the stylesheets before they are sent to the browser.

As mentioned earlier, you can simply add external css and js files to Germinate. There are predestined folders for these here as well. The Germinate folder is created by Ant when you compile the project. It contains all the JavaScript source files that are generated and served to the browser. You don't need to worry about this folder at all. The `error` folder contains resources for the error pages. At the moment Germinate provides humorous error pages for the most common errors: 404, 403 and 401. Feel free to add further error pages.

Finally, the `WEB-INF` folder should look familiar to every web developer. It contains the libraries (in form of `.jar` files that are necessary to run Germinate` on the server as well as the compiled Java source.

## Database
We moved the documentation of the database to an online resource. You can find an overview of all the tables with detailed descriptions at the following location:

**https://ics.hutton.ac.uk/resources/germinate/model/germinate_3_3_2/**