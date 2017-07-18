

1. <a href="#info">Application Info</a>
1. <a href="#lib">Libraries</a>
1. <a href="#db">Data Model</a>
1. <a href="#impl">Implementation</a>
    1. <a href="#realtime">Toggle real-time detection</a>
    1. <a href="#list">List of recorded sounds</a>
    1. <a href="#rec">Record a sound</a>
    1. <a href="#matched">Matched sound alert</a>
    1. <a href="#algorithm">Matching algorithm processing</a>

<a name="info" />

## Application Info

The application is developed for Android devices with 5.0+ version.
Users must accept **RECORD_AUDIO** and **WRITE_EXTERNAL_STORAGE** permissions.

<a name="lib" />

## Libraries

Apart from native Android libraries, the application uses the following library:

1. <a href="http://satyan.github.io/sugar/">Sugar ORM</a>. Used to handle application database.

<a name="db" />

## Data Model

Application Data Model is described in the image below:

![Data Model](https://github.com/hearitteam/hearitapp/blob/master/wiki_res/Data%20Model.png)

<a name="impl" />

## Implementation

The application implementation is divided into several functions:
* Toggle real-time detection
* List of recorded sounds
* Record a sound
* Matched sound alert
* Matching algorithm processing

<a name="realtime" />

### Toggle real-time detection

In the main Activity [HiMainActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMainActivity.java) users can activate and deactivate the Service which listens in background to detect sounds.

<a name="list" />

### List of recorded sounds

xx

<a name="rec" />

### Record a sound

xx

<a name="matched" />

### Matched sound alert

xx

<a name="algorithm" />

### Matching algorithm processing

xx