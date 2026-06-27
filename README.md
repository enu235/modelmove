# Document Intelligence Model Mover

A static, single-page tool that **generates a script** to copy an Azure AI
Document Intelligence **custom extraction model**, **composed model**, or
**custom classifier** from one resource to another (across regions or
subscriptions).

It runs **entirely in your browser**. There is no backend and no network call —
anything you type (endpoints, keys, IDs) is used only to assemble script text in
the page and is **never transmitted anywhere**. View source to verify.

> ⚠️ **Unofficial helper.** Always read the generated script before running it
> and verify the calls against the official Microsoft documentation linked
> throughout. You run the script yourself, under your own credentials.

## Contents

- [Why a script, not an ARM/Bicep button](#why-a-script-not-an-armbicep-deploy-to-azure-button)
- [How the move works](#how-the-move-works)
- [Features](#features)
- [Scope and limits](#scope-and-limits)
- [Authentication](#authentication)
- [Using the tool](#using-the-tool)
- [Cross-tenant moves](#cross-tenant-moves)
- [Deploy to GitHub Pages](#deploy-to-github-pages)
- [Local preview](#local-preview)
- [Project structure](#project-structure)
- [Privacy and security](#privacy-and-security)

## Why a script, not an ARM/Bicep "Deploy to Azure" button

Moving a model uses the Document Intelligence **Copy API**, which is a
**data-plane** operation (three REST calls). ARM and Bicep deploy *resources*
(the control plane) and **cannot invoke data-plane APIs**. An ARM
`deploymentScripts` hack could shell out to a script, but it runs inside a single
subscription/tenant context and needs a managed identity with RBAC on **both**
resources — that is *more* setup, not less, and it can't straddle two tenants.

So this tool generates a script you run yourself with the Azure CLI, either
locally or in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/overview).

Reference: [Copy API / disaster-recovery guidance](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/how-to-guides/disaster-recovery?view=doc-intel-4.0.0)

## How the move works

There is **no export/download** for a trained Document Intelligence model. The
Copy API is the only supported movement mechanism. The generated script performs
three steps:

1. **Authorize** on the *target* resource → returns a single-use copy token
   (valid 24 h) and reserves the new model/classifier ID.
2. **Copy** on the *source* resource, passing that token verbatim → returns an
   `Operation-Location` URL.
3. **Poll** that operation on the *source* until `status` is `succeeded`.

```
 ┌────────────┐   1. authorizeCopy   ┌────────────┐
 │   TARGET   │ <─────────────────── │   client   │
 │  resource  │ ──────────────────►  │  (script)  │
 └────────────┘   copy token (24h)   └─────┬──────┘
                                            │ 2. copyTo (token in body)
                                            ▼
                                      ┌────────────┐
                                      │   SOURCE   │  3. poll operation
                                      │  resource  │ ◄── until succeeded
                                      └────────────┘
```

## Features

- **Model types:** custom extraction, composed, and custom classifier.
- **Output languages:** PowerShell, Bash + curl, and Python (standard library
  only) — each with copy-to-clipboard and download.
- **Two auth modes:** Microsoft Entra ID (recommended) or resource API keys.
- **Every step is annotated** with what it does, *why*, and a Microsoft Learn
  link — including the customer-managed-key (`x-ms-forms-copy-degrade`) note.
- **Guardrails:** classifier region warning, and a cross-tenant block with the
  supported workaround.
- **Zero dependencies, zero build step** — plain HTML/CSS/JS.

## Scope and limits

| Scenario | Supported? |
| --- | --- |
| Cross-region (same sub/tenant) | ✅ Yes |
| Cross-subscription (same tenant) | ✅ Yes |
| **Cross-tenant** | ❌ Not supported by Microsoft — see [below](#cross-tenant-moves) |

- **Classifier copy** is only supported in **East US, West US 2, West Europe**.
- API version: `2024-11-30` (Document Intelligence v4.0 GA).

## Authentication

### Microsoft Entra ID (recommended)

- The identity running the script needs the **Cognitive Services User** role on
  **both** resources (data-plane access).
  [Docs](https://learn.microsoft.com/en-us/azure/ai-services/authentication)
- Both resources must use a **custom-subdomain** endpoint
  (`https://<name>.cognitiveservices.azure.com/`), not a regional endpoint —
  Entra token auth is rejected on regional endpoints.
- The script requests a token for the data-plane audience
  `https://cognitiveservices.azure.com` via the Azure CLI.

### Resource API keys

- Uses each resource's key. `authorizeCopy` uses the **target** key; `copyTo`
  and polling use the **source** key. Keys are tenant-agnostic and require no
  role assignments.

## Using the tool

1. Open the page (GitHub Pages URL or local preview).
2. Choose what you're moving, the auth method, and fill in source/target
   endpoints + IDs (and keys, if using key auth).
3. Pick a language tab and **Copy** or **Download** the script.
4. Run it from a machine with the
   [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
   installed, or paste it into Azure Cloud Shell.

## Cross-tenant moves

Microsoft does **not** support copying a custom model across tenants, and there
is no way to export a trained model's contents. When the source and target
tenant IDs differ, the tool blocks script generation and shows the supported
path — **retrain in the target tenant**:

1. Locate the original **labeled training dataset** in the source resource's blob
   storage (the `.jpg/.pdf` files plus `*.labels.json`, `*.ocr.json`, and
   `fields.json`).
2. Copy that dataset to a storage account in the **target tenant** (e.g.
   `azcopy` with SAS tokens scoped to each side).
3. Retrain the model against the target resource.
   [Build a custom model](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/how-to-guides/build-a-custom-model?view=doc-intel-4.0.0)
4. Validate output parity, then repoint your application at the new model ID.

## Deploy to GitHub Pages

This is plain static HTML/CSS/JS at the repo root — no build step.

1. Push to a GitHub repository.
2. **Settings → Pages**.
3. **Build and deployment → Source = Deploy from a branch**; branch = `main`,
   folder = `/ (root)`.
4. Save. The site publishes at `https://<user>.github.io/<repo>/`.

The included `.nojekyll` file disables Jekyll processing.

## Local preview

```bash
python3 -m http.server 8765
# open http://localhost:8765/
```

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The wizard UI |
| `styles.css` | Styling |
| `app.js` | Form logic + script generators (no dependencies) |
| `.nojekyll` | Disable Jekyll on GitHub Pages |

## Privacy and security

- The page makes **no network requests**. Open your browser's network tab and
  confirm — submitting the form fetches nothing.
- Credentials you enter are placed only into the generated script text in the
  DOM. They are not stored, logged, or sent anywhere.
- Prefer **Entra ID** auth so no long-lived key ends up in a saved script.
- Treat any downloaded script that contains keys as a secret; delete it when done.
