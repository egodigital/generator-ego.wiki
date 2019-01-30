# generator-ego Wiki

This following wiki describes how to use the `ego` generator for [Yeoman](http://yeoman.io/). 

# Table of contents

1. [Additional generators](#additional-generators-)
   * [API](#api-)
     * [egoose](#egoose-)
     * [logger](#logger-)
     * [tools](#tools-)
       * [asArray(val, noEmpty)](#asarrayval-noempty-)
       * [askForGitInit(dir)](#askforgitinitdir-)
       * [askForNameAndTitle()](#askfornameandtitle-)
       * [askForOpenVSCode(dir, files)](#askforopenvscodedir-files-)
       * [compareValues(x, y)](#comparevaluesx-y-)
       * [compareValuesBy(x, y, selector)](#comparevaluesbyx-y-selector-)
       * [confirm(message, opts)](#confirmmessage-opts-)
       * [copy(from, to, patterns, excludes)](#copyfrom-to-patterns-excludes-)
       * [copyAll()](#copyall-)
       * [copyREADME(from, to, data)](#copyreadmefrom-to-data-)
       * [createEnv(outDir, values)](#createenvoutdir-values-)
       * [createGitIgnore(outDir, entries)](#creategitignoreoutdir-entries-)
       * [doesMatch(val, patterns)](#doesmatchval-patterns-)
       * [download(url)](#downloadurl-)
       * [downloadGitRepo(repo, dest, opts)](#downloadgitreporepo-dest-opts-)
       * [encodeHtml(str)](#encodehtmlstr-)
       * [fromXml(xml, compact)](#fromxmlxml-compact-)
       * [hasSSHKeys()](#hassshkeys-)
       * [homePath(paths)](#homepathpaths-)
       * [isDir(path)](#isdirpath-)
       * [isFile(path)](#isfilepath-)
       * [log()](#log-)
       * [logInteractive(scope, func)](#loginteractivescope-func-)
       * [logInteractiveSync(scope, func)](#loginteractivesyncscope-func-)
       * [mkDestinationDir(name, throwIfExist)](#mkDestinationDirname-throwifexist-)
       * [prompt()](#prompt-)
       * [promptList(message, list, opts)](#promptlistmessage-list-opts-)
       * [promptMultiSelect(message, items)](#promptmultiselectmessage-items-)
       * [promptString(message, opts)](#promptstringmessage-opts-)
       * [require(id)](#requireid-)
       * [runNPMInstall(dir)](#runnpminstalldir-)
       * [sleep(ms)](#sleepms-)
       * [sortObjectByKey(obj, keySelector)](#sortobjectbykeyobj-keyselector-)
       * [toStringSafe(val, defaultValue)](#tostringsafeval-defaultValue-)
       * [toXml(obj, space)](#toxmlobj-spaces-)
       * [unzip(file)](#unzipfile-)
       * [withSpinner(textOrOptions, func)](#withspinnertextoroptions-func-)
       * [withSpinnerSync(textOrOptions, func)](#withspinnersynctextoroptions-func-)

## Additional generators [[&uarr;](#table-of-contents)]

Create a `yo-ego.js` file inside your home directory and use the following skeleton:

```javascript
// the keys are the display texts, which 
// are shown in the generator's menu
// at the beginning of the execution
exports.generators = {

    'My first generator': async function() {
        // 'this' contains the underlying Generator
        // instance based on: https://github.com/egodigital/generator-ego/blob/master/generators/app/index.js

        this.log(
            'From my 1st generator'
        );
    },

    // path to an external script file
    // 
    // the file must contain a public / exported
    // 'run()' function / method, s. below
    // 
    // relative paths will be mapped to the
    // user's home directory
    'My 2nd generator': 'my-2nd-generator.js',

};
```

The `my-2nd-generator.js` can look like that:

```javascript
exports.run = async function() {
    // 'this' contains the underlying Generator
    // instance based on: https://github.com/egodigital/generator-ego/blob/master/generators/app/index.js
    
    // create a '${HOME}/.generator-ego/my-template' and store all your
    // (template) file there, which should be copied to output
    const TEMPLATES_DIR = this.tools
        .homePath('my-template');

    const NAME_AND_TITLE = await this.tools
        .askForNameAndTitle();
    if (!NAME_AND_TITLE) {
        return;
    }

    const OUT_DIR = NAME_AND_TITLE.mkDestinationDir();

    // copy all files
    this.tools
        .copyAll(TEMPLATES_DIR, OUT_DIR);

    // .gitignore
    /*
        this.tools.createGitIgnore(OUT_DIR, [
            'node_modules/'
        ]);
    */

    // ask for (new) Git repository
    await this.tools
        .askForGitInit(OUT_DIR);

    // ask for open Visual Studio Code
    await this.tools
        .askForOpenVSCode(OUT_DIR);
};
```

### API [[&uarr;](#additional-generators-)]

The current sections describes all available namespaces and properties inside a generator's instance:

#### egoose [[&uarr;](#api-)]

s. [@egodigital/egoose](https://github.com/egodigital/egoose)

#### logger [[&uarr;](#api-)]

An instance of a [Signale logger](https://www.npmjs.com/package/signale).

#### tools [[&uarr;](#api-)]

The `tools` namespace contains a look of useful methods, which extends the underlying generator instance. Have a look at [tools.js](https://github.com/egodigital/generator-ego/blob/master/generators/app/tools.js) file for more details.

##### asArray(val, noEmpty) [[&uarr;](#tools-)]

Keeps sure a value is an array.

```javascript
// [ 123 ]
const RES_1 = this.tools.asArray(123);

// [ 11, 33 ]
const RES_2 = this.tools.asArray([11, null, 33]);

// [ 111, null, 333 ]
const RES_3 = this.tools.asArray([111, null, 333], false);

// [ ]
const RES_4 = this.tools.asArray(null);
```

##### askForGitInit(dir) [[&uarr;](#tools-)]

Asks if a `git init` should be executed in a specific directory.

```javascript
await this.tools
          .askForGitInit('/path/where/to/run/git_init');
```

##### askForNameAndTitle() [[&uarr;](#tools-)]

Asks the user for project name and title.

```javascript
/**
 * NAME_AND_TITLE:
 *
 * {
 *   "fileName": <'name' property encoded for use as file or folder name>,
 *   "getDestinationDir()": <returns the full path for the projects target directory>,
 *   "mkDestinationDir()": <creates the destination directory for the new project>,
 *   "name": <name in lower case chars>,
 *   "title": <project title>
 * }
 */
const NAME_AND_TITLE =
    await this.tools
              .askForNameAndTitle();
```

##### askForOpenVSCode(dir, files) [[&uarr;](#tools-)]

Asks the user if [Visual Studio Code](https://code.visualstudio.com/) should be opened for a directory.

```javascript
const OPTIONAL_FILES_TO_OPEN = [
    '/file_1/to/open',
    '/file_2/to/open'
];

await this.tools
          .askForOpenVSCode('/the/dir/vscode/should/open/after/start',
                            OPTIONAL_FILES_TO_OPEN);
```

##### compareValues(x, y) [[&uarr;](#tools-)]

Compares two values for sorting.

```javascript
// -1
const VAL_1 = this.tools.compareValues(5979, 23979);
// 0
const VAL_2 = this.tools.compareValues('5979', '5979');
// 1
const VAL_3 = this.tools.compareValues(23979, 5979);
```

##### compareValuesBy(x, y, selector) [[&uarr;](#tools-)]

Compares two values for sorting by using a selector.

```javascript
const OBJ_1 = {
    name: 'TM',
    sortValue: 5979
};
const OBJ_2 = {
    name: 'MK',
    sortValue: 23979
};
const OBJ_3 = {
    name: 'tm',
    sortValue: 5979
};

// -1
const VAL_1 = this.tools.compareValuesBy(
    OBJ_1, OBJ_2,
    obj => obj.sortValue
);
// 0
const VAL_2 = this.tools.compareValuesBy(
    OBJ_1, OBJ_3,
    obj => obj.sortValue
);
// 1
const VAL_3 = this.tools.compareValuesBy(
    OBJ_2, OBJ_1,
    obj => obj.sortValue
);
```

##### confirm(message, opts) [[&uarr;](#tools-)]

Prompts for a message to confirm.

```javascript
// Boolean
const IS_SURE = await this.tools.confirm(
    'Are you sure?',
    {
        'default': false
    }
);
```

##### copy(from, to, patterns, excludes) [[&uarr;](#tools-)]

Copies files from a source to a destination by [glob patterns](https://github.com/isaacs/minimatch).

```javascript
const FILES_TO_COPY = [
    '**/*.ts'
];

const FILES_TO_EXCLUDE = [
    '/index.ts'
];

this.tools
    .copy('/source/dir', '/destination/dir',
          FILES_TO_COPY,
          FILES_TO_EXCLUDE);
```

##### copyAll() [[&uarr;](#tools-)]

Copies all files from a source directory to a destination (with sub elements).

```javascript
this.tools
    .copyAll('/source/dir', '/destination/dir');
```

##### copyREADME(from, to, data) [[&uarr;](#tools-)]

Copies an existing `README.md` file to a destination and renders it as [ejs template](https://ejs.co/).

```javascript
this.tools.copyREADME('/source/dir', '/destination/dir', {
   'var_template_1': 5979,
   'var_template_2': 23979,
});
```

A template can look like that:

```ejs
# My README

* `var_template_1`: <%= var_template_1 %>
* `var_template_2`: <%= var_template_2 %>
```

##### createEnv(outDir, values) [[&uarr;](#tools-)]

Creates an `.env` file in a specific directory.

```javascript
this.tools.createEnv('/target/dir', {
    'TM': '1979-09-05',
    'MK': 23091979
});
```

##### createGitIgnore(outDir, entries) [[&uarr;](#tools-)]

Creates a `.gitignore` file in a specific directory.

```javascript
this.tools.createGitIgnore('/target/dir', [
    'node_modules/',
    'dist/**/*'
]);
```

##### doesMatch(val, patterns) [[&uarr;](#tools-)]

Checks if a string value matches at least one [minimatch pattern](https://github.com/isaacs/minimatch).

```javascript
// (true)
const RES_1 = this.tools.doesMatch(
    'index.ts',
    [ '**/*.ts' ]
);

// (false)
const RES_2 = this.tools.doesMatch(
    'index.ts',
    [ '**/*.js' ]
);

// (true)
const RES_3 = this.tools.doesMatch(
    'index.js',
    [ '**/*.ts', '**/*.js' ]
);
```

##### download(url) [[&uarr;](#tools-)]

Downloads a file from an URL.

```javascript
const FILE_AS_BUFFER = await this.tools.download(
    'https://e-go-digital.com/site/templates/img/ego_digital_lg_md_sm.svg'
);
```

##### downloadGitRepo(repo, dest, opts) [[&uarr;](#tools-)]

Downloads a Git repository to a specific directory.

```javascript
await this.tools.downloadGitRepo(
    'https://github.com/egodigital/generator-ego',
    '/path/to/target',
    {
        'tag': 'some data for the script, can be any kind of JavaScript value'
    }
);
```

If the repository contains a `.yo-ego.js` file, the hooks inside there are executed after download.

For that case, you can implement a public `downloaded()` function

```javascript
const fs = require('fs');

/**
 * e: {
 *   "dir": <the root directory of the downloaded git repository>
 *   "event": <name of the event that is called: 'downloaded'>
 *   "generator": <the underlying generator instance>
 *   "repository": <the path / url of the downloaded repository>
 *   "tag": <value from 'opts.tag' property of 'downloadGitRepo()' method, if defined>
 * }
 **/
exports.downloaded = async function(e) {
    // 'this' contains the underlying Generator
    // instance based on: https://github.com/egodigital/generator-ego/blob/master/generators/app/index.js

    this.log("Hello from '.yo-ego.js', writing 'test.txt' ...");
    fs.writeFileSync(
        e.dir + '/test.txt',
        `Test from downloaded Git repo: ${ new Date() }`,
        'utf8'
    );
};
```

##### encodeHtml(str) [[&uarr;](#tools-)]

Encodes a value as string for HTML output.

```javascript
// "&lt;strong&gt;TM+MK&lt;/strong&gt;"
const ENCODED = this.tools.encodeHtml(
    '<strong>TM+MK</strong>'
);
```

##### fromXml(xml, compact) [[&uarr;](#tools-)]

Creates a XML object from a string.

s. [xml-js](https://www.npmjs.com/package/xml-js) for more information.

```javascript
const XML = this.tools.fromXml(
    '<root>' + 
    '<child_1 />' + 
    '<child_2 tm="5979" mk="23979">' + 
    'TM+MK' + 
    '</child_2>' + 
    '</root>'
);
```

##### hasSSHKeys() [[&uarr;](#tools-)]

Checks if current user has SSH keys stored inside its home directory.

```javascript
if (this.tools.hasSSHKeys()) {
    // 'id_rsa' and 'id_rsa.pub'
    // were found in '${HOME}/.ssh'
} else {
    // no keys found
}
```

##### homePath(paths) [[&uarr;](#tools-)]

Returns a full, joined path relative to the `.generator-ego` folder, inside the current user's home directory.

```javascript
// a possible result can be:
// '/home/bgates/.generator-ego/1/Two/3rd'
const FULL_PATH = this.tools.homePath(
    '1', 'Two', '3rd'
);
```

##### isDir(path) [[&uarr;](#tools-)]

Checks if a path exists and is a directory.

```javascript
if (this.tools.isDir('/path/to/check')) {
    this.log('Directory');
} else {
    this.log('NO Directory!');
}
```

##### isFile(path) [[&uarr;](#tools-)]

Checks if a path exists and is a file.

```javascript
if (this.tools.isFile('/path/to/check')) {
    this.log('File');
} else {
    this.log('NO File!');
}
```

##### log() [[&uarr;](#tools-)]

Short path to [generator's](http://yeoman.io/generator/Generator.html) `log()` function.

```javascript
this.tools
    .log('Lorem ipsum');
```

##### logInteractive(scope, func) [[&uarr;](#tools-)]

Invokes a function for log interactivly.

```javascript
await this.tools.logInteractive('my scope', async (logger) => {
    // 'logger', s. https://www.npmjs.com/package/signale
});
```

##### logInteractiveSync(scope, func) [[&uarr;](#tools-)]

Invokes a function for log interactivly (synchronously).

```javascript
this.tools.logInteractiveSync('my scope', (logger) => {
    // 'logger', s. https://www.npmjs.com/package/signale
});
```

##### mkDestinationDir(name, throwIfExist) [[&uarr;](#tools-)]

Creates a sub folder in the destination directory, especially for use as output directory for the generated project.

```javascript
const FULL_PATH = this.tools
                      .mkDestinationDir('My sub folder');
```

##### prompt() [[&uarr;](#tools-)]

Short path to [generator's](http://yeoman.io/generator/Generator.html) `prompt()` function.

s. [Inquirer.js](https://github.com/SBoudrias/Inquirer.js/) for more details.

```javascript
const RESULT = await this.tools.prompt([{
    type: 'input',
    name: 'the_users_name',
    message: 'Whats your name?:',
    validate: (val) => {
        return '' !== String(val).trim();
    }
}]);

const NAME_VALUE = RESULT['the_users_name'];
```

##### promptList(message, list, opts) [[&uarr;](#tools-)]

Select an item from a list in the console.

```javascript
const VALUE = await this.tools.promptList(
    'Select a car:',
    [ 'e.GO Life 20', 'e.GO Life 40', 'e.GO Life 60' ],
    {
        default: 'e.GO Life 20'
    }
);
```

##### promptMultiSelect(message, items) [[&uarr;](#tools-)]

Select one or more items from a list in the console.

```javascript
const VALUES = await this.tools.promptMultiSelect(
    'Select one or more cars:',
    [{
        name: 'e.GO Life 20',
        checked: true
    }, {
        name: 'e.GO Life 40',
        checked: true
    }, {
        name: 'e.GO Life 60'
    }]
);
```

##### promptString(message, opts) [[&uarr;](#tools-)]

Ask the user for a string in the console.

```javascript
const VALUE = await this.tools.promptString(
    "Input your company's name:",
    {
        "default": 'e.GO Digital GmbH',
        "validator": (val) => {
            // shorter:
            // validator = (true)
            return '' !== String(val).trim();
        }
    }
);
```

##### require(id) [[&uarr;](#tools-)]

Imports any module that can be accessed by [that generator](https://github.com/egodigital/generator-ego/blob/master/package.json).

```javascript
const moment = this.tools.require('moment');

console.log(
    moment.utc()
          .format('DD.MM.YYYY')
);
```

##### runNPMInstall(dir) [[&uarr;](#tools-)]

Executes `npm install` inside a directory.

```javascript
this.tools.runNPMInstall(
    '/path/where/to/execute'
);
```

##### sleep(ms) [[&uarr;](#tools-)]

[Promise](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) version of [setTimeout()](https://developer.mozilla.org/de/docs/Web/API/WindowTimers/setTimeout) function.

```javascript
await this.tools.sleep(5979);
```

##### sortObjectByKey(obj, keySelector) [[&uarr;](#tools-)]

Creates a clone of an object and sort its keys.

```javascript
const OBJ = {
    'TM': 5979,
    'tm': '19790905',
    'MK': 23979
};

// {
//   "MK": 23979,
//   "TM": 5979,
//   'tm': '19790905',
// }
const CLONE_1 = this.tools.sortObjectByKey(
    OBJ
);

// {
//   "MK": 23979,
//   'tm': '19790905',
//   "TM": 5979,
// }
const CLONE_2 = this.tools.sortObjectByKey(
    OBJ,
    objKey => objKey
);
```

##### toStringSafe(val, defaultValue) [[&uarr;](#tools-)]

Returns a value as a string.

```javascript
// '111'
const VAL_1 = this.tools.toStringSafe(111);

// ''
const VAL_2 = this.tools.toStringSafe(null);

// 'TM'
const VAL_3 = this.tools.toStringSafe(undefined, 'TM');
```

##### toXml(obj, spaces) [[&uarr;](#tools-)]

Converts a XML object loaded by [fromXml()](#fromxmlxml-compact-) or [xml-js](https://www.npmjs.com/package/xml-js) back to a string.

```javascript
const XML_OBJ = this.tools.fromXml(
    '<root>' + 
    '<child_1 />' + 
    '<child_2 tm="5979" mk="23979">' + 
    'TM+MK' + 
    '</child_2>' + 
    '</root>'
);

XML_OBJ['elements'][0]  // root
       ['elements'][1]  // child_2
       ['elements'][0].text = "XUSZP";

const XML_STR = this.tools.toXml(
    XML_OBJ,
    2
);
```

##### unzip(file) [[&uarr;](#tools-)]

Unzips a file.

s. [node-zip](https://www.npmjs.com/package/node-zip) for more information.

```javascript
const fs = require('fs');

const ZIP = this.tools.unzip(
    fs.readFileSync('/path/to/zip/file')    
);

// you can also submit the file path instead
const ZIP_BY_PATH = this.tools.unzip(
    '/path/to/zip/file'  
);
```

##### withSpinner(textOrOptions, func) [[&uarr;](#tools-)]

Invokes an action for a spinner (text).

```javascript
await this.tools.withSpinner('Lorem ipsum', async (spinner) => {
    // spinner => s. https://github.com/sindresorhus/ora
});
```

##### withSpinnerSync(textOrOptions, func) [[&uarr;](#tools-)]

Invokes an action for a spinner (text) synchronously.

```javascript
this.tools.withSpinnerSync('Lorem ipsum', (spinner) => {
    // spinner => s. https://github.com/sindresorhus/ora
});
```
