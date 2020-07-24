# Understand:
1. Remember ```npm run install-server``` before get started.
2. MP3 files will be create in ```server/server/mp3/mp3/``` by ```server/server/mp3/txtTOspeech.js```
3. You need to run server along with frontend to serve the mp3
4. **All of your mp3 files are/and should be saved in ```server/server/mp3/mp3/```**
5. **In a nutshell, add any mp3 file into server/server/mp3/mp3. Run server. Then you can access them at localhost:3001/mp3/fileName**

# How to use:
## Backend
1. ```cd server/server/mp3```
2. Edit **txtTospeech.js**

```js
/**    EDIT THIS ARRAY BY ADDING ANOTHER ELEMENT that you want to translate into speech
 * Array to translate:
 * fileName: name of the mp3 file (that will be save under ./mp3 folder)
 * txt: text to translate to speech
 * 
 * Run "node txtTOspeech.js" in this mp3 folder (remember to cd into it)
 */
const txtToTranslate = [
    {
        fileName: 'a',
        txt: 'a'
    },
    {
        fileName: 'b',
        txt: 'b'
    },
    {
        fileName: 'testfileName',
        txt: 'this is a test STRING that will get translate into mp3 in the mp3 folder'
    },
     ...
]
```

3. Run ```node txtTOspeech.js``` in the ```server/server/mp3``` folder you are already in.

4. ```cd``` back to ```IBMScholars``` folder directory
5. ```npm run server```

## Error:
Some time you will get this
![image](https://user-images.githubusercontent.com/18486562/88424914-4806f400-cda3-11ea-9928-2e50fc48c716.png)
Keep running ```node txtTOspeech.js``` until all of your files are created
![image](https://user-images.githubusercontent.com/18486562/88424999-78e72900-cda3-11ea-865f-96f082f9b2be.png)

## Frontend:
1. Must have 
```js 
const {base_URL} = require('../../const')
```

2. Sample frontend-code
```js
import React, {useState, useEffect} from 'react';
const {base_URL} = require('../../const')

export default function Sample(props) {
  return (
    <div>
      <audio controls>
        <source src={base_URL+'/mp3/a'} type="audio/mp3"/>
        Your browser does not support the audio tag.
      </audio>
      <audio controls>
        <source src={base_URL+'/mp3/b'} type="audio/mp3"/>
        Your browser does not support the audio tag.
      </audio>
    </div>
  );
}
```

***Notice*** : ```src={base_URL+'/mp3/a'}``` where ```"a"``` is the mp3 file name

If you have a ```testSounds.mp3``` then ```src={base_URL+'/mp3/testSounds'}```
