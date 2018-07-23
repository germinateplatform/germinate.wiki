# THIS IS THE CHANGELOG DOCUMENTATION FOR THE DEVELOPMENT BRANCH OF GERMINATE. FOR THE OFFICIAL DOCUMENTATION OF THE CURRENT RELEASE, PLEASE CHECK [[Version 3.5.0]]

# New in 'development'
- **CHG**: Simplified dataset service call, by moving an extra (optional) parameter into the filter object.
- **CHG**: Changed the name of the Equal operator to Like, because that's what it was doing in the first place, then added a new class Equal that actually checks for equality.
- **ADD**: Added Germinate, James Hutton Institute and ICS logo to the bottom of the about Germinate page.
- **CHG**: Converted the about Germinate page into the UiBinder framework.
- **CHG**: Slightly changed the trials template to have a dropdown box for the unit type. This change is backwards compatible, i.e. the importer code will still work with the old templates.
- **ADD**: Added horizontal version of the side menu logo to the login page to have the branding there as well.
- **ADD**: Added tooltips to points in the scatter matrix while maintaining the ability to select points with the rectangle.

## Migrating from 3.6.0 to 'DEVELOPMENT':
 - Create a horizontal version version of the `logo.svg` in the `instance-stuff/<your-instance>/template` folder and save it as `logo-horizontal.svg` in the same folder.