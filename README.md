# La Sirena Hyper‑Realistic Campaign Generator

This repository contains a reference implementation of the **Hyper‑Realistic Campaign Generator** described in the Dia De La Sirena AI tool blueprint.  The goal of this code is to provide an enterprise‑ready starting point for building a photorealistic campaign generation pipeline using your existing accounts on Vercel, Supabase, Vertex AI, and other services.

The implementation follows a strict separation of concerns:

* **Control plane (Vercel + Supabase)** – hosts the public API, orchestrates campaigns, stores state, and exposes a basic web UI.
* **Compute plane (Vertex AI)** – handles heavy image generation and quality assurance loops.

This repository does **not** include your secrets or credentials.  Before deploying, copy `.env.example` to `.env` and fill in the values from your own accounts.  See the “Getting started” section below for instructions.

## Contents

* `openapi.yaml` – OpenAPI 3.1 specification for the campaign API.
* `supabase_schema.sql` – SQL schema to create the required tables in Supabase.
* `pages/api/` – Next.js API route definitions for the public API (`/v1/campaigns`, `/v1/assets`, etc.).
* `lib/` – Helpers for interacting with Supabase and queueing jobs.
* `workers/` – Reference scripts for processing generation jobs and performing QA scoring.  These are intended to run as Vertex AI work‑queue consumers or serverless functions.
* `docs/knowledge.md` – A concise summary of the brand identity and image generation rules taken from the provided knowledge base.

> **Note**: this code is a starting point.  You will still need to connect your Vertex AI endpoints, implement the actual image generation calls, and build your own QA scoring logic.  The included code uses placeholders where proprietary model calls would normally go.

## Getting started

1. **Prepare Supabase**
   * Create a new Supabase project (or use an existing one).  Note the project URL and API keys.
   * Run the SQL in `supabase_schema.sql` using the Supabase SQL editor to create the tables.
   * Create a storage bucket named `campaign-assets` (or update `STORAGE_BUCKET` in `.env`).

2. **Prepare Vercel**
   * Clone this repository into a Vercel project and link it to your GitHub account.
   * Set the environment variables in Vercel according to `.env.example`.  In particular you need your Supabase keys and the Vertex AI endpoints you plan to use for generation and QA.
   * Deploy the project.  The API endpoints will be exposed at `/api/v1/...`.

3. **Prepare Vertex AI workers**
   * Create a service account with permissions to invoke Vertex AI generative models and write to Cloud Storage.
   * Deploy `workers/generate.ts` and `workers/qa.ts` as separate functions or container jobs in Vertex AI.  They should listen to a queue (for example, Pub/Sub) and use the Supabase REST client to update records.

4. **Ingest brand materials**
   * Upload your bottle reference images, label artwork, fonts, and approved photos into the `campaign-assets` bucket.  These files are referenced by the QA logic and can be used as conditional prompts for the generation models.
   * Store your brand rules in Supabase by calling `POST /v1/brand/rulesets`.  A sample ruleset is provided in `docs/knowledge.md`.

5. **Create campaigns**
   * Send a `POST /v1/campaigns` request with a well‑formed `CampaignBriefInput` JSON body.  The orchestrator will parse the brief, create shot specifications, and enqueue generation jobs.
   * Poll `GET /v1/campaigns/{campaign_id}` to check status.  Once complete, you can download final assets via `GET /v1/assets/{asset_id}`.

## License

This reference implementation is provided without warranty and may be used and adapted for your own purposes.  Please consult your legal counsel before deploying any AI models in production and ensure compliance with copyright and advertising regulations.
