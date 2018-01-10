# v0.4.2-beta - 2018-01-10
## New features
none

## Improvements
* updated libraries (Mobx, mobx-react, lodash, platform, Benchmark.js)

## Bugfixes
* Wrong test results in rare cases like https://jsbench.me/b6jc7mxsfo/1 was reported ([issue #11](https://github.com/psiho/jsbench-me/issues/11)). Fixed by upgrading Mobx

---
# v0.4.1-beta - 2018-01-08
## New features
none

## Improvements
* jsbenchme now works with MS browsers. Tested on latest IE11 and Edge.

## Bugfixes
none

---
# v0.3.6-0-beta - 2017-10-06
## New features
* user profile page listing all (public) test suites user created

## Improvements
* some fields were limited to 1000 characters and now are 2048
* validation errors are less cryptic now

## Bugfixes

none

---

# v0.3.5-0-beta - 2016-02-24
## New features
none

## Bugfixes

* freshly registered users appeared to be logged in automatically after registering, but weren't ([issue #3](https://github.com/psiho/jsbench-me/issues/3))

---

# v0.3.4-0-beta - 2016-02-23
## New features
* voting system

## Bugfixes

* fixed bug of not displaying "not-found" page on nonexisting slugs ([issue #2](https://github.com/psiho/jsbench-me/issues/2))
