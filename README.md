# CellScan — Nuclei Segmentation AI (Frontend)

Front end of **CellScan**, my undergraduate thesis (TCC). It is a React web application to authenticate users, select microscopy images or upload files, request segmentation from the back end and view the morphometric results.

![React](https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Azure Static Web Apps](https://img.shields.io/badge/Azure%20Static%20Web%20Apps-0078D4?logo=microsoftazure&logoColor=white)

> 🔗 **Back end:** [Nuclei-Segmentation-AI](https://github.com/Mateus-Oliveira-Monteiro/Nuclei-Segmentation-AI) · 📄 **Thesis and slides:** [docs/tcc in the back-end repository](https://github.com/Mateus-Oliveira-Monteiro/Nuclei-Segmentation-AI/tree/master/docs/tcc)

> [!NOTE]
> **Project status: offline.** The front end was published on Azure Static Web Apps during the thesis, and the cloud resources were shut down afterwards to avoid costs. There is no live demo, but the app can be run locally (see below).

![Sample result shown by the interface](https://github.com/Mateus-Oliveira-Monteiro/Nuclei-Segmentation-AI/raw/master/static/results/campo_3_result.png)

## Overview

The front end is a SPA built with Vite and React 19. It does not run the AI model in the browser; its job is to provide the interface and consume the back end's Flask API.

The user can:

- sign in with the credential configured in the back end's environment;
- select a predefined image;
- upload a TIFF, PNG or JPEG of up to 50 MB;
- follow the processing;
- view the nuclei count, statistics, overlay and histogram;
- download the CSV, the segmented image and the histogram.

## Architecture and flow

```mermaid
flowchart TD
    N([Browser]) -->|login · Bearer token| F[React + Vite front end]
    F -->|POST /api/segment<br/>or /api/upload-and-segment| B[Flask + StarDist back end]
    B -->|overlay · histogram · CSV · statistics| S[(Azure Blob Storage<br/>or back-end disk)]
    S -->|URLs| F
```

```mermaid
stateDiagram-v2
    [*] --> CheckToken: token in localStorage?
    CheckToken --> Login: no / invalid
    CheckToken --> Dashboard: GET /api/verify-token OK
    Login --> Dashboard: POST /api/login
    Dashboard --> Processing: pick a sample or upload a file
    Processing --> Results: JSON with count, statistics and URLs
    Processing --> Dashboard: error (shown on screen)
    Results --> Dashboard: new analysis
    Dashboard --> Login: logout / expired token
```

### Startup

1. `main.jsx` mounts the `App` component.
2. `App` looks for a session token saved in `localStorage`.
3. If there is a token, the front end calls `GET /api/verify-token`.
4. An invalid or expired token clears the session and shows the login screen.
5. A valid token unlocks the analysis dashboard.

### Analyzing a predefined image

1. The user picks a sample.
2. The front end sends `image_name` to `POST /api/segment`.
3. The back end loads the registered TIFF and runs StarDist inference.
4. The front end renders the returned data and builds the result URLs.

### File upload

1. The user selects or drags a file into the upload area.
2. The component validates extension and size before sending.
3. The front end sends the file in the multipart field `file` to `POST /api/upload-and-segment`.
4. The back end processes the temporary file and returns the same kinds of results.

## Authentication in the front end

The front end contains no password, connection string or private key. The credential is validated only by the back end.

After login, the returned token is saved in `localStorage` under the key `nuclei_auth_token` and sent like this:

```text
Authorization: Bearer <SESSION_TOKEN>
```

Treat the token as sensitive data. Don't include it in screenshots, logs, issues, commits or documentation.

## API configuration

Create a local `.env` file from `.env.example`:

```bash
cp .env.example .env
```

Set only the back end's public URL:

```text
VITE_API_BASE_URL=http://localhost:5000
```

In production, use the URL of the back end's App Service or gateway. The value is embedded in the bundle at build time, so never put secrets in this variable.

Vite only exposes variables that start with `VITE_` to the front end. Azure keys, passwords, long-lived tokens and connection strings must never be added to this file.

## Project structure

```text
.
├── index.html                 # Initial HTML document
├── package.json               # Dependencies and scripts
├── vite.config.js             # Vite configuration
├── eslint.config.js           # ESLint rules
├── .env.example               # Example without secrets
├── public/                    # Static public files
└── src/
	 ├── main.jsx               # Application entry point
	 ├── App.jsx                # State, authentication, API calls and results
	 ├── App.css                # Layout, components and visual theme
	 ├── index.css              # Reset and global styles
	 ├── components/
	 │   ├── Login.jsx          # Authentication form
	 │   └── ImageUpload.jsx     # Upload, drag-and-drop and validation
	 └── assets/images/
		  └── tiff images/       # PNG previews of the predefined images
```

## Application state

`App.jsx` manages:

- `authToken`: current session token;
- `activeTab`: predefined image or upload mode;
- `selectedPreset`: selected registered image;
- `uploadedFile`: file chosen by the user;
- `isLoading`: locks the interface during the request;
- `result`: successful API response;
- `error`: message shown when the request fails.

The `ImageUpload` component also validates:

- `.tif`, `.tiff`, `.png`, `.jpg` and `.jpeg` extensions;
- a maximum size of 50 MB;
- selection through a dialog or drag-and-drop;
- removing the file before processing.

## API contract consumed

### Login

`POST /api/login` receives the credential typed by the user and returns a token. The front end neither knows nor documents the credential's value.

### Predefined image

```http
POST /api/segment
Authorization: Bearer <SESSION_TOKEN>
Content-Type: application/json
```

```json
{"image_name": "Campo 1"}
```

### Upload

```http
POST /api/upload-and-segment
Authorization: Bearer <SESSION_TOKEN>
Content-Type: multipart/form-data
```

Field sent: `file`.

### Response used by the interface

```json
{
  "success": true,
  "image_name": "Campo 1",
  "nuclei_count": 223,
  "statistics": {
	 "mean_area": 0,
	 "median_area": 0,
	 "min_area": 0,
	 "max_area": 0,
	 "std_area": 0,
	 "mean_diameter": 0,
	 "mean_solidity": 0
  },
  "result_image_url": "<OVERLAY_URL>",
  "histogram_url": "<HISTOGRAM_URL>",
  "csv_download_url": "<CSV_URL>",
  "nuclei_data": []
}
```

When the API returns a relative path, `App.jsx` combines it with `VITE_API_BASE_URL`. Absolute URLs are used as-is.

## Theme and visual experience

The current theme uses dark graphite surfaces, slate blue for primary actions, soft green for positive states and a subtle copper for warnings. The layout stays responsive on smaller screens, with visual states for:

- login and authenticated session;
- tabs and sample selection;
- drag-and-drop;
- processing in progress;
- validation or communication errors;
- results and downloads.

## Local development

Requirements: a Node.js version compatible with Vite 6.

```bash
npm install
npm run dev
```

Open the URL shown by Vite. The back end must also be running and reachable at the URL set in `VITE_API_BASE_URL`.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Starts the dev server with hot reload. |
| `npm run build` | Builds the production bundle in `dist/`. |
| `npm run preview` | Serves the production bundle locally. |
| `npm run lint` | Runs ESLint. |

## Deploying to Azure Static Web Apps

> These are the steps that were used during the thesis. The Azure resources are currently shut down.

1. Configure the pipeline to use `Nuclei-Segmentation-AI-Front` as the app directory.
2. Set the `VITE_API_BASE_URL` variable in the build environment settings.
3. Run `npm run build` in the pipeline.
4. Publish the `dist/` folder generated by Vite.
5. Make sure the back end allows CORS requests from the published domain.
6. After publishing, test login, upload, predefined images and downloads.

Never put secrets in `VITE_*` variables: they are visible in the JavaScript delivered to the browser.

## Troubleshooting

- `401`: missing, invalid or expired token; sign in again.
- Network error: check `VITE_API_BASE_URL`, back-end availability and CORS.
- Upload rejected: check the extension and the 50 MB limit.
- Result without image: check that the URLs returned by the API are reachable from the browser.
- `.env` change has no effect: restart Vite, since variables are read at build time.

## Security

- Don't commit `.env`.
- Don't include passwords, tokens, connection strings or API keys in the front end.
- Treat the token stored in the browser as sensitive data.
- Use HTTPS for the front end and back end in production.
- Restrict CORS to the front end's official domain.
