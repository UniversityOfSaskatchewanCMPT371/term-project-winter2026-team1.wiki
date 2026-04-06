The goal of this document is to give a high level overview of the systems in place, how to deploy them and where to look for keys areas that need improvement.


# START UP

In order to startup the backend of the system on a local system you only need docker as well as it's associated packages. You can then run:

```
docker compose up --build
```

If you are starting up a backend server that doesnt run on the same location as your flutter application, you'll need to setup a reverse proxy to expose those local ports, here's an example:

![alt text](image-4.png)

You can change those urls to whatever you want, you just need to link them on cloudflare to your public facing ip, you can change those ports inside the docker composes located in the backend, but those ports need to be updated in flutter if that's the case.

You can use any reverse proxy such as nginx, whatever you're more comfortable with.

Once this is done you'll need to pass these urls to your flutter build in order for it to recognize the ips. 

# Setting up Flutter

In order to run flutter you'll need to setup your desktop environment in accordance to the system compiling it. You can look at specific setups using this command:

```
flutter doctor
```

This will notify you what is required ^ 

Once you have resolved any OS based dependencies you either compile a binary with your specific desktop (make a release) or run it inside the flutter development tool using 'flutter run'

Running flutter:

```
flutter run --dart-define=SUPABASE_URL=https://supabase.pleasework.uk/  --dart-define=POWERSYNC_URL=https://supabase.pleasework.uk/
```

To build the Desktop binary you can do this (windows in this example):

```
flutter pub get
flutter config --enable-windows-desktop
flutter build windows  --dart-define=SUPABASE_URL=https://supabase.your.domain  --dart-define=POWERSYNC_URL=https://powersync.your.domain
```

the flutter build windows with the environment variables are important, this lets the flutter application where tofind powersync and supabase. This also allows them to be ran on different ips or domains if deployment requires it, this isn't advised however. 


# Flutter Configuration

Our flutter project is broken into data,domain and presentation layers. Each layer is associated with the view, domain specific classes.

