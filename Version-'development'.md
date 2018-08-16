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

## Migrating from 3.6.0 to 'DEVELOPMENT':
 - Create a horizontal version version of the `logo.svg` in the `instance-stuff/<your-instance>/template` folder and save it as `logo-horizontal.svg` in the same folder.
- New translatable text has been added. The following properties can be changed in your `Text.properties` file and the according translation files:

```ini
operators.like=Like
```

- Some translatable text has been changed. The following properties should be changed in your `Text.properties` file and the according translation files:

```ini
widget.table.filter.info=<b>Table filtering supports many different comparisons. ''Equal'' searches for exact matches, while ''Like'', by default, looks for matches starting or ending with the query, but also support the wildcard character ''%''.</b>
```