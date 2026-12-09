# sssekai-info

Minimal public fetch data for Android JP and EN.

Schema 3. Generated and validated by the private `ReversedSEKAI/jobs`
updater.

## Files

```text
apps.json                 JP/EN package and Play storefront constants
releases/<region>.json    appVersion -> appHash and Android artifacts
versions/<region>.json    appVersion -> data/asset compatibility tuples
latest.json               preferred compatibility tuple per region
fallbacks.json            git repository replicas
```

Only `jp` and `en` are valid. Every release has an Android object. iOS, TW, KR,
CN, ROW tokens, `cdnVersion`, and `platforms` are intentionally absent.

`appHash` belongs to the appVersion release. A release can own multiple
dataVersion/assetVersion/assetHash tuples. `latest` points at one existing tuple
and includes that tuple's `assetHash`.

This repository is generated data. Manual corrections and historical additions
must use the same schema and validation rules.
