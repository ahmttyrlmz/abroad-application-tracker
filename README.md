# Abroad Application Tracker

Manage university applications, deadlines, status, and document checklists. Records are saved locally and can be exported and restored as JSON.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000.

## Deployment

In Settings → Pages select Deploy from a branch, main, / (root). Confirm the deployment succeeds before sharing the URL.

## Limitations

No server, cloud synchronization or sensitive document storage. Browser storage may be cleared.

## Automated tests

Run `node --test model.test.js` using Node.js 22. [Data model and backup design](docs/data-model.md).

## Manual smoke check

Add a record, mark a document complete, reload, and export a backup.

## License

[MIT](LICENSE).
