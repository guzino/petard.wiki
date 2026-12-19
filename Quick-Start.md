This page takes you from nothing to a first fix you reviewed yourself. The [full quickstart](https://github.com/guzino/petard/blob/main/docs/quickstart.md) has the details, measured times and disk use.

## Before you start

- An x86_64 machine with Docker and Compose v2
- About 3 GB of free disk space
- An API key for OpenAI, xAI, OpenRouter, Gemini or another OpenAI-compatible provider

## 1. Start the sandbox

```bash
git clone https://github.com/guzino/petard.git
cd petard
cp .env.example .env
docker compose pull
docker compose up -d
```

Check that it is up. The answer contains `"ok": true`:

```bash
curl -s http://127.0.0.1:7410/health
```

In Windows PowerShell, type `curl.exe` instead of `curl`.

## 2. Open the app

Download the archive for your system from [Releases](https://github.com/guzino/petard/releases), check it against its `.sha256` file, unpack it and run `petard-ui`. Windows may warn about an unknown publisher, because the builds are not signed yet.

## 3. Trust your signing key

The sandbox accepts approvals only from an app whose key it knows.

1. In the app, open **Settings > Connection > Human signing key**.
2. Copy the `PETARD_HUMAN_PUBKEY=...` line into `.env`.
3. Run `docker compose up -d` again.

## 4. Add a model

Open **Settings > Run**, choose a provider, paste your API key and click **Test**. When the test passes, click **Apply**.

On Windows the key is saved in Windows Credential Manager. On other systems you type it again after restarting the app.

## 5. Fix your first bug

1. Click **New Project**, pick **C (GNU)**, then **Create**.
2. Ask the agent:
   > Copy /opt/petard/bugsum.c into the project. It should print a sum of 10 but prints 15. Find out why on the live process, then fix it and propose the change.
3. Watch it work in [Agents](Chat-and-Composer) and [Memory](Memory-Tab-and-Mutation-Gate).
4. Open **Review** and [approve or reject the change](Review-and-Console).

## Stop

```bash
docker compose down
```

Your projects stay in `./workspace` and the review history in `./review` until you delete them.
