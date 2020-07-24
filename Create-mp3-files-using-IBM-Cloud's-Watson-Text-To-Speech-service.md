## Understand:
1. Remember ```npm run install-server``` before get started.
2. MP3 files will be create in ```server/server/mp3/mp3/``` by ```server/server/mp3/txtTOspeech.js```

## How to use:
1. ```cd server/server/mp3```
2. Edit txtTospeech.js

```js
/**
 * Array to translate:
 * fileName: name of the mp3 file (that will be save under ./mp3 folder)
 * txt: text to translate to speech
 */
const txtToTranslate = [
    {
        fileName: 'a',
        txt: 'a'
    },
    {
        fileName: 'b',
        txt: 'b'
    }
]
```