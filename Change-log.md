# v1.0.0 - 2020-07-12
This is a complete rewrite of the app to Typescript, with a lot of optimizations and new features.

## New features
- dark/light theme
- run individual tests (using mini sideNav)
- reorder test cases using drag&drop (desktop only) or arrows in the mini-sideNav
- resize editors (manually by dragging, automatic depending on code size or by preset)
- case code error now reported in console and UI
- progress indicator for all async (API) events

## Improvements
* all libraries updated and optimized. React 16.13.1, Mobx 15.5.4 and Mobx-react-lite, Webpack 4,...
* Loading speed is greatly improved (double), by cutting down on dependencies. React-router dependency removed, CodeMirror replaced with much lighter CodeJar/Prismjs, custom fonts removed, font icons replaced with react-icons (svg), bunch of smaller libraries removed, build optimized in chunks, etc.
* backend (AWS) is put into source control and build&deploy scripts to create AWS infrastructure easily and automatically (CloudFormation, DynamoDB, Cognito, API Gateway, Lambda,...)
* User registration moved from verification code to email link and AWS SES mailing
* all above plus making code better is 90% of the work needed to make JSBencme an OpenSource project. Stay tuned.

## Bugfixes
* All issues reported were fixed. Too many and too small to mention all. 

---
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
