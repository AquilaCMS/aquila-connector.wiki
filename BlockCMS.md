_/src/api/blockcms/index.js_


# Get a specific blockcms

**getBlockCMS**  (code, lang)
* `code - (string)` : blockcms's code
* `lang - (string)` : current language ("fr" is the default value)


# Get a list of blockcms

**getBlocksCMS** (codes, lang, postBody)

* `code - (array[string])` : Array of blockcms's code
* `lang - (string)` : current language ("fr" is the default value)
* `postBody - (any)` : in the case where we want to recover the CMS blocks other than by the codes
