# Configuration

This section will highlight some of the configurations of Germinate. The configurations are stored in the file `instance-stuff/<your instance>/config.properties`. Currently the following settings are available:

```ini
Germinate.Database.Username=<username for the database>
Germinate.Database.Password=<password for the database

Germinate.Database.Server=<server of the germinate database>
Germinate.Database.Name=<name of the germinate database>
Germinate.Database.Port=<port for database connection>

Gatekeeper.URL=<base url of gatekeeper>
Gatekeeper.Database.Server=<server of the gatekeeper database>
Gatekeeper.Database.Name=<name of the gatekeeper database>
Gatekeeper.Database.Port=<port for database connection>

Gatekeeper.BCrypt.Rounds=<number of rounds for the bcrypt hashing algorithm>
Gatekeeper.Registration.Enabled=<allow user registration?>
Gatekeeper.Registration.Needs.Approval=<user registration needs manual approval?>

Germinate.UseAuthentication=<users have to log in to see data?>
Germinate.CookieLifespanMinutes=<the lifespan of cookies in minutes>
Germinate.Debug=<enable to see sql queries run on the server>
Germinate.KeepTemporaryFileForHours=<how long should temporary files be kept?>
Germinate.UploadSizeLimitMB=<file size limit of uploads in MB>
Germinate.AvailablePages=<list of comma separated pages that are available for this instance of germinate>

Germinate.ShowHomeOnLogin=<show the content of the home page on the login page as well?>

Germinate.Server.Logging.Enabled=<should exceptions be logged on the server?>

Germinate.IsUnderMaintenance=<is the server under maintenance?>

Germinate.IsReadOnly=<is the database in read-only mode?>

Germinate.ExternalDataFolder=<optional external data directory outside tomcat>

Germinate.HideIdColumns=<should internal id columns be hidden from tables?>

Germinate.Gallery.Images.Per.Page=<determines the number of images per page>

GoogleAnalytics.Enabled=<should google analytics be enabled?>
GoogleAnalytics.TrackingId=<the google analytics tracking id>

Germinate.Download.Tracking.Enabled=<should download events be tracked?>

CookieNotifier.Enabled=<should the cookie notifier for EU cookie law be enabled?>

Germinate.Build.Additional.Locales=<any additional locales that you would like to support>

Germinate.Template.CustomMenu=<the custom menu structure in XML format>

Germinate.Template.CategoricalColors=<colors used for some of the charts>
Germinate.Template.GradientColors=<colors used for the gradients>
Germinate.Template.Social.ShowFacebook=<show facebook share button?>
Germinate.Template.Social.ShowTwitter=<show twitter share button?>
Germinate.Template.Social.ShowGooglePlus=<show google+ share button?>
Germinate.Template.Logo.Contains.Link=<does the svg logo contain links?>
Germinate.Template.Show.Parallax.Banner=<show parallax image banner?>

Germinate.Template.EmailAddress=<contact email email address>
Germinate.Template.Marked.Accessions.Url=<url template to redirect user with marked accessions>

Germinate.Template.Title=<title of the germinate instance>
Germinate.Template.DatabaseName=<name of the germinate instance>
Germinate.Template.TwitterLink=<twitter link>

Path.Java=<path to the java installation>
Path.R=<path to the r installation>
```

All items starting with `Germinate.Database` have already been discussed in Section [[Setup]]. Items starting with `Gatekeeper.Database` can be configured analogously.

We will now explain the meaning and possible settings of all the items. Non-optional properties are marked with "&deg;" whereas "*" marks properties that are non-optional if you want to use the associated functionality. Unmarked properties either have a default value after the type or aren't crucial for Germinate to work properly.

