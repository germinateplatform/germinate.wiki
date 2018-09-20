# THIS IS THE CHANGELOG DOCUMENTATION FOR THE DEVELOPMENT BRANCH OF GERMINATE. FOR THE OFFICIAL DOCUMENTATION OF THE CURRENT RELEASE, PLEASE CHECK [[Version 3.5.0]]

# New in 'development'
- **CHG**: Simplified dataset service call, by moving an extra (optional) parameter into the filter object.
- **CHG**: Changed the name of the Equal operator to Like, because that's what it was doing in the first place, then added a new class Equal that actually checks for equality.
- **ADD**: Added Germinate, James Hutton Institute and ICS logo to the bottom of the about Germinate page.
- **CHG**: Converted the about Germinate page into the UiBinder framework.
- **CHG**: Slightly changed the trials template to have a dropdown box for the unit type. This change is backwards compatible, i.e. the importer code will still work with the old templates.
- **ADD**: Added horizontal version of the side menu logo to the login page to have the branding there as well.
- **ADD**: Added tooltips to points in the scatter matrix while maintaining the ability to select points with the rectangle.
- **CHG**: Slightly changed the way chart legends work. They now don't react to hover events anymore (other than showing a tooltip with the full name of the legend item), but rather work by clicking on them. Clicking on a legend item will toggle the item's visibility, i.e. making it easy to hide and show certain categories.
- **ADD**: Added two buttons to the legend that can be used to hide and show all categories. This is particularly useful if you want to look at a specific category. In that case you would hide them all first, then show the one you're interested in by clicking on it.
- **CHG**: Changed automatic scrolling on the groups page to only scroll if the user selected a group or if a new group is created. It won't automatically scroll to the details anymore when the page is revisited after having selected a group earlier.
- **CHG**: Changed icons and opacity levels on the new legend.
- **FIX**: Fixed an issue where the selection within the scatter matrix interfered with the show/hide functionality of the legend.
- **CHG**: Updated MySQL JDBC driver to version 8.0.12.
- **CHG**: Removed redundant lines from web.template.xml as they're already taken care of with annotations.
- **CHG**: Moved bootstrap-xxs.css further down the file to give it higher proprity.
- **FIX**: Fixed missing MlsStatus from MCPD import.
- **DEL**: Removed no longer required SQLServer JDBC driver.
- **CHG**: Changed table filter operators to now accurately reflect "equal" and "like" with the first looking for exact matches and the second searching for wildcard matches.
- **ADD**: Added like/equal selector to main search page.
- **CHG**: The Excel data importer now supports linking accessions to their countries of origin even if no specific location information is available. A location without lat/lng will be created to link the country and the accession.
- **ADD**: Added example files for a scatter plot.
- **ADD**: Added onClick behaviour to matrix charts.
- **ADD**: Added Passport page popup to scatter and matrix charts instead of redirecting to the page. This allows users to explore the passport data of a specific item without having to leave the page.

## Migrating from 3.6.0 to 'DEVELOPMENT':
 - Create a horizontal version version of the `logo.svg` in the `instance-stuff/<your-instance>/template` folder and save it as `logo-horizontal.svg` in the same folder.
- New translatable text has been added. The following properties can be changed in your `Text.properties` file and the according translation files:

```ini
operators.like=Like
column.maps.description=Map Description
menu.user.permissions=User permissions
page.user.groups.title=User groups
page.user.groups.text=<p>The table below shows the groups of users that are currently defined. You can add new groups, delete existing groups and add users to or remove users from groups.</p>
page.dataset.permissions.title=Dataset permissions
page.dataset.permissions.text=<p>The table below shows all available datasets. After selecting a dataset, you can define which user groups or individual users should have access to this dataset.</p>
column.user.username=Username
column.user.fullname=Full name
column.user.email=Email
column.user.institution=Institution
page.user.groups.add.user=Add user
page.dataset.permissions.dataset=Dataset
page.groups.current.members=Current group members
page.dataset.permissions.users.title=User permissions
page.dataset.permissions.groups.title=Group permissions
page.dataset.permissions.current.user.permissions=Current user permissions
page.dataset.permissions.current.group.permissions=Current group permissions
page.dataset.permissions.add.group=Add group
general.print=Print
general.save=Save
download.format.html=HTML
column.dataset.site.name=Location
column.dataset.country=Country
```

- Some translatable text has been changed. The following properties should be changed in your `Text.properties` file and the according translation files:

```ini
column.maps.name=Map Name
widget.table.filter.info=<b>Table filtering supports many different comparisons. ''Equal'' searches for exact matches, while ''Like'', by default, looks for matches starting or ending with the query, but also support the wildcard character ''%''.</b>
```