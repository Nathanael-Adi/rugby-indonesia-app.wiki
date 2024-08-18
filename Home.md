# Welcome to the Rugby Indonesia Aplication wiki #

## Description
The Rugby Indonesia app is the official app of the Indonesian Rugby Union that provides the latest information on rugby in Indonesia. The app can provide the latest news about Indonesian Rugby, as well as allowing users to take pictures and show their support with fellow rugby fans by uploading pictures to the Teammate Photos page. This application is built for Android devices with features:
* Latest News page taken from [Berita Rugby Indonesia](https://rugbyindonesia.or.id/berita/) by utilizing RSS protocol.
* Teammate Photos page with functionality:
     - Users can directly take photos from the application.
     - Users can directly frame the photo.
     - Users can directly upload the photo into the public gallery.

## Development Environment

* Operating System: Windows 11 Home Single Language version 23H2 64-bit
* Android Development Kit: API 29 (Android 10)
* Ionic version: 7.0.0
* Capacitor CLI: 5.4.0
* Tools: Visual Studio Code v1.89.0, Android Studio v2022.2.1
* NodeJS - NPM version: v18.18.0 - 10.1.0

## Compile this project into Android App

To compile this project into Android Application, you must follow this steps below:

* Install the dependency by running this command:

```
npm install --force
```

* Run capacitor sync:

```
ionic cap sync
```

* Run capacitor build for Android:

```
ionic cap build android
```

* Run it on your Android Studio:
```
ionic cap open android
```

## Last commit for "Sidang Tugas Akhir 2"
37a16c1ea58c03c21e565291c4eda21321b5d0d1