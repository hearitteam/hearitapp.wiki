

1. <a href="#info">Application Info</a>
1. <a href="#lib">Libraries</a>
1. <a href="#db">Data Model</a>
1. <a href="#impl">Implementation</a>
    1. <a href="#permissions">Request Permissions and Start Activity</a>
    1. <a href="#realtime">Toggle real-time detection</a>
    1. <a href="#list">List of recorded sounds</a>
    1. <a href="#rec">Record a sound</a>
    1. <a href="#matched">Matched sound alert</a>
    1. <a href="#algorithm">Matching algorithm processing</a>
        1. <a href="#fft">Transform time-domain sound data into frequency domain (STFT)</a>
        1. <a href="#fingerprint">Fingerprint calculation</a>
        1. <a href="#matchinglogic">Matching logic</a>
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

<img src="https://github.com/hearitteam/hearitapp/blob/master/wiki_res/Data%20Model.png" alt="DataModel" height="178" width="412">

<a name="impl" />

## Implementation

The application implementation is divided into several functions:
* <a href="#permissions">Request Permissions and Start Activity</a>
* <a href="#realtime">Toggle real-time detection</a>
* <a href="#list">List of recorded sounds</a>
* <a href="#rec">Record a sound</a>
* <a href="#matched">Matched sound alert</a>
* <a href="#algorithm">Matching algorithm processing</a>

<a name="permissions" />

### Request Permissions and Start Activity

The main Activity of the applciation is [HiMainActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMainActivity.java).
Each time the application is run, this Activity checks that the mandatory permissions are granted:
* **WRITE_EXTERNAL_STORAGE**
* **RECORD_AUDIO**

This is done with the following code:

    private void requestPermissionWriteStorage() {
        if (ContextCompat.checkSelfPermission(this,
                Manifest.permission.WRITE_EXTERNAL_STORAGE)
                != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE},
                    MY_PERMISSIONS_REQUEST_WRITE_EXTERNAL_STORAGE);
        } else {
            requestPermissionRecordAudio();
        }
    }

