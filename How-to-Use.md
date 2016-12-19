# API
TsMinifier is a node package. It provides an API to minify files, modules and whole projects. Please see the [Node API](https://github.com/ToddThomson/TsMinifier/wiki/node-api)

# How to Minify a Single File

```
import * as tsc from "ts2js";
import * as minifier from "tsminifier";

// User ts2js to read the Typescript project configuration file. The Typescript configuration file can be
// used to determine the project root files and compiler options.
var projectSettings = tsc.ProjectHelper.getProjectConfig( "./src/tsconfig.json" );

var minifiedResult = minifier.minify( ["./src/file1.ts", "./src/file2.ts"], projectSettings.compilerOptions );

console.log( "Minification completed.");
