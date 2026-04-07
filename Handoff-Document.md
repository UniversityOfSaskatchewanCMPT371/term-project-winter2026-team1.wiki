The goal of this document is to give a high level overview of the systems in place, how to deploy them and where to look for keys areas that need improvement.


# START UP

In order to startup the backend of the system on a local system you only need docker as well as it's associated packages. You can then run:

```
docker compose up --build
```

If you are starting up a backend server that doesnt run on the same location as your flutter application, you'll need to setup a reverse proxy to expose those local ports, here's an example:

![alt text](image-4.png)

You can change those urls to whatever you want, you just need to link them on cloudflare to your public facing ip, you can change those ports however, it is not recommended as they are directly linked to supabase's config in it's 'config.toml' and powersync's configuration. These ports are also located

You can use any reverse proxy such as nginx or Caddy, whatever you're more comfortable with, you'll just need a configuration as described above ^

Once this is done you'll need to pass these urls to your flutter build in order for it to recognize the ips.

# Setting up Flutter

In order to run flutter you'll need to setup your desktop environment in accordance to the system compiling it. You can look at specific setups using this command:

```
flutter doctor
```

flutter doctor will scan your system and let you know of any dependency issues or OS requirements in order to run a flutter development environment.

Once you have resolved any OS based dependencies you can either compile a binary with your specific desktop (make a release) or run it inside the flutter development tool using 'flutter run'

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

the flutter build windows with the environment variables are important, this lets the flutter application know where to find powersync and supabase. This also allows them to be ran on different ips or domains if deployment requires it. By default, if you do not pass in these dart define it will simply go over a local network with the associated ports. In this case 54321 and 8080.


# Initializing Migrations 

Supabase handle SQLs dynamically and it is strongly encouraged to initialize the database using migrations. This allows incremental version changes to the SQL being managed and you can see these inside the backend/migrations files. Should you want to add more work to supabase and powersync. tl;dr all those tables need to be updated and initalizes in backend/supabase/migrations.

# Connecting to Supabase's Webserver

Supabase contains a webserver that can be accessed to manage it's configuration, by default this is located on port 54323.
You can see this configuration here:
![alt text](image-5.png)

Please refer to the supabase documentation on the usage of this website, this allows you to edit the SQL and manage migrations on a UI base scale rather than direct SQL configurations. 

NOTE:

We STRONGLY encourage you not to expose any unneccesary ports to the global network. We recommend a VPN setup like tailscale or cisco secure VPN to protect this port for developers/administrators. You can password protect this configuration by configuring an admin account to help protect it.
# Flutter Configuration

Our flutter project is broken into data,domain and presentation layers. Each layer is associated with the view, domain specific classes.

