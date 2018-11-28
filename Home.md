# generator-ego Wiki

This following wiki describes how to use the `ego` generator for [Yeoman](http://yeoman.io/). 

# Table of contents

1. [Additional generators](#additional-generators-)
   * [API](#api-)
     * [tools](#tools-)
       * [askForGitInit(dir)](#askforgitinitdir-)
       * [askForNameAndTitle()](#askfornameandtitle-)
       * [askForOpenVSCode(dir, files)](#askforopenvscodedir-files-)
       * [copyAll()](#copyall-)
       * [copyREADME(from, to, data)](#copyreadmefrom-to-data-)
       * [createGitIgnore(outDir, entries)](#creategitignore-outdir-entries-)

## Additional generators [[&uarr;](#table-of-contents)]

Create a `yo-ego.js` file inside your home directory and use the following skeleton:

```javascript
// the keys are the display texts, which 
// are shown in the generator's menu
// at the beginning of the execution
exports.generators = {

    'My first generator': async function() {
        // 'this' contains the underlying Generator
        // instance: http://yeoman.io/generator/Generator.html

        console.log(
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
    // instance based on: http://yeoman.io/generator/Generator.html
    
    // create a '.generator-ego/my-template' and store all your
    // (template) file there, which should be copied to output
    const TEMPLATES_DIR = this.tools.homePath('my-template');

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

#### tools [[&uarr;](#api-)]

The `tools` namespace contains a look of useful methods, which extends the underlying generator instance.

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

##### createGitIgnore(outDir, entries) [[&uarr;](#tools-)]

Creates a '.gitignore' file in a specific directory.

```javascript
this.tools.createGitIgnore('/target/dir', [
    'node_modules/',
    'dist/**/*'
]);
```


