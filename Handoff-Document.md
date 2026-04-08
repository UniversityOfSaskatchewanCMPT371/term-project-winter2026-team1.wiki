The goal of this document is to give a high level overview of the systems in place, how to deploy them and where to look for keys areas that need improvement.


# Start Up

In order to startup the backend of the system on a local system you only need Docker as well as it's associated packages. You can then run:

```
docker compose up --build
```

If you are starting up a backend server that doesn't run on the same location as your Flutter application, you'll need to setup a reverse proxy to expose those local ports, here's an example:

![alt text](image-4.png)

You can change those URLs to whatever you want, you just need to link them on Cloudflare to your public facing IP, you can change those ports, however, it is not recommended as they are directly linked to Supabase's config in it's `config.toml` and PowerSync's configuration. These ports are also located

You can use any reverse proxy such as Nginx or Caddy, whatever you're more comfortable with, you'll just need a configuration as described above ^

Once this is done you'll need to pass these URLs to your Flutter build in order for it to recognize the IPs.

# Setting up Flutter

In order to run Flutter you'll need to setup your desktop environment in accordance to the system compiling it. You can look at specific setups using this command:

```
flutter doctor
```

`flutter doctor` will scan your system and let you know of any dependency issues or OS requirements in order to run a Flutter development environment.

Once you have resolved any OS based dependencies you can either compile a binary with your specific desktop (make a release) or run it inside the Flutter development tool using 'flutter run'

Running Flutter:

```
flutter run --dart-define=SUPABASE_URL=https://supabase.pleasework.uk/  --dart-define=POWERSYNC_URL=https://supabase.pleasework.uk/
```

To build the Desktop binary you can do this (Windows in this example):

```
flutter pub get
flutter config --enable-windows-desktop
flutter build windows  --dart-define=SUPABASE_URL=https://supabase.your.domain  --dart-define=POWERSYNC_URL=https://powersync.your.domain
```

the flutter build windows with the environment variables are important, this lets the flutter application know where to find PowerSync and Supabase. This also allows them to be ran on different IPs or domains if deployment requires it. By default, if you do not pass in these dart define it will simply go over a local network with the associated ports. In this case `54321` and `8080`.


# Initializing Migrations 

Supabase handle SQLs dynamically and it is strongly encouraged to initialize the database using migrations. This allows incremental version changes to the SQL being managed and you can see these inside the backend/migrations files. Should you want to add more work to Supabase and PowerSync. TL;DR: all those tables need to be updated and initializes in `backend/supabase/migrations`.

# Connecting to Supabase's Webserver

Supabase contains a webserver that can be accessed to manage it's configuration, by default this is located on port 54323.
You can see this configuration here:
![alt text](image-5.png)

Please refer to the Supabase documentation on the usage of this website, this allows you to edit the SQL and manage migrations on a UI base scale rather than direct SQL configurations. 

NOTE:

We STRONGLY encourage you not to expose any unnecessary ports to the global network. We recommend a VPN setup like Tailscale or Cisco secure VPN to protect this port for developers/administrators. You can password protect this configuration by configuring an admin account to help protect it.

# Flutter Configuration

## Overview

The frontend is a Flutter application built with Dart SDK `^3.8.1`.
It uses Supabase for authentication and storage, and PowerSync to keep a local SQLite
database in sync with Supabase so the app works offline.

---

## Configuration

### Supported Platforms
Linux, Windows, macOS. Active CI testing targets **Linux**
(integration tests) and **Windows** (system tests).

### Key Dependencies

| Purpose | Package |
|---|---|
| Offline sync | `powersync` 1.15.2 |
| Auth + remote DB | `supabase_flutter` 2.10.1 |
| State management | `flutter_bloc` 9.1.1 |
| Dependency injection | `get_it` 9.2.0 |
| Routing | `go_router` 17.1.0 |

### Environment Variables
Passed at build time via `--dart-define`:

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase instance URL |
| `POWERSYNC_URL` | PowerSync instance URL |
| `TEST_EMAIL` / `TEST_PASSWORD` | Test user credentials |

Both URLs fall back to `localhost` if not provided.

---

## Architecture

The app is split into two features — **authentication** and **dashboard** — each organized
into three layers.

### Layers

**Domain** — business logic only, no Flutter dependencies.
Defines entities (e.g. `SiteEntity`), use cases (e.g. `InsertSiteUseCase`),
and abstract repository contracts.

**Data** — implements the domain contracts.
Models map raw database rows to entities. Repository implementations
call the local PowerSync SQLite database and return results to the domain layer.

**Presentation** — UI and state only.
Cubits call use cases and emit states. Widgets listen to state and rebuild.
The presentation layer never touches the data layer directly.

### Data Flow
Widget → Cubit → UseCase → Repository → PowerSync SQLite

### Dependency Injection
All dependencies are wired up at startup using `get_it`.
Each feature registers its own data sources, repositories, and use cases.

# Sync Rules
In PowerSync, Sync Rules define which data is synchronized from the backend (Supabase) to client devices. These rules control both what data is available offline and which users can access specific data.

In our project, Sync Rules are set to sync all records from the core archaeological tables (`site` to `artifact_faunal`). This ensures that the full dataset is available locally on the client for offline use. Currently, all tables are fully synced (`SELECT *`), but this can be refined in the future to limit data per user or reduce sync size. In addition, user-specific rules are included to sync role-based data, allowing the system to support permission handling (e.g., identifying user roles).

In local development, Sync Rules are defined in a YAML file (`powersync.yaml`), which has been the case in our project. Any time new tables are added to the Supabase database or data access requirements change, these rules must be updated accordingly to ensure proper syncing.

For more details, refer to the PowerSync documentation: 
https://docs.powersync.com/sync/overview

<img width="553" height="360" alt="image" src="https://github.com/user-attachments/assets/f8919952-adfc-41d6-849d-9bc87e3a9f3f" />


# Architecture Layers of Feature

## Data Layer

This is where the actual calls to databases and other APIs live. It also has a model folder that contains the data class models and repo implementation folder that contains the repository implementations.

## Domain Layer

This is the business logic layer. It contains the data class entities and different use cases for each feature. The API calls are processed by repository and then passed back to use cases.

## Presentation Layer

This stores the UIs and Bloc. Bloc handles UI state management. It calls use cases and then use polymorphism to process the use case result, and then do state transitions accordingly.


# Manual Testing Reports

We had a very extensive set of manual tests, and as our system interactions only came together late the Manual Test cases documents contained in [Incremental Delivery 5](github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/Incremental-Delivery-5). These are filled with issues that exist at time of 1.0.0 release. If you're looking for a good place to sync your teeth into flutter/dart this is it.
