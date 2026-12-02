# Abroad Application Tracker

Manage university applications, deadlines, status, and document checklists. Records are saved locally and can be exported as JSON.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000.

## Deployment

In Settings → Pages select Deploy from a branch, main, / (root). Confirm the deployment succeeds before sharing the URL.

## Limitations

No server, cloud synchronization, import or sensitive document storage. Browser storage may be cleared.

## Manual smoke check

Add a record, mark a document complete, reload, and export a backup.

## License

[MIT](LICENSE).
