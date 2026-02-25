# Welcome to Architecture Guide!

This page explains the architecture for the project.

# The Official Docs

Supabase Documentation: [Supabase Docs](https://supabase.com/docs)

PowerSync Documentation: [PowerSync Docs](https://docs.powersync.com/intro/powersync-overview)

Flutter Documentation: [Flutter Docs](https://docs.flutter.dev/)

# Architecture and Tech Stack

## Backend
For the backend, this project uses Supabase as the main backend server and PowerSync to provide the sync service for offline support. The PowerSync frontend SDK will provide a local SQLite database to store SQL data so we can CRUD offline, and it will synchronize with Supabase when network is available.

Supabase Architecture: [Supabase Architecture](https://supabase.com/docs/guides/getting-started/architecture)

PowerSync Architecture: [PowerSync Architecture](https://docs.powersync.com/architecture/architecture-overview)

## Frontend
This project employs the clean architecture to organize the frontend on the Flutter framework. The reason to choose Flutter is it provides the cross-platform support we need with just one codebase. Although we are only aiming for desktop for the moment, the codebase can also be reused for mobile platforms in the future.

Clean architecture with Bloc is a common scalable setup for Flutter development.

Clean Architecture on Flutter Explanation: 
1. [Youtube](https://www.youtube.com/watch?v=zon3WgmcqQw)
2. [Clean Architecture in Flutter | MVVM | BloC | Dio](https://medium.com/@yamen.abd98/clean-architecture-in-flutter-mvvm-bloc-dio-79b1615530e1)

Bloc is a popular state management package for Flutter. It provides event-driven state transition that works well on the Flutter framework.

Bloc Documentation: [Bloc Documentation](https://bloclibrary.dev/getting-started/)

For dependency injections, we use a package called get_it. Essentially what it does is when you call getIt\<ClassName>() it will return an instance of the object based on how you define the construction should happen. To learn more about the package, please read the package documentation page [get_it](https://pub.dev/packages/get_it). 




## The Organization of The Frontend Codebase

1. main.dart
	This is the entry point of the application. Most of the initial settings should be here. We should keep the file as small as possible to avoid it becomes bloated and difficult to manage in the future.

2. config folder
	Currently it only contains page route definition

3.  core folder
	It contains two folders and two dart files at the root.
	(1) app_config.dart defines the connection details to the databases
	(2) injections.dart is the collection of all injection initialization calls for the whole app
	(3) The database folder contains the database initialization code
	(4) utils folder contains the Result class template, which is used to extend and create the Success and Failure result classes, and the constants.dart where the global constants live.

4. features
	This folder contains all the features for the application.


## Feature Organization

In clean architecture, the application should be broken down into different features, and each feature should have their own folder. Each feature is then further broken down into different use cases.



### Feature Folder Organization
There should be three different layers for each feature, one folder for each, and they each will have these sub-folders:

1. Data Layer

	(1) data_sources folder: This folder contains the api contract and api implementation

	(2) models folder: This is the class to construct to pass data between repository and API, if application

	(3) repositories: This contains the actual implementations of the repository contracts 

2. Domain Layer

	(1) entities folder: This is the folder that contains the data classes for the business layer, and the Success and Failure classes 
to return for calls

	(2) repositories folder: This folder contains the repository contracts

	(3) usecases folder: The folder contains the collection of usecases and each individual use cases

3. Presentation Layer

	(1) bloc folder: This folder contains the bloc file, state definitions and event definitions

	(2) pages folder: This stores the pages

	(3) widget folder: Stores reusable widget classes, if application

### Data Flow
UI -> Bloc Event -> Bloc functions -> Use Case -> Repository -> API -> API Returns -> Repository Result -> Use Case Result -> Bloc Emits New States -> UI Re-renders Based On New States


## Some Further Details

1. Each use case should contain only one call. If you have several calls in one use case, it is a good sign that you should break them into different use cases.
2. Business logic should exist in use cases.
3. Make sure to utilize the multi-level logging as much as possible. [Logging](https://pub.dev/packages/logging)
4. Make sure to do assertions as much as possible, especailly for preconditions and postconditions. [Assertion](https://dart.dev/language/error-handling#assert)