<dl>
<dt><code>Germinate.Database.Username</code>&deg; [String]</dt><dd>The MySQL username used for the Germinate database.</dd>
<dt><code>Germinate.Database.Password</code>* [String]</dt><dd>The MySQL password associated with the username.</dd>
<dt><code>Germinate.Database.Server</code>&deg; [String]</dt><dd>The server MySQL is running on.</dd>
<dt><code>Germinate.Database.Name</code>&deg; [String]</dt><dd>The name of the database.</dd>
<dt><code>Germinate.Database.Port</code>* [x &isin; {0, ..., 49151}]</dt><dd>The port number to use for the database connection.</dd>
<dt><code>Gatekeeper.URL</code>* [URL]</dt><dd>The URL of Gatekeeper. This is required if the registration feature is enabled. Refer to property <code>Germinate.Registration.Enabled</code> and Section [[Setup]].</dd>
<dt><code>Gatekeeper.Database.Server</code>* [String]</dt><dd>The server MySQL is running on.</dd>
<dt><code>Gatekeeper.Database.Name</code>* [String]</dt><dd>The name of the Gatekeeper database..</dd>
<dt><code>Gatekeeper.Database.Port</code>* [x &isin; {0, ..., 49151}]</dt><dd>The port number to use for the database connection.</dd>
<dt><code>Gatekeeper.BCrypt.Rounds</code> [x &isin; {4, ..., 10}], default: 10</dt><dd>Gatekeeper uses BCrypt to hash passwords. The number of rounds determines how long the hashing will take. A larger number will make it harder to use brute-force to find the password, but at the same time it will influence how long users will have to wait for their password to be verified. The default is a value of <code><b>10</b></code> which results in <code>2^10</code> rounds. Increasing this to <code>11</code> will <b>double the runtime</b> to <code>2^11</code>.</dd>
<dt><code>Gatekeeper.Registration.Enabled</code> [true | false], default: <code>false</code></dt><dd>Germinate and Gatekeeper support user registration. If this property is set to <code>true</code>, users will be able to register for access to your instance of Germinate. The registration will be accessible from the login page. See Section [[Features]] for more details.</dd>
<dt><code>Gatekeeper.Registration.Needs.Approval</code> [true | false], default: <code>true</code></dt><dd>If registration is enabled, there are two ways how users are approved for access to Germinate. If this property is set to <code>false</code>, users will automatically be approved and can start using Germinate right away. If this is not what you want, set this to <code>false</code> which will require you to approve requests manually through the Gatekeeper interface. Users will be notified with your decision via mail.</dd>
<dt><code>Germinate.UseAuthentication</code> [true | false], default: <code>false</code></dt><dd>If set to <code>true</code>, the user will have to log in using the credentials stored in Gatekeeper, otherwise no login procedure is required.</dd>
<dt><code>Germinate.CookieLifespanMinutes</code> [x &isin; N+], default: 1440</dt><dd>The lifespan of all cookies given in minutes.</dd>
<dt><code>Germinate.Debug</code> [true | false], default: <code>false</code></dt><dd>Set to <code>true</code> if you want to see the SQL queries that are run against the database on each page. This is very handy when debugging or searching for errors. However, this should <b>never</b> (!) be used in production use, since it exposes the database internals.</dd>
<dt><code>Germinate.KeepTemporaryFileForHours</code> [x &isin; N+], default: 24</dt><dd>The number of hours temporary files should be kept for. Temporary files are generated whenever the user wants to download parts of the database. They are kept locally at least for the given amount of hours and after this amount of time they will be deleted the next time a user requests any temporary file.</dd>
<dt><code>Germinate.UploadSizeLimitMB</code> [Float], default: 0.5</dt><dd>The file size limit of uploads in MB.</dd>
<dt><code>GoogleAnalytics.Enabled</code> [true | false], default: <code>false</code></dt><dd>Germinate supports Google Analytics. Page navigation as well as user interactions will be tracked if this property is set to <code>true</code>.</dd>
<dt><code>GoogleAnalytics.TrackingId</code>* [String]</dt><dd>The tracking id provided by Google Analytics.</dd>
<dt><code>Germinate.Download.Tracking.Enabled</code> [true | false], default: <code>false</code></dt><dd>Determines whether Germinate should track downloads of datasets internally. This includes, when Germinate operates without authentication, that users need to provide details about themselves before they can use a dataset. If authentication is enabled, we currently do not track this.</dd>
<dt><code>CookieNotifier.Enabled</code> [true | false], default: <code>false</code></dt><dd>In accordance with the EU Cookie Law we provide a notify banner at the bottom of the page that informs users that we use cookies. Set this to <code>false</code> to disable this banner.</dd>
<dt><code>Germinate.AvailablePages</code>&deg; [CSV]</dt><dd>Not all pages are useful for all instances of Germinate. List the names of those pages that should be available for this instance in a comma-separated fashion, e.g. <code>climate, megaEnvironments, gallery</code>.</dd>
<dt><code>Germinate.ShowHomeOnLogin</code> [true | false], default: <code>false</code></dt><dd>If set to <code>true</code>, the login page will show the content of the home page as well. If set to <code>false</code>, the login page will only contain the text fields for the username and password.</dd>
<dt><code>Germinate.Server.Logging.Enabled</code> [true | false], default: <code>true</code></dt><dd>If set to <code>true</code>, exceptions will be logged on the server side. Otherwise, they will only be forwarded to the client and the client decides what to do with them.</dd>
<dt><code>Germinate.IsUnderMaintenance</code> [true | false], default: <code>false</code></dt><dd>If set to <code>true</code>, the web interface will be completely disabled, just showing a notification that the system is under maintenance.</dd>
<dt><code>Germinate.IsReadOnly</code> [true | false], default: <code>false</code></dt><dd>If set to <code>true</code>, the web interface will not allow the user to perform changes to the database, i.e., the generation/modification of user-created content will be disabled.</dd>
<dt><code>Germinate.ExternalDataFolder</code>* [Path]</dt><dd>If this property is set, Germinate will use the given path to look for files like images, data files and external applications. If the property is not set, Germinate will use the internal folders. This option can be useful if your data is huge and you don't want to include it in the generated war file, but rather want to store it in a different location on the server. Make sure that Germinate has read and write access to this folder.</dd>
<dt><code>Germinate.HideIdColumns</code> [true | false], default: <code>false</code></dt><dd>If set to <code>true</code>, the internal id column will be hidden from all tables.</dd>
<dt><code>Germinate.Gallery.Images.Per.Page</code> [x &isin; N+], default: 12</dt><dd>This setting determines how many images are shown per page on the gallery page.</dd>
<dt><code>Germinate.Gallery.Make.Thumbnails.Square</code> [true | false], default: <code>false</code></dt><dd>If set to <code>true</code>, the automatically generated thumbnails of images will be square to keep a uniform look across all thumbnails. The default is <code>false</code> to keep it consistent with previous versions.</dd>
<dt><code>Germinate.Build.Additional.Locales</code>* [CSV]</dt><dd>A comma separated list of additional locales that you would like to support. See section [[Customization]] for more details.</dd>
<dt><code>Germinate.Template.CustomMenu</code>* [XML]</dt><dd>This allows you to customize the main menu of Germinate. Please consult Section <a href="#germinate-menu">Germinate Menu</a> for more details and an example.</dd>
<dt><code>Germinate.Template.CategoricalColors</code> [CSV(HEX)], default: <code>#1f77b4,#ff7f0e,#2ca02c,#d62728,#9467bd,#8c564b,#e377c2,#7f7f7f,#bcbd22,#17becf</code></dt><dd>A list of comma separated HEX color values (including the hash) that are used to color categories in some of the charts.</dd>
<dt><code>Germinate.Template.GradientColors</code> [CSV(HEX)], default: <code>#000000,#570000,#ff0000,#ffc800,#ffff00,#ffffff</code></dt><dd>A list of comma separated HEX color values (including the hash) that are used for gradients (low to high).</dd>
<dt><code>Germinate.Template.Social.ShowFacebook</code>[true | false], default: <code>false</code></dt><dd>Set to true if a Facebook share button should appear on the site.</dd>
<dt><code>Germinate.Template.Social.ShowTwitter</code>[true | false], default: <code>false</code></dt><dd>Set to true if a Twitter share button should appear on the site.</dd>
<dt><code>Germinate.Template.Social.ShowGooglePlus</code>[true | false], default: <code>false</code></dt><dd>Set to true if a Google+ share button should appear on the site.</dd>
<dt><code>Germinate.Template.Logo.Contains.Link</code> [true | false], default: <code>false</code></dt><dd>Set to <code>true</code> if the main website logo SVG file contains links. In that case, Germinate will disable the default logo link to "home" and prioritize the SVG-internal links.</dd>
<dt><code>Germinate.Template.Show.Parallax.Banner</code> [true | false], default: <code>true</code></dt><dd>Determines if the parallax scrolling image banner is shown at the top of selected pages or not.</dd>
<dt><code>Germinate.Template.EmailAddress</code>* [E-Mail]</dt><dd>The email address that will be displayed on the page as a contact address. Make sure that this is an email address only and nothing else.</dd>
<dt><code>Germinate.Template.Marked.Accessions.Url</code>* [URL]</dt><dd>This URL template (has to include <code>{{ids}}</code>) will be used to add a link to the marked accessions page that redirects the user to the given URL with <code>{{ids}}</code> replaced with a comma-separated list of the marked accessions.</dd>
<dt><code>Germinate.Template.Title</code> [String], default: "Germinate"</dt><dd>The text to show in the browser title.</dd>
<dt><code>Germinate.Template.DatabaseName</code> [String], default: "Germinate Database"</dt><dd>The text to show in the "featured banner" on the page.</dd>
<dt><code>Path.Java</code> [Path]</dt><dd>The path to the Java installation. This is optional, since Germinate can get it from the JVM it's running in. However, if required, Germinate can be pointed to a different Java version and will use this to run all internal Java calls.</dd>
<dt><code>Path.R</code>* [Path]</dt><dd>The path to the R installation.</dd>
</dl>

