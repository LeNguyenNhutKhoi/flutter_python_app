# AI Sign Language Translator App

A Flutter mobile app with a Python (Flask) backend. The app sends camera frames to the backend, which detects hand landmarks with MediaPipe, predicts the sign with an LSTM model (TensorFlow/Keras), corrects the text with LanguageTool and sends it back. The app shows the text and reads it aloud.

The app also includes a community section (posts, comments, user profiles) and a camera text translator (OCR, Vietnamese to English).

## Features

**Sign language translation**
- Front camera capture in the Flutter app, frames sent to `POST /process_frame`
- Hand landmark detection with MediaPipe Holistic (21 points × 3 coordinates × 2 hands = 126 values per frame)
- LSTM model predicts one sign from every 10 frames (confidence threshold 0.7)
- Grammar correction with `language_tool_python`
- Text-to-speech of the result with `flutter_tts`

**Other app features**
- Google sign-in with Firebase Authentication
- Communities, posts (text, link, image), comments and user profiles (Cloud Firestore, Firebase Storage)
- Camera text recognition with Google ML Kit, translation from Vietnamese to English and text-to-speech
- Text-to-speech page for typed text

**Supported signs** (folders in `captured_data/`)
`again`, `cat`, `eat`, `find`, `finish`, `h`, `hello`, `i`, `k`, `more`, `my`, `name`, `o`, `please`, `see you later`, `thank you`, `want`, `yes`

## Technologies

| Part | Stack |
|------|-------|
| Mobile app | Flutter (Dart SDK ^3.5.3), Riverpod, Routemaster, camera, http, flutter_tts, Firebase (Auth, Firestore, Storage), Google ML Kit, translator |
| Backend | Python 3, Flask, MediaPipe, OpenCV, NumPy, Pillow, TensorFlow/Keras, language-tool-python |
| Training | scikit-learn, TensorBoard, matplotlib, seaborn |

## Architecture

```
Flutter app (camera)
   │  POST /process_frame  {"image": "<base64 JPEG>"}
   ▼
Flask server (mainTest2.py, port 5001)
   ├─ MediaPipe Holistic → 126 hand keypoints per frame
   ├─ buffer 10 frames → LSTM model (improved_train_model.keras)
   └─ LanguageTool grammar correction
   │  {"text": "<detected sign>"}
   ▼
Flutter app shows the text and reads it aloud
```

## Project structure

```
flutter_python_app/
├── flutter_python/                        # Flutter app
│   ├── lib/
│   │   ├── main.dart, router.dart, firebase_options.dart
│   │   ├── appCore/                       # common widgets, constants, providers, page_option.dart
│   │   ├── features/
│   │   │   ├── auth/                      # Google sign-in
│   │   │   ├── community/, feed/, home/, post/, user_profile/
│   │   │   ├── translate/                 # image_translate.dart (OCR), translate_text_to_speech.dart
│   │   │   └── translateTheAction/        # translateTheAction.dart (sign language camera)
│   │   ├── models/, responsive/, theme/
│   ├── asset/                             # images, fonts, PlantUML class diagram
│   └── pubspec.yaml
└── Sign-Language-Translator-main 2/       # Python backend and model
    ├── mainTest2.py                       # Flask server used by the app (/process_frame)
    ├── main.py                            # desktop version: OpenCV window, sentence building, pyttsx3
    ├── all_functions.py                   # landmark drawing, image processing, keypoint extraction
    ├── collection_data_step_from_camera.py  # record training data from the webcam
    ├── train_collected_data_for_model.py  # train the LSTM model
    ├── captured_data/<sign>/<sequence>/<frame>.npy
    ├── improved_train_model.keras         # model used by mainTest2.py and main.py
    └── requirements.txt
```

## Getting started

### 1. Backend

```bash
cd "Sign-Language-Translator-main 2"
pip install -r requirements.txt
python mainTest2.py
```

The server listens on `0.0.0.0:5001`. Run it from this folder, because it reads the sign labels from `captured_data/`. LanguageTool uses its public API, so the server needs internet access.

### 2. Flutter app

1. Set the backend address in `lib/features/translateTheAction/translateTheAction.dart`. It is currently hard-coded:
   ```dart
   Uri.parse('http://10.26.16.10:5001/process_frame')
   ```
   Replace `10.26.16.10` with the IP of the machine running the server (phone and server on the same network).
2. Install packages and run:
   ```bash
   cd flutter_python
   flutter pub get
   flutter run
   ```
3. The app uses the Firebase project in `lib/firebase_options.dart`. To use your own project, run `flutterfire configure`.

In the app, open the settings page (`/setting`) to reach the sign language camera, the camera text translator and the text-to-speech page.

### 3. Desktop version (optional)

`main.py` runs everything on a computer with a webcam: it shows an OpenCV window, builds sentences of up to 5 signs, joins letters into words and reads each sign aloud. It also needs `pip install pyttsx3`. Press `q` to quit.

## Training your own signs

1. Edit `actions` in `collection_data_step_from_camera.py` (for example `np.array(['hello'])`) and run it. It records 20 sequences of 10 frames per sign into `captured_data/`.
2. Install the training packages: `pip install scikit-learn matplotlib seaborn`.
3. Run `train_collected_data_for_model.py`. It trains a 3-layer LSTM (64-128-64) with BatchNormalization and Dropout, uses early stopping, logs to `logs/fit/` for TensorBoard, saves `improved_train_model.keras` and prints the test accuracy. The script imports matplotlib and seaborn, so they must be installed even though no plot is drawn.

## Known limitations

- The Flask server returns one sign per request; sentence building is only in `main.py`.
- The backend address is hard-coded in the app.
- Sign labels come from the folder order of `captured_data/`, so train and run the server with the same folder.

## Future enhancements

- More signs and other sign languages
- Return full sentences from the Flask server
- On-device inference (`tflite_flutter` is already a dependency)
- Configurable backend address and cloud deployment
