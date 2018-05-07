Each platform (/android /ios /mac /windows /web /linux) has a `history.MD` file in its top level folder that tracks the human-readable change log for that project.

The log will be automatically parsed by various CI tools and also help.keyman.com, so it must be in a machine-readable structure as well. The structure is as follows - newer versions at top.

````
# Project Name Version History

## major.minor alpha
* release note (#issue)

## yyyy-mm-dd major.minor.build tier
* release note (#issue)
````

Example:

````
# Keyman for iOS Version History

## 10.0 alpha
* Tweaked the Facebook SDK to avoid fooing the bar (#45)

## 2017-08-11 2.8.123 stable
* No changes, just published latest beta as stable

## 2017-08-11 2.8.120 beta
### New Features
* Moved the icon left by one pixel (#22)
  * Added a preference option for those preferring the original location.
````

1. When we move to beta, we add a new `## major.minor beta` section and like
```
## 2018-03-22 10.0.1054.0 beta
* Initial beta release of Keyman Developer 10
```
2. Strict adherence will be enforced by script for anything of version number 10.0 or above, as some of the old history data is incomplete and lost to time.

3. Where possible, issue numbers should be referenced with `#issue` as per the example above, within parentheses.

4. Newer releases go further up in the file.

5. Lines without any heading markers (`#`, `##`, `###`) or bullet marks (indentation optional) will be ignored by related history.MD processing scripts.
