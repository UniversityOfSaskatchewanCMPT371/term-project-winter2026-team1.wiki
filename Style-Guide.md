# Dart/Flutter

Team members will follow the *Effective Dart* style as proposed by
the Dart online documentation. Although this style guide will not
explicitly cover the entire document, the team will refer to it whenever
they need to make any stylistic decisions.

## Dart/Flutter Tools for Formatting and Analysis
#### dart format

- Removes whitespace
- Wraps every line to 80 characters long or shorter
- Adds trailing commas to any argument or parameter list that splits across multiple lines

Format for CI:
dart format -o none --set-exit-if-changed [ DIRECTORY | DART_FILE ]

-o none: see which files would change by running dart format
--set-exit-if-changed: if changes occur, the command returns 1 and if not 0
[ DIRECTORY | DART_FILE ]: provide the path to one file or directory, where it recurses into subdirectories as well
Use exit codes with CI so they can trigger another action in response to the exit code.

#### dart analyze

- Performs static analysis over all the Dart files under the current directory

Format:
dart analyze [ DIRECTORY | DART_FILE ]

Configuring the Analysis: analysis_options.yaml
- Configure linter rules in here
- analysis_options.yaml should be on the project root level


## Lines of 80 characters or fewer

- Exception: URI or file path in a string (usually in an import or export)
- Exception: Multi-line strings
- Linter rule: lines_longer_than_80_chars

## Flow control statements using curly braces

- Exception: An if statement with no else clause and the if statement fits on one line
- Linter rule: curly_braces_in_flow_control_structures

Ex)
if (isWeekDay) {
        print('Bike to work!');
} else {
        print('Go dancing or read a book!');
}

if (overflowChars != other.overflowChars) {
        return overflowChars < other.overflowChars;
}

if (arg == null) return defaultValue;


## Naming Types and Extensions
#### Classes, enum, typedefs, type parameters, extensions

- Name classes, enum, typedefs, type parameters and extensions using **UpperCamelCase**
- Linter rules: camel_case_types, camel_case_extensions

Ex)
class HttpRequest {
        ...
}

typedef Predicate<T> = bool Function(T value);

extension SmartIterable<T> on Iterable<T> {
        ...
}


## Naming Source Files, Directories, Packages and Import Prefixes

- Name source files, directories, packages and import prefixes using **lowercase_with_underscores**
- Linter rules: file_names, package_names, library_prefixes

Ex)
my_package
        lib
                file_system.dart
                slider_menu.dart

import 'package:angular_components/angular_components.dart' as angular_components;


## Naming Other Identifiers
#### Variables, parameters, class members, top-level definitions

- Name variables, parameters, class members and top-level definitions using **lowerCamelCase**
- Linter rule: non_constant_identifier_names

Ex)
var count = 3;

HttpRequest httpRequest;

void align(bool clearItems) {
        ...
}


## Ordering of Imports

- Linter rule: directives_ordering

- Place dart: imports before other imports

Ex)
import 'dart:async';

import 'package:bar/bar.dart';

- Place package: imports before relative imports

Ex)
import 'package:bar/bar.dart';

import 'util.dart';

- Specify exports in a seperate section after all imports

Ex)
import 'src/foo_bar.dart';

export 'src/error.dart';

- Sort sections alphabetically

Ex)
import 'package:bar/bar.dart';
import 'package:foo/foo.dart';

import 'foo.dart';
import 'foo/foo.dart';


# (Postgre) SQL

# Github
##  Issues
## Commits
To write a well organized commit please refer to Chris Beam's [How to Write a Git Commit](https://chris.beams.io/git-commit).
This guide will give a lot of very solid guidance that will make navigating our project history easier. 

In addition a `.gitmessage` file was placed in the repository head, that will provide a useful commit template.
To enable the template navigate to the repository in your terminal and enter `git config commit.template=.gitmessage` 

## Code Reviews