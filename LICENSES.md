# Licences

**EGO, built by Aksu.** All rights reserved. The code is not public. Ask before you pass EGO on or use parts of it.

EGO does not contain the parts below; the setup (`EGO_Setup.exe`) fetches them from their makers.

| Part | For | Licence |
|---|---|---|
| Python 3.14 | runs EGO | PSF |
| Microsoft C++ runtime (msvc-runtime) | the packages below | Microsoft's redistributable terms |
| claude-agent-sdk | the engine | code MIT; the Claude program inside it: Anthropic's commercial terms |
| anthropic | test of the key | Apache-2.0 |
| pywebview, pythonnet, Microsoft WebView2 | the window | BSD-3, MIT, Microsoft's terms |
| comtypes, psutil, pillow, websockets | Windows, pictures, the browser | MIT, BSD-3, MIT-CMU, BSD-3 |
| numpy, onnxruntime, soundfile, sounddevice | sound and models | BSD-3, MIT, BSD-3, MIT |
| faster-whisper, model large-v3-turbo | hearing | MIT |
| sherpa-onnx (k2-fsa) | "Hey EGO", voice ID | Apache-2.0 |
| keyword model zipformer-gigaspeech-3.3M (k2-fsa) | "Hey EGO" | Apache-2.0 by its makers; **trained on GigaSpeech, whose audio is licensed for non-commercial research: do not use it commercially** |
| CAM++ speaker model (3D-Speaker, Alibaba) | voice ID: only its owner's voice | Apache-2.0; trained on VoxCeleb (interviews from YouTube; the dataset's metadata CC BY-SA 4.0, the audio belongs to its owners) |
| Supertonic 3 (Supertone Inc.), its ten voices | speaking | code MIT; **the model BigScience Open RAIL-M: rules for its use, see below** |

EGO's own program files are compiled with Nuitka (Kay Hayen and contributors). What Nuitka puts into them is AGPL-3.0 with the Nuitka Runtime Library Exception, which allows it in programs that are not open.

## Supertonic 3: rules that also bind you
EGO speaks with the model **Supertonic 3**, Copyright (c) 2026 Supertone Inc., under the **BigScience Open RAIL-M** licence of August 18, 2022. `voice/supertonic.py` follows Supertone's example code (MIT, Copyright (c) 2025 Supertone Inc.). EGO uses the model unchanged.

The whole licence is in `voice/models/supertonic-3/LICENSE` after the setup, and at <https://huggingface.co/Supertone/supertonic-3/blob/main/LICENSE>. **Whoever uses EGO's voice, or passes it on, is bound by its paragraph 5 and its Attachment A.** You may not use the model or what it speaks:

- (a) in a way that breaks a law or regulation that applies;
- (b) to exploit or harm minors, or to try to;
- (c) to make or spread information that can be proved false, in order to harm others;
- (d) to make or spread personal data that can be used to harm somebody;
- (e) to make or spread content without saying, clearly and understandably, that a machine made it;
- (f) to defame, disparage or harass others;
- (g) to impersonate others without their consent (deepfakes);
- (h) for fully automated decisions that harm somebody's legal rights or create or change a binding duty;
- (i) to discriminate against or harm people for their behaviour or for known or predicted personal traits;
- (j) to exploit weaknesses of a group (age, social, physical or mental traits) so that a person of it may be harmed physically or mentally;
- (k) to discriminate against people for legally protected characteristics;
- (l) for medical advice or the reading of medical results;
- (m) for justice, law enforcement, immigration or asylum, such as predicting that somebody will commit fraud or a crime.

This list is a short form; the text of the licence counts. Who passes the model on has to pass these rules and a copy of the licence on as well. The model comes without any warranty.

### Supertone's example code (MIT License)
`voice/supertonic.py` follows this code (<https://github.com/supertone-inc/supertonic>), so its notice comes along:

```
MIT License

Copyright (c) 2025 Supertone Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
