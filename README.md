# ripelme-xjdd-models

Public model artifacts for the (private) [`luoolu/ripelme-xjdd`](https://github.com/luoolu/ripelme-xjdd) desktop app.

Hosts SAM2.1 ONNX bundles (encoder + decoder + config.yaml) for the auto-labeling feature, plus mirrors of other models. **Public** so the app's `urllib.request.urlretrieve` can download without auth.

## Releases
See https://github.com/luoolu/ripelme-xjdd-models/releases — each release is a versioned bundle.

## License
Each artifact retains the upstream license:
- SAM2.1: Apache-2.0 (Meta).
- ONNX export by [samexporter](https://github.com/vietanhdev/samexporter) (MIT).
