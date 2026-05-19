# Banking Assistant POC Deployment Guide

This guide walks you through:
1. Pushing your local files to a private/public **GitHub repository** (even if you don't have Git installed locally).
2. Deploying your containerized POC directly to **Google Cloud Run** so you can present it to stakeholders.

---

## Part 1: Uploading Code to GitHub

Since Antigravity is not approved on your office machine, getting the code onto GitHub allows you to securely pull or access it from anywhere. 

### Method A: Using GitHub Web UI (No Git installation required!)
Since this project is extremely lightweight (only 5 files), you don't even need the Git command line installed to push it to GitHub:

1. Log in to [GitHub](https://github.com/) in your browser.
2. Click **New** to create a new repository.
   - Name it `banking-assistant-poc`.
   - Set it to **Private** (or Public).
   - *Do NOT initialize it with a README, .gitignore, or license.*
3. Once created, you will see a page with a link: `"uploading an existing file"`. Click that link!
4. Simply drag and drop the following 5 files from your local folder (`c:\Users\shpav\.gemini\antigravity\scratch\banking-assistant`) directly into the browser upload window:
   - `index.html`
   - `styles.css`
   - `app.js`
   - `Dockerfile`
   - `cloudbuild.yaml`
5. Click **Commit changes**. Your code is now safely on GitHub! You can log in and clone/download it from your office machine.

### Method B: Using Git Command Line (If installed)
If you have Git installed on your terminal, run the following in your project folder:
```bash
# Initialize repository
git init -b main

# Add files
git add index.html styles.css app.js Dockerfile cloudbuild.yaml

# Commit
git commit -m "feat: initial banking assistant POC setup with docker"

# Link and push to GitHub (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/banking-assistant-poc.git
git push -u origin main
```

---

## Part 2: Deploying to Google Cloud Run (GCP)

Deploying a containerized static site via Nginx is the standard corporate way to showcase high-fidelity frontends. 

### Prerequisites
1. Create a free-tier project in the [Google Cloud Console](https://console.cloud.google.com/).
2. Install the [Google Cloud SDK (gcloud CLI)](https://cloud.google.com/sdk/docs/install) on your machine.
3. Enable the **Cloud Build** and **Cloud Run** APIs in your GCP Project:
   ```bash
   gcloud services enable cloudbuild.googleapis.com run.googleapis.com
   ```

### Step 1: Deploy with One Command using Cloud Build
We have pre-configured a `cloudbuild.yaml` file for you. Simply run this single command in your terminal from the project directory:

```bash
gcloud builds submit --config=cloudbuild.yaml --project=YOUR_GCP_PROJECT_ID
```

*This command automatically:*
- Uploads the code to GCP.
- Packages it as a secure Docker container using the `Dockerfile` we created.
- Pushes it to Google Container Registry (GCR).
- Deploys it as a live website on **Cloud Run**.

### Step 2: Access Your Live Demo
Once the deployment finishes, GCP will output a public HTTPS URL (e.g., `https://banking-assistant-xxxxxx.a.run.app`). 

*   Open this link in your browser or present it directly during your POC demo!
*   **Security Note:** The Gemini API Key is entered via a client-side "Settings" drawer and saved securely in the browser's `localStorage`. This means your demo is completely safe to deploy publicly—your personal Gemini key is never stored on the server!
