# API
TsMinifier is a node package. It provides an API to minify files, modules and whole projects. Please see the [Node API](https://github.com/ToddThomson/TsMinifier/wiki/node-api)

# How to Minify a Single File

```
import * as tsc from "ts2js";

var projectSettings = tsc.ProjectHelper.getProjectConfig( "./src/tsconfig.json" );

var compileResult = tsc.compile( ["./src/file1.ts", "./src/file2.ts"], projectSettings.compilerOptions );

console.log( "Compilation completed.");
