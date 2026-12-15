# Documentation Structure Guide

All documents in this folder describe the public API of the proximity SDK for Android — the surface
the holder app (`proximity-holder`) and the verifier app (`proximity-reader`) use.

- `public/` — for features accessible to users or intended for external use

---

## Folder Overview

### `public/`

| Document | Description |
|----------|-------------|
| [MdocDeviceAPI](public/MdocDeviceAPI.md) ([ko](public/MdocDeviceAPI_ko.md)) | Holder session — engagement, request delivery, response |
| [MdocReaderAPI](public/MdocReaderAPI.md) ([ko](public/MdocReaderAPI_ko.md)) | Reader session — QR and NFC engagement, request, response |
| [MdocTrust](public/MdocTrust.md) ([ko](public/MdocTrust_ko.md)) | Issuer signature check for issuer data authentication |
| [DataModel](public/DataModel.md) ([ko](public/DataModel_ko.md)) | Shared types — transports, engagement, documents, verification results, NFC handover |
| [MdocProximityError](public/MdocProximityError.md) | Exceptions thrown or reported by the SDK |

Internal modules (CBOR/COSE, session crypto, transports, logging) are not part of the public API and
are not documented here.