Where it's checked if the user has already given the grant for that specific permission. If not, the user will be prompted with the request and the application will idle until the user takes a decision.
After the user decision, the callback [onRequestPermissionsResult](https://developer.android.com/reference/android/support/v4/app/ActivityCompat.OnRequestPermissionsResultCallback.html) will be called.
The logic is cascading request for WRITE_EXTERNAL_STORAGE, then RECORD_AUDIO and in the end the app, **only if both permissions are granted**, will be **started**.

<a name="realtime" />

### Toggle real-time detection

In the main Activity [HiMainActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMainActivity.java) users can activate and deactivate the Service which listens in background for sounds detection.

<img src="https://github.com/hearitteam/hearitapp/blob/master/wiki_res/screenshots/1_realtime.png" alt="HiMainActivity" height="308" width="180">

Service is toggled by clicking on the image. Each click will execute the following code:

    private void setService() {
        if (!isListenerServiceRunning()) {
            startService(new Intent(getBaseContext(), HiMainService.class));
            listen_sound.startAnimation(AnimationUtils.loadAnimation(act, R.anim.rotate));
        } else {
            stopService(new Intent(getBaseContext(), HiMainService.class));
            listen_sound.clearAnimation();
        }
    }

Each time the Activity is resumed, the current status of the service is retrieved with:

    private boolean isListenerServiceRunning() {
        String listenerService = HiMainService.class.toString().replace("class ", "");

        ActivityManager manager = (ActivityManager) getSystemService(ACTIVITY_SERVICE);
        for (ActivityManager.RunningServiceInfo service : manager.getRunningServices(Integer.MAX_VALUE)) {
            if (listenerService.equals(service.service.getClassName())) {
                return true;
            }
        }
        return false;
    }

<a name="list" />

### List of recorded sounds

By clicking on _R.id.show_list_ button in [HiMainActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMainActivity.java), the Activity which shows the list of sounds is displayed: [HiSoundListActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiSoundListActivity.java).

<img src="https://github.com/hearitteam/hearitapp/blob/master/wiki_res/screenshots/2_list.png" alt="HiSoundListActivity" height="308" width="180">

Here users can:
* listen to the recorded sound
* delete a specific sound
* clear all the recorded sounds (option in the top bar)
* add a new sound (floating button on the bottom-right)

<a name="rec" />

### Record a sound

[HiRecordSoundActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiRecordSoundActivity.java) Activity is used to chose a filename and to start the recording sound thread 
[HiRecorderThread.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiRecorderThread.java).

<img src="https://github.com/hearitteam/hearitapp/blob/master/wiki_res/screenshots/3_rec1.png" alt="HiRecordSoundActivity" height="308" width="180"> <img src="https://github.com/hearitteam/hearitapp/blob/master/wiki_res/screenshots/4_rec2.png" alt="HiRecorderThread" height="308" width="180">

**HiRecordSoundActivity.java** must implement the public Interface **HiRecorderThread.HiRecorderCallback**, used to give back the control to the Activity once the recording is ended.

**HiRecorderThread.java** records the audio by using Android object [AudioRecord](https://developer.android.com/reference/android/media/AudioRecord.html). With this, we can **read** byte streams that will fill an array of shorts (here called **buffer**).
Once the user stops the recording phase, a callback will be called
    protected void onPostExecute(Void result) {
        callback.onFinishRecording(audio);
    }
and HiRecordSoundActivity.java will take back the control. 
It will **trigger the algorithm** and **save the sound fingerprints** in the local DB:

    @Override public void onFinishRecording(ArrayList<Short> audio) {
        HiAlgorithm algorithm = new HiAlgorithm();
        List<String> soundHash = algorithm.transformSound(fileName, audio);

        for (String hash : soundHash) {
            HiDBUtils.saveHashAndSound(hash, fileName, 0);
        }
    }

<a name="matched" />

### Matched sound alert

[HiMatchedActivity.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMatchedActivity.java) 
is the Activity that is called each time a sound is matched by the background Service 
[HiMainService.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMainService.java).

The only task it does is to show an image (fixed for the moment) and to take the sound name from the Intent Extras:

    soundNameView.setText(getIntent().getStringExtra("soundName"));

<img src="https://github.com/hearitteam/hearitapp/blob/master/wiki_res/screenshots/5_match.png" alt="HiMatchedActivity" height="308" width="180">

This Activity is launched from [HiMatchedReceiver.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMatchedReceiver.java) which extends Android [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) to intercept the Broadcast Message (everis.com.hearit.matchedSound) sent by **HiMainService.java**.

<a name="algorithm" />

### Matching algorithm processing

[HiMainService.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/HiMainService.java) is the background service responsible for the detection of sounds.
It launches another thread [HiMatchingThread.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiMatchingThread.java) on which sounds are retrieved and processed by HearIt algorithm.

For each chunk of sound data, **matchChunk** method is called on [HiMatchingAlgorithm.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiMatchingAlgorithm.java). This method calls 
    
    private String calculateHash(ArrayList<Short> audio)
 
which implements the real algorithm logic.
The algorithm is divided into several steps:
1. <a name="fft" href="#fft">Transform time-domain sound data into frequency domain (STFT)</a>

#### Transform time-domain sound data into frequency domain (STFT)
First we create an array of complex numbers with imaginary part set to 0:

        //For all the chunks:
        for (int i = 0; i < HiSoundParams.CHUNK_SIZE; i++) {
            //Put the time domain data into a complex number with imaginary part as 0:
            complex[i] = new Complex(audio.get(i), 0);
        }

and then we perform a FFT on it and we put the result on a matrix of Complex numbers:

        //Perform FFT analysis on the chunk:
        matrix = FFT.fft(complex);

> **NOTE: _At the real-time detection step we perform all the algorithm for every chunk of data and we try to match each audio buffer. This means that the matrix will be filled only with one single array of Complex numbers (so it is itself an array). This is different from the algorithm applied when recording a sound (in [HiAlgorithm.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiAlgorithm.java)) where all the matrix is filled and every chunk of data is then analysed and transformed into a fingerprint to be saved into the local db)._**

As this is done for each chunk of data, we have just performed a [Short-time Fourier transform](https://en.wikipedia.org/wiki/Short-time_Fourier_transform).


1. <a name="fingerprint" href="#fingerprint">Fingerprint calculation</a>

Before seeing how the sound fingerprint is created, we need to understand the concepts of bins. The human ear is capable of hearing from 20 Hz to 20000 Hz.

The actual lowest and highest limits handled by the application right now are defined as static parameters at 400 Hz and 10000 Hz. This is the range between the human ear is capable of distinguishing sounds.

The 400 to 10000 range has been divided in different bins. Method is called from [HiAlgorithmUtils.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiAlgorithm.java)

    public static int[] generateLogSpace(int min, int max, int logBins) {
        double logarithmicBase = Math.E;
        double logMin = Math.log(min);
        double logMax = Math.log(max);
        double delta = (logMax - logMin) / logBins;
        //int[] indexes = new int[logBins + 1];
        double accDelta = 0;
        int[] RANGE = new int[logBins + 1];
        for (int i = 0; i < logBins; i++) {
            RANGE[i] = (int) Math.pow(logarithmicBase, logMin + accDelta);
            accDelta += delta;// accDelta = delta * i
        }
        RANGE[logBins] = HiSoundParams.UPPER_LIMIT;
    
        //for (int r : RANGE) {
        //HiUtils.log("HiAlgorithm", "Bins: " + r);
        //}
    
        return RANGE;
    }

Bin ranges are calculated logarithmically, so that bins closer to the upper limit have a wider range than bins closer to the lower limit. This logic simulates once more the human ear, which it is more able to distinguish similar sounds at lower frequencies than it is at higher frequencies.

The number of bins is determined by a static parameter which has been set to 8 as a default. The less the bins, the more the risk to wrongly match different sounds. The more the bins, the more the risk to wrongly not match the same sound.

Let’s now see how the fingerprint is created:

    for (int k = HiSoundParams.MIN_K; k < HiSoundParams.MAX_K; k++) {
        float freq = HiSoundParams.FREQ_RES * (k + 1);
    
        double mag = Math.sqrt(
                (matrix[k].re() * matrix[k].re()) + (matrix[k].im() * matrix[k].im())
        );

        //Find out which range we are in:
        int bin = HiAlgorithmUtils.getIndex(HiSoundParams.RANGE, freq);
    
        double power = mag * mag;
        //Save the highest power and corresponding frequency:
        if (power > highScores[bin]) {
            //HiUtils.log("Saved highscore", "mag: " + mag + " freq: " + freq);
            highScores[bin] = power;
            recordPoints[bin] = (int) freq;
        }
    }

For every possible frequency between the lower and upper limit, we calculate the power of that frequency for the given sound.
For every bin range, we register only the frequency having the highest power
So for every chunk of sound, we register the 8 frequencies (one for each bin range) having the highest power
Finally an hash is generated with the given results (at the moment the hash is a simple concatenation of the frequencies), obtaining the sound fingerprint.

1. <a name="matchinglogic" href="#matchinglogic">Matching logic</a>

After the calculateHash method returns the hascode, the actual matching method is called

    return PartialMatched(allSound, hash);

In this method we compare every frequency of the given sound with every frequency of the recorded sounds list.
Then, if the percentage of identical frequencies is higher:

    private List<String> PartialMatched(List<HiSound> allSound, String hash) {
    
        List<String> soundMatched = new ArrayList<>();
    
        String[] hashSplit = hash.split(" ");
    
        int[] arrayHash = new int[hashSplit.length];
        for (int i = 0; i < hashSplit.length; i++) {
            arrayHash[i] = Integer.parseInt(hashSplit[i]);
        }
    
        for (int i = 0; i < allSound.size(); i++) {
    
            int countEquals = 0;
            int[] soundArrayHash = allSound.get(i).getArrayHash();
            HiSound sound = allSound.get(i);
    
            for (int j = 0; j < soundArrayHash.length; j++) {
                if (arrayHash[j] == soundArrayHash[j]) {
                    countEquals++;
                }
            }
    }

Then, if the percentage of identical frequencies is higher than 77% (parameter in [HiSoundParams.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiSoundParams.java)), the sound is added to the list of matched sounds:

    int percentage = ((countEquals * 100) / soundArrayHash.length);

    if (percentage >= HiSoundParams.PERCENTAGE_MATCHED) {
        String soundName = sound.getName();
        if (!soundMatched.contains(soundName)) {
            soundMatched.add(soundName);
        }
        // HiUtils.log("HiMatchingAlgorithm", "matched: " + hash + "   with: " + soundName);
    }

> **NOTE: _The percentage of matched frequencies is influenced by the recorded sound length. So, in order to be inserted in the sound matched list, a longer sound needs more matched frequencies than a shorter one._**

The list is then returned to the main thread [HiMatchingThread.java](https://github.com/hearitteam/hearitapp/blob/master/mobile/src/main/java/everis/com/hearit/sound/HiMatchingThread.java), which is still listening.
Since there might be more sounds that match the chunk, for every returned list of matched sounds, this method updates the count value of every matched sound in the matchedMap. The first matched sound that gets more counts than the MATCHED_HITS_THRESHOLD is the winner! Recording is stopped and “Matched sound alert” is called.

    if (!matchedSounds.isEmpty()) {
    
        Integer maxMatched = 0;
    
        for (String s : matchedSounds) {
    
            Integer count = matchedMap.get(s);
    
            if (count == null) {
                count = 1;
            } else {
                count++;
            }
    
            matchedMap.put(s, count);
    
            if (count >= HiSoundParams.MATCHED_HITS_THRESHOLD && count > maxMatched) {
                maxMatched = count;
                matchedSound = s;
            }
        }
    
        if (matchedSound != null) {
            isRecording = false;
        }
    
    }

If for a few consecutive times there is no match between the listened sound and the recorded sounds list, the hashMap gets cleaned. This way new catched sounds will not be influenced by previous sounds counting

    [...]
    } else {
        mismatched++;
    
        if (mismatched >= HiSoundParams.MISSING_BEFORE_RESET) {
            mismatched = 0;
            matchedMap = new HashMap<>();
            //HiUtils.log("HiMatchingAlgorithm", "clear map");
        }
    }