Any change to these properties will automatically be picked up by Germinate, i.e. no reload of the web interface on Tomcat is required.

There is also a configuration page directly in Germinate. This page is only visible to administrators and can be reached by going to:

**http://`Your web server`:8080/`project.name`/\#admin-config**

[[images/configuration-admin-config.png]]

An example of this page can be seen in the figure above.

## Germinate Menu<a name="custom-menu"></a>

Germinate uses a predefined menu structure by default. This default menu setup is based on what we think is a reasonable structure. However, even we are not infallible, so we decided to make the menu customizable.

We will now explain how you can define your own, custom menu structure and we will then give an example of how this can be used.

### Structure
The menu of Germinate can be defined in XML format. We will explain this format using the example below:

```xml
<menu>
	<item key="home" icon="mdi-home-outline">
		<label key="en_GB">Home</label>
		<label key="de_DE">Home</label>
	</item>
	<item key="category.data">
		<label key="en_GB">Data</label>
		<label key="de_DE">Daten</label>
		<item key="browse-accessions">
			<label key="en_GB">Accessions</label>
			<label key="de_DE">Muster</label>
		</item>
		<item key="category.molecular">
			<label key="en_GB">Molecular data</label>
			<label key="de_DE">Molekulare Daten</label>
			<item key="genotype-datasets">
				<label key="en_GB">Genotypes</label>
				<label key="de_DE">Genotypen</label>
			</item>
			<item key="map-details">
				<label key="en_GB">Maps</label>
				<label key="de_DE">Molekulare Karten</label>
			</item>
		</item>
	</item>
	<item key="category.environment">
		<label key="en_GB">Environment</label>
		<label key="de_DE">Umwelt</label>
		<item key="geographic-search">
			<label key="en_GB">Geographic search</label>
			<label key="de_DE">Geografische Suche</label>
		</item>
	</item>
</menu>
```

