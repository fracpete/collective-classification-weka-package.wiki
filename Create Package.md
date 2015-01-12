#Checklist

* Make sure all tests succeed: `mvn test`
* Update version to current date in `pom.xml`
* Update the date to current date in `Description.props` in the following fields:
 * Version
 * Date
 * PackageURL
* All changes have been committed and pushed

#Build package from source

The following command generates a package called `collective-classification-2015.1.13` in the `dist` directory:

    ant -f build_package.xml -Dpackage=collective-classification-2015.1.13 clean make_package

#Create release
* Create new release tag with current date, eg `v2015.1.13`
* Add changelog
* Upload previously generated zip archive in `dist` directory
* Release