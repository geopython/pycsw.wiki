Demonstrations can be found at http://pycsw.org/demos.html

* stable: endpoint and tester for latest stable version
* svn trunk: endpoint and tester for svn trunk. trunk should be updated at least once per week:
```bash
$ cd /path/to/pycsw_dev/ && svn up && cd ./tester/ && python ./gen_html.py > ./index.html
```