This will result in the following menu structures (English, then German):

 - Home
 - Data
   - Accessions
   - Molecular Data
     - Genotypes
     - Maps
 - Environment
   - Geographic search


 - Home
 - Daten
   - Muster
   - Molekulare Daten
     - Genotypen
     - Genetische Karten
 - Umwelt
   - Geographische Suche

We will now explain the individual elements of the XML file:

<dl>
<dt><code>menu</code></dt><dd>The root element of the XML file.</dd>
<dt><code>item</code></dt><dd>This is used for any menu element. This can either be a link to an actual page, or a submenu.</dd>
<dt><code>item key</code></dt><dd>If this item represents an actual Germinate page (cf. Section [[Features]]) then this has to be the name of the page. If this item is a sub-menu, then this has to be a unique id.</dd>
<dt><code>item icon</code></dt><dd>The icon that should be used for this menu item. It has to be one of the icons from https://materialdesignicons.com/. They are all prefixed with "<code>mdi-</code>". If no icon is provided, no icon will be shown.</dd>
<dt><code>label</code></dt><dd>Labels are used as the text content of the menu item, i.e. what the user will see. Every item has to provide this information for ALL of the supported languages (cf. Section [[Customization]]).</dd>
<dt><code>label key</code></dt><dd>The locale of the supported language.</dd>
</dl>