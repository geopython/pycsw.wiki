**TABLE OF CONTENTS**
* [1. Manual Review](#manrev)
 * [1a.   Source](#source)
 * [1b.   Documentation](#docs)
 * [1c.   Data](#data)
* [2. Automated Review](#autorev)
* [3. Copyright Holders](#copyhold)

# About this Document

This is the pycsw code providence review, covering issues raised for each module
in pycsw, during the OSGeo Incubation process. The goal here is to check the file headers (fill them in if
needed) and confirm that the information is correct.  The associated ticket is [#275](../issues/275)

|**Key**           | Definition |
|--------------------|------------|
| :grey_question:    | not checked yet |
| :question:         |check in progress |
| :question: :heavy_exclamation_mark: | check is stuck, header or license requires developer attention |
| :white_check_mark: :heavy_check_mark: | checked, all clear |
| :white_check_mark: :heavy_exclamation_mark: | checked, warning (missing information) |
| :white_check_mark: :bangbang: | checked, fix me! requires developer attention |

A typical pycsw header can be found in https://github.com/geopython/pycsw/blob/master/bin/pycsw-admin.py#L1-L31

# <a name="manrev"></a>1. Manual Review

## <a name="source"></a>1a. Source Code

**/**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/](https://github.com/geopython/pycsw/tree/master/) - tomkralidis,kalxas

**/bin**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/bin](https://github.com/geopython/pycsw/tree/master/bin) - tomkralidis,kalxas

**/etc**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/etc](https://github.com/geopython/pycsw/tree/master/etc) - tomkralidis, kalxas

**/pycsw**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw](https://github.com/geopython/pycsw/tree/master/pycsw) - tomkralidis, kalxas

**/pycsw/formats**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/formats](https://github.com/geopython/pycsw/tree/master/pycsw/formats) - tomkralidis, kalxas

**/pycsw/plugins**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins](https://github.com/geopython/pycsw/tree/master/pycsw/plugins) - tomkralidis, kalxas

**/pycsw/plugins/outputschemas**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/outputschemas](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/outputschemas) - tomkralidis, kalxas

**/pycsw/plugins/profiles**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/profiles](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/profiles) - tomkralidis, kalxas

**/pycsw/plugins/profiles/apiso**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/profiles/apiso](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/profiles/apiso) - tomkralidis, kalxas

**/pycsw/plugins/profiles/ebrim**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/profiles/ebrim](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/profiles/ebrim) - tomkralidis, kalxas

**/pycsw/plugins/repository**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/repository](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/repository) - tomkralidis, kalxas

**/pycsw/plugins/repository/geonode**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/repository/geonode](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/repository/geonode) - tomkralidis, kalxas

**/pycsw/plugins/repository/odc**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins/repository/odc](https://github.com/geopython/pycsw/tree/master/pycsw/plugins/repository/odc) - tomkralidis, kalxas

## <a name="docs"></a>1b. Documentation

Documentation is expected to be under a license such as Creative Commons
by Attribution:

- Docs are in https://github.com/geopython/pycsw/tree/master/docs
- under licensed under a Creative Commons Attribution 4.0 International License: https://github.com/geopython/pycsw/blob/master/docs/conf.py#L45

## <a name="data"></a>1c. Data

This is the data we distribute, we want to ensure we have obtained
permission.  The priority is the data bundled with our application.

**/tests/suites/cite/data**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/blob/master/tests/suites/cite/data/README.txt](https://github.com/geopython/pycsw/blob/master/tests/suites/cite/data/README.txt) - tomkralidis, kalxas

**/tests/suites/apiso/data**

-   :white_check_mark: :heavy_check_mark:
    [https://github.com/geopython/pycsw/blob/master/tests/suites/apiso/data/README.txt](https://github.com/geopython/pycsw/blob/master/tests/suites/apiso/data/README.txt) - tomkralidis, kalxas

# <a name="autorev"></a>2. Automated Review

The manual review should be backed up with an automated QA check.

**Searches Used**
```bash
# find all code files
find . -type f -name "*.py" | grep -v "./docs"
# find all code files that do not have copyright assigned
find . -name "*.py" | grep -v "./docs" | grep -v "./tests" | xargs egrep -L -i -H '(.+)Copyright \(c\) 2015 (.+)'
```

# <a name="copyhold"></a>3. Copyright Holders

This is a list compiled through the Provenance Review, of all copyright holders listed in the source files.
This list is of essentially everyone who would need to agree to relicense the project.

|**Copyright Holder**           | Component|
|--------------------|------------|
| [Tom Kralidis](https://github.com/tomkralidis)   | Overall |
| [Angelos Tzotsos](https://github.com/kalxas)   | INSPIRE, APISO profiles, Packaging |
| [Adam Hinz](https://github.com/ahinz)   | WSGI/Server Deployment |


