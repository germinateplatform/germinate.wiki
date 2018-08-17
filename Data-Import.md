# Data Import
We realize that the task of importing data into a database as complex as Germinate may be overwhelming at first. This is why we try to come up with tools that make this process simpler and faster. In this section, we will highlight some of the possible ways you might want to use to import your data into the Germinate database.

## Germinate Daim
There are several ways to import data into Germinate. Some people may prefer to write their own scripts to import the data whereas others may prefer database management tools like [Navicat](https://www.navicat.com/en/) or [MySQL Workbench] (https://www.mysql.com/products/workbench/).

However, we believe that we can make the import process even easier and so we developed a Java based desktop application to aid in the upload of experimental datasets into Germinate. The aim of this tool is to simplify the process of entering data into the system. *Germinate Daim* allows permitted MySQL system users to upload data in text file format into a specified Germinate installation. We have also included tools to revert the most recent change should any problems arise in the data upload process.

Germinate Daim can be downloaded here:

**https://ics.hutton.ac.uk/germinate-daim/**

[[images/germinate-daim-mapping.png]]

The figure above shows the main GUI of Germinate Daim with an example mapping. The current tab is used to import data from a text file with the name `locations2-to-import.txt` into the database table `locations`. Each row represents a mapping between column of the input file and column of the database. Germinate Daim is aware of the data types of the database columns and provides functionality to accommodate dates, number formats and foreign keys. 

The first row of the mapping maps `AccentCity` to `site_name`. This is the name of the site. The fourth row maps `Country` (which is a 3-digit country code) to `country_id`. Germinate Daim knows that `country_id` is a foreign key column and requests the user to define a lookup table and column. This lookup is used to find the foreign id based on the value in the `Column` column.

As an example, let's assume the lookup table is `countries` and the lookup column is `country_code3` and the value in the column `Country` is "GBR". Germinate Daim will then query the database and determine the id of the country with the 3-digit code "GBR" (which is the United Kingdom) and use this id instead of the actual value.

In addition you can define a number format (or to be exact, a locale) for decimal columns. This format is used to parse your input data before inserting it into the database.

Finally, you can define date formats for columns that represent dates. As an example, let's say your input data is in the form `dd/MM/yyyy` (2-digit day, 2-digit month, 4-digit year). Germinate Daim will then parse your dates before inserting them into the database. This is necessary, since the database uses its own date format which may differ from the format you used for your data.

After you imported your data, you might realize that your mapping was incorrect. Germinate Daim can undo the most recent import step with one click of a button, to allow you to do your work without worrying that you might mess up the database. If you want to be on the safe side, you can still take a backup of the whole database with your favourite database management tool.

### Germinate Data Templates
Over the years we have learned that people really like Microsoft Excel and that most of the data is stored in Excel spreadsheet before it goes into Germinate. To make the best use of this fact, we decided to design Excel data templates that specify exactly how your data needs to be formatted for Germinate to import it automatically.

The `datatemplates` folder in the Germinate source code contains templates for genotypic data, germplasm passport data, pedigree information and trials data. Each of the files contains detailed information about how we require the data to be formatted.

#### Command line
All data templates need to be imported using the command line and the Germinate code base. Please get the code from GitHub and compile it using the Ant target `build-importer-jar`.

To run the importer code from the command line (**Make sure the `.jar` file is located in the root directory of the Germinate source code**), please use the following as the basis for all the import commands:

```bash
java -cp germinate-importer.jar IMPORTER
     -i=FILE
     -s=SERVERHOST
     -d=DATABASENAME
     -u=DATABASEUSER
     -p=DATABASEPASSWORD
     -r=READER
```

`IMPORTER`, `FILE` and `READER` will vary depending on which data you want to import.

#### Passport data
The data template for passport data is based on the [Multi-Crop Passport Descriptors](https://www.bioversityinternational.org/e-library/publications/detail/faobioversity-multi-crop-passport-descriptors-v21-mcpd-v21/) defined by the FAO. Please refer to their document for guidelines on how to use each field.

Run the base command with these parameters:
```bash
jhi.germinate.util.importer.mcpd.McpdImporter
     -i="/absolute/path/to/germplasm-mcpd.xlsx"
     -r=jhi.germinate.util.importer.mcpd.ExcelMcpdReader
```

Where `jhi.germinate.util.importer.mcpd.McpdImporter` is the `IMPORTER`.

#### Trials data
The phenotypic data template is the most complex data template. It contains multiple tabs that deal with information about the dataset metadata, collaborators, locations, phenotypes, phenotype values and recording dates.

- The "METADATA" tab corresponds to the Dublin Core Metadata Element Set (see section below), so please refer to their documentation for guidance.
- The "LOCATION" tab can be used to specify the location at which this experiment has been conducted.
- The "COLLABORATORS" tab should be used to acknowledge everyone who has contributed to this dataset.
- The other tabs all have examples that should illustrate how to use them.

Run the base command with these parameters:
```bash
jhi.germinate.util.importer.phenotype.PhenotypeDataImporter
     -i="/absolute/path/to/trials-data.xlsx"
     -r=jhi.germinate.util.importer.phenotype.ExcelPhenotypeDataReader
```

Where `jhi.germinate.util.importer.phenotype.PhenotypeDataImporter` is the `IMPORTER`.

#### Compound data
The compound data template is similarly complex to the trials data template. It contains multiple tabs that deal with information about the dataset metadata, collaborators, locations, compounds, compound values and recording dates.

- The "METADATA" tab corresponds to the Dublin Core Metadata Element Set (see section below), so please refer to their documentation for guidance.
- The "LOCATION" tab can be used to specify the location at which this experiment has been conducted.
- The "COLLABORATORS" tab should be used to acknowledge everyone who has contributed to this dataset.
- The other tabs all have examples that should illustrate how to use them.

Run the base command with these parameters:
```bash
jhi.germinate.util.importer.compound.CompoundDataImporter
     -i="/absolute/path/to/compound-data.xlsx"
     -r=jhi.germinate.util.importer.phenotype.ExcelCompoundDataReader
```

Where `jhi.germinate.util.importer.compound.CompoundDataImporter` is the `IMPORTER`.

#### Genotypic data
- The "METADATA" tab corresponds to the Dublin Core Metadata Element Set (see section below), so please refer to their documentation for guidance. There are some additional fields below the dublin core that can be used. Their definition should explain what their purpose is.
- The "LOCATION" tab can be used to specify the location at which this experiment has been conducted.
- The "COLLABORATORS" tab should be used to acknowledge everyone who has contributed to this dataset.
- The data tab has an example that should illustrate how to use it.

Run the base command with these parameters:
```bash
jhi.germinate.util.importer.genotype.ExcelGenotypeDataImporter
     -i="/absolute/path/to/allele-calls.xlsx"
     -r=jhi.germinate.util.importer.genotype.ExcelGenotypeDataReader
```

Where `jhi.germinate.util.importer.genotype.ExcelGenotypeDataImporter` is the `IMPORTER`.

Or for files with large number of markers, please store your data in the same format as the `DATA` tab in a tab-separated text file and run this command:

Run the base command with these parameters:
```bash
jhi.germinate.util.importer.genotype.TabDelimitedGenotypeDataImporter
     -i="/absolute/path/to/allele-calls.txt"
     -r=jhi.germinate.util.importer.genotype.TabDelimitedGenotypeDataReader
```

Where `jhi.germinate.util.importer.genotype.TabDelimitedGenotypeDataImporter` is the `IMPORTER`.

## Data Standards

### Dublin Core
Germinate supports the [Dublin Core Metadata Element Set](http://dublincore.org/documents/dces/) of 15 core terms. These can be associated with a dataset by using the json column `datasets.dublin_core`. Each element of the set is optional, so can either be set to `null` or left out of it is not required. All elements are arrays, so that multiple values are possible for each key. An example can be seen below:

```json
{
	"title": ["An amateur's guide to roasting Unicorns."],
	"subject": ["Unicorns", "Roasting", "Guide"],
	"description": ["Illustrated guide to roasting unicorns. Includes detailed information about the habitat of unicorns and the best way to roast them."],
	"type": ["Text", "Images"],
	"source": ["Deepest depths of a weird mind"],
	"relation": null,
	"coverage": ["2000-2017"],
	"creator": ["Raubach, Sebastian"],
	"publisher": ["The James Hutton Institute"],
	"contributor": ["Raubach, Sebastian", "Shaw, Paul"],
	"rights": ["Access limited to everyone except the creator."],
	"date": ["2017-09-28"],
	"format": ["text/plain"],
	"identifier": ["1223-45567-8998"],
	"language": ["English", "German"]
}