#Checklist

* Make sure all tests succeed: `mvn test`
* Update version to current date in `pom.xml`
* Update the date to current date in `Description.props` in the following fields:
 * Version
 * Date
 * PackageURL
* All changes have been committed and pushed

#How to build package from source

The following command generates a package called collective-classification-2.0.0 in the dist directory:

    ant -f build_package.xml -Dpackage=collective-classification-2.0.0 clean make_package