The following are step by step instructions on how to package a release.

## Building the Release Packages

### Dependencies

1. Make sure ```requirements.txt``` has the latest stable versions.
```
$ vi requirements.txt
# edit/update
$ git commit -m 'update dependency versions' requirements.txt
$ git push origin master

2. Make sure `docs/en/docs/installation.rst`, section "System Requirements", versions align with the above step.
$ vi docs/en/docs/installation.rst
# edit/update
$ git commit -m 'update dependency versions in docs' docs/en/docs/installation.rst
$ git push origin master
```

### Source Code

1. Make sure the source builds and works locally, and the docs build with no errors
2. Make sure the source passes all OGC CITE tests (see [[OGC-CITE-Compliance]] for instructions) and unit tests (`cd tester && python run_tests.py http://localhost/pycsw/csw.py`)
3. Create a release tag against master:

* update trunk with `x.y.z` in the following files:
 * `VERSION.txt`
 * `pycsw/__init__.py:__version__`
 * `etc/dist/opensuse/pycsw.spec` <-- only if this is a final release
 * `etc/dist/osgeolive/install_pycsw.sh` <-- only if this is a final release
 * `etc/dist/debian/changelog` <-- only if this is a final release
 * `docs/en/docs/index.rst` <-- only if this is a final release
  * create a new directory on website (not in git) docs x.y.z and add link <-- only if this is a final release
* update `docs/en/download.rst` to set the current release URL to http://download.osgeo.org/pycsw-x.y.z.tar.gz and http://download.osgeo.org/pycsw-x.y.z.zip
* commit the above updates:

```
$ git commit -am 'update release version'
$ git push origin master
```

Release tags are in the format `x.y.z`

If releasing from master:

```
$ git tag -a x.y.z -m 'tagging x.y.z'
$ git push --tags
```

If releasing from a branch:

```
$ git checkout x.y
$ git tag -a x.y.z -m 'tagging x.y.z'
$ git push --tags
```
4. Export the package:

```
$ git archive --format=tar --prefix=pycsw-x.y.z x.y.z | (cd /tmp/ && tar xf -)
$ cd /tmp/pycsw-x.y.z/
```
5. Make the docs and generate `tester/index.html`:

```
$ docs/
$ make clean && make html
$ cd ../tester/
$ python ./gen_html.py > ./index.html
$ cd ..
```
6. Package the distribution:
```
$ tar cf pycsw-x.y.z.tar pycsw-x.y.z
$ gzip pycsw-x.y.z.tar
$ zip -r pycsw-x.y.z.zip pycsw-x.y.z
```
7. Copy `pycsw-x.y.z.tar.gz` and `pycsw-x.y.z.zip` to the download area on http://download.osgeo.org/

```
$ scp pycsw-x.y.z.tar.gz pycsw-x.y.z.zip $OSGEO_USERID@download.osgeo.org:/osgeo/download/pycsw
```
8. Refresh docs on public site:

```
$ cd /tmp/pycsw-x.y.z/docs/
$ make clean && make html
$ ./publish.sh
```

* if this is a final release, make a static directory for docs:

```
$ ssh $OSGEO_USERID@projects.osgeo.osuosl.org
...
$ mkdir /osgeo/pycsw/pycsw-web/docs/x.y.z

# use docs/publish.sh command to copy to /osgeo/pycsw/pycsw-web/docs/x.y.z/
$ scp -r build/html/en/* $USERID@projects.osgeo.osuosl.org:/osgeo/pycsw/pycsw-web/docs/x.y.z
```
9. Create a release branch if this is major release.

```
$ git branch x.y
$ git push origin x.y
```
10. If applicable (for final releases only, not beta or rc releases), update master with the development version to `x.y-dev` in the following files:
 * `VERSION.txt`
 * `pycsw/__init__.py:__version__`

...and then `git push origin master`

11.
Email announcement to:
 * pycsw-devel
 * OSGeo-discuss <-- only for final releases
 * slashgeo.org <-- only for final releases
 * freegis-list <-- only for final releases
 * If applicable (for final releases only, not beta or rc releases), add reference to announcement in `docs/en/announcements.inc`
 * Twitter
 * Google+

