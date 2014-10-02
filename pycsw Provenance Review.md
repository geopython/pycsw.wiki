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

Review [need link] to understand what a pycsw header is expected to look like, and examples of how we can fix common mistakes.

# <a name="manrev"></a>1. Manual Review

## <a name="source"></a>1a. Source Code

**/bin**

-   :question: 
    [https://github.com/geopython/pycsw/tree/master/bin](https://github.com/geopython/pycsw/tree/master/bin)

**/etc**

-   :grey_question: 
    [https://github.com/geopython/pycsw/tree/master/etc](https://github.com/geopython/pycsw/tree/master/etc)

**/pycsw**

-   :grey_question: 
    [https://github.com/geopython/pycsw/tree/master/pycsw](https://github.com/geopython/pycsw/tree/master/pycsw)

**/pycsw/formats**

-   :grey_question: 
    [https://github.com/geopython/pycsw/tree/master/pycsw/formats](https://github.com/geopython/pycsw/tree/master/pycsw/formats)

**/pycsw/plugins**

-   :grey_question: 
    [https://github.com/geopython/pycsw/tree/master/pycsw/plugins](https://github.com/geopython/pycsw/tree/master/pycsw/plugins)

**/pycsw/schemas**

-   :grey_question: 
    [https://github.com/geopython/pycsw/tree/master/pycsw/schemas](https://github.com/geopython/pycsw/tree/master/pycsw/schemas)


## <a name="docs"></a>1b. Documentation

Documentation is expected to be under a license such as Creative Commons
by Attribution:

-  

## <a name="data"></a>1c. Data

This is the data we distribute, we want to ensure we have obtained
permission

# <a name="autorev"></a>2. Automated Review

The manual review should be backed up with an automated QA check.

**Searches Used**

# <a name="copyhold"></a>3. Copyright Holders

This is a list compiled through the Provenance Review, of all copyright holders listed in the source files.
This list is of essentially everyone who would need to agree to relicense the project.

|**Copyright Holder**           | Component|
|--------------------|------------|
| Tom Kralidis    | /bin utilities |
| Angelos Tzotsos    | /bin utilities |
