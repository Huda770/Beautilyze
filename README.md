# Beautilyze

Beautilyze keeps its mobile app and Python API in one repository:

- `mobile/` — Expo and React Native app
- `backend/` — Flask API, skin type model, recommendation data, and SQLite database

  ## Screenshots of the app
  
  ### Welcome Screen
  <img width="393" height="838" alt="image" src="https://github.com/user-attachments/assets/e1b2d13e-7858-4a20-b5b6-3ddb0cf67313" />
  
  ### Set up Skin profile 
  <img width="393" height="838" alt="image" src="https://github.com/user-attachments/assets/060fd11d-120c-4e92-9a39-996e7c9f0058" />
  
 ### Analysis 
<img width="383" height="828" alt="image" src="https://github.com/user-attachments/assets/f4ca89fd-94fe-4321-82d2-eae8affa3cc3" />

### Skin Results and Product Recommendations 
<img width="393" height="838" alt="image" src="https://github.com/user-attachments/assets/cace479f-5310-4e2a-a4eb-d9635ff994f4" />

### Skin care routines
<img width="383" height="828" alt="image" src="https://github.com/user-attachments/assets/33e43941-a04f-45f8-a257-eb58e54a47d0" />

### Example of Routines 
<img width="393" height="838" alt="image" src="https://github.com/user-attachments/assets/9e42d5d4-c5dd-4876-8260-57eba228a019" />






  

## Run the backend

From `backend/`, start the API with `python app.py`. It listens on port `5000` and exposes `/health`, `/predict`, and the account routes `/auth/register`, `/auth/login`, `/auth/me` (GET/PUT), and `/auth/logout`. Uploads larger than 20 MB are rejected. The backend uses local OpenCV face checks and the bundled PyTorch model; it does not require an external AI API key.

Required backend assets include `skin_type_model.pth`, `class_names.json`, `RecLogic.csv`, and `skincare.db`.

## Run the mobile app

From `mobile/`, run `npm install` and `npm start`. Check changes with `npm run lint` and `npx tsc --noEmit`. The app uses the Expo development host to reach the backend by default. If needed, copy `.env.example` to `.env` and set `EXPO_PUBLIC_API_URL` to the development computer's reachable address. Keep the phone and computer on the same Wi-Fi network.

The app has Home, Analyze, Routine, and Profile tabs. Create an account or sign in from Profile. The Flask API stores accounts and age preferences in `backend/skincare.db`; passwords are saved as Werkzeug password hashes, and bearer-session tokens are stored as SHA-256 hashes with a 30-day expiry. Sign-out revokes the current session. On iOS and Android, the app stores the session token with Expo SecureStore. On web, sign-in lasts until the page is refreshed. Analysis results, skin goals, allergy exclusions, and routines remain in app memory for the current session and are not saved to an account. The skin model is an image classifier, not a generative AI/chat model.

After 10 failed sign-ins within 15 minutes from one address or for one email, `/auth/login` answers 429 until the window passes. These counts are kept in memory per server process. Behind a reverse proxy, every client shares the proxy's address unless the proxy forwards the client address.

For a public deployment, serve the API over HTTPS and set `CORS_ORIGINS` to a comma-separated list of the web origins allowed to call it (for example `https://app.example.com`). When it is unset, any origin is allowed, which is meant for local development only. The local Expo development setup uses HTTP on a trusted Wi-Fi network and is intended for development, not production. Password reset and email verification are not implemented.

## Allergies and sensitivities

Add ingredient names in the combined "Allergies and sensitivities" field in Profile. The list is sent to `/predict` and applied before product ranking. The API accepts the legacy separate `sensitivities` field for compatibility. Matching ignores case, punctuation, and spacing and checks complete ingredient phrases; alternate names must be entered separately. Changing the list hides a previous result, including a result from a request that was still in progress.

The catalogue contains selected ingredients rather than verified complete ingredient labels. Filtering cannot guarantee that a product is allergen-free; users should review the product label.

## Skin type model labels and verification

The model output order is `combination`, `dry`, `oily`, as defined in `backend/model_config.py` and `backend/class_names.json`. The backend checks that the configured checkpoint has a matching three-output head at startup.

From `backend/`, verify the checkpoint with:

```bash
python verify_model.py
```

Training expects separate `Dataset/train` and `Dataset/valid` folders, each with the same three class folders: `combination`, `dry`, and `oily`. Run `python train.py` from `backend/`; it saves a candidate as `skin_type_model_3class.pth` and does not overwrite the configured checkpoint. Keep any `Dataset/test` images separate from training and model selection. Run `python evaluate.py` only after pointing `CHECKPOINT_NAME` in `model_config.py` to the candidate you intend to evaluate.

The repository does not currently include the image dataset. The configured checkpoint has three outputs, but its training labels and held-out accuracy are not independently documented here.


## Dataset

The dataset is not stored in this repository because of its size and because it contains face photos.

[Download the dataset (Google Drive)](https://drive.google.com/file/d/1joS2cIpk--utd1_8xB4dWQsUeTZ8Cnv0/view?usp=drive_link)

Access is restricted: request access through the link, and the team will approve it.
## Recommendations and user guidance

Skin goals are selected by the user and guide product recommendations; they are not detected from the photo. Recommendations use `RecLogic.csv` and the SQLite product catalogue (`python setup_db.py` rebuilds it from `products.py`), including skin suitability, ingredient matching, selected categories, and allergy/sensitivity exclusions. Photo-based skin type estimates are informational and are not medical diagnoses.