### Message Template

```

Subject: pycsw x.y.z released

The pycsw team announces the release of pycsw x.y.z. 

[High level overview of release]

pycsw is an OGC CSW server implementation written in Python.  pycsw implements clause 10 (HTTP protocol binding (Catalogue Services for 
the Web, CSW)) of the OpenGIS Catalogue Service Implementation Specification, version 2.0.2.

pycsw allows for the publishing and discovery of geospatial metadata.  Existing repositories of geospatial metadata can be exposed via  OGC:CSW 
2.0.2.  pycsw is Open Source, released under an MIT license, and runs on all major platforms (Windows, Linux, Mac OS X).

Source and binary downloads:
----------------------------

The source code is available at:

http://pycsw.org/download.html


Version x.y.z (YYYY-MM-DD):
---------------------------

[Bulleted list of enhancements / bug fixes]


Testers and developers are welcome.

The pycsw developer team.

http://pycsw.org/

```

12.
Update OSGeo-Live (for final releases only, not beta or rc releases):

* update pycsw files in http://trac.osgeo.org/osgeo/browser/livedvd/gisvm/trunk as appropriate:
* http://trac.osgeo.org/osgeo/browser/livedvd/gisvm/trunk/bin/install_pycsw.sh
* http://trac.osgeo.org/osgeo/browser/livedvd/gisvm/trunk/doc/en/overview/pycsw_overview.rst (images if required)
* http://trac.osgeo.org/osgeo/browser/livedvd/gisvm/trunk/doc/en/quickstart/pycsw_quickstart.rst (images if required)

13.
Update openSUSE packages (for final releases only, not beta or rc releases):

* Login to [Open Build Service](https://build.opensuse.org)
* Branch the pycsw package from [Application:Geo](https://build.opensuse.org/package/show?package=pycsw&project=Application%3AGeo) repository
* Replace the package [spec file](https://build.opensuse.org/package/view_file?file=pycsw.spec&package=pycsw&project=Application%3AGeo) with the updated `etc/dist/opensuse/pycsw.spec`
* Update the [changes file](https://build.opensuse.org/package/view_file?file=pycsw.changes&package=pycsw&project=Application%3AGeo)
* Upload the latest `pycsw-x.y.z.tar.gz` file
* Wait for the build results and make corrections to `etc/dist/opensuse/pycsw.spec` in case of failures or warnings.
* If successful submit a pull request to [Application:Geo](https://build.opensuse.org/project/show?project=Application%3AGeo)

14.
Update Ubuntu packages (for final releases only, not beta or rc releases):

* Login to [Launchpad](http://launchpad.net)
* Setup your account with OpenPGP and SSH keys in order to be able to sign off your changes.
* Update the debian installation files in `etc/dist/debian` using your name and e-mail address as published in OpenPGP key above or the packaging will fail.
* Install [Bazaar](http://bazaar.canonical.com/en) to your local operating system
* Checkout pycsw package code from Launchpad:

```
$ bzr branch lp:~gcpp-kalxas/+junk/pycsw
```
* Move source code from latest `pycsw-x.y.z.tar.gz` to appropriate folders in Bazaar.
* Commit the changes:
```
$ bzr commit -m "comment"
```
* Push changes to Launchpad repository:
```
$ bzr push lp:~gcpp-kalxas/+junk/pycsw
```
* Wait for package to [build](https://launchpad.net/~gcpp-kalxas/+archive/ppa-tzotsos/+packages) successfully and then contact [UbuntuGIS](https://launchpad.net/~ubuntugis) team to pull the new pycsw packages to official repository.

15.
Upload to PyPi (for final releases)
```
$ git checkout x.y.z
$ python setup.py sdist upload
```

16.
Update http://wiki.gis.com/wiki/index.php/Pycsw (for final releases)

* release information
* history (for major and minor releases)
* new features/enhancements

