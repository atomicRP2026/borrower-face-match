# Library borrowing: 1:1 verify

Compares a live capture with one reference photo for the borrower and says pass or fail, with the reason.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Recipes

### 1. Run it

Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync. Plug in an arm64 phone and run the `app` configuration. Pick a reference photo and a live photo; the result shows up under the buttons.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.78 and liveness is 0.50. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own borrower flow

A self-service desk recognises a registered borrower so they can check out without scanning a card. Change the strings and the decision callback; the engine calls stay the same. Children outgrow their enrolment photo quickly. Re-enrol under-16s once a year.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android
