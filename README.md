# test-models

Model files used by the Test app's on-device watch, served through jsDelivr.
They are Google's public MediaPipe models, byte-identical to the copies Google publishes at
`storage.googleapis.com/mediapipe-models/` (Apache License 2.0, see LICENSE). No code, no data.

| file | source |
|---|---|
| face_landmarker.task | face_landmarker/face_landmarker/float16/1 |
| efficientdet_lite0.tflite | object_detector/efficientdet_lite0/int8/1 |
| selfie_segmenter.tflite | image_segmenter/selfie_segmenter/float16/latest |
| hand_landmarker.task | hand_landmarker/hand_landmarker/float16/1 |

`*.gz` = the same files gzipped (`gzip -9 -n`), plus the MediaPipe Tasks Vision 1.4.0 engine
(`vision_wasm_internal.wasm/.js` from the npm package `@mediapipe/tasks-vision@1.4.0`, Apache 2.0), gzipped.
