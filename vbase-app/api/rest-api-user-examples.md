# Examples

Before running the curl or Python examples, [get your API key](rest-api-user-guide.md#how-to-obtain-an-api-key) and set it in your environment:

```bash
export VBASE_API_KEY='your-api-key'
```

Replace the placeholder with your key. Do not commit the key to source control.

<a id="one-operation-at-a-time"></a>
<a id="blockchain-write-examples"></a>
## Blockchain Write Coordination

**Run one blockchain write at a time per user.** Coordinate stamp creation and
on-chain collection creation across collections and clients.
Reads and uploads of already-stamped files may run concurrently with a blockchain
write. This includes the verification POST examples below.

**Warning:** Overlapping blockchain writes can create duplicate commitments or
fail on blockchain nonce conflicts. Use the [retry procedure and result
checks](rest-api-user-guide.md#one-blockchain-write-at-a-time-per-user) after an
uncertain write response.

## Stamp Endpoint

### Curl Examples

See [curl command conventions](rest-api-user-guide.md#curl-command-conventions) for quoting and multipart fields.

#### Stamping Without a Collection

1. Stamping a file:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
-F 'file=@testfile.txt' \
--form-string 'store_stamped_file=true' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

2. Stamping inline data:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'data=1212121212' \
--form-string 'store_stamped_file=true' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

3. Stamping a Content Identifier (CID) without revealing data:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'data_cid=0x229c036f2bcedbb9c44521c22a84d82ae328fef03e942c42b447d4ae67bbd800' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

4. Stamping inline data with a JSON body (see [request body formats](rest-api-user-guide.md#request-body-formats)):
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
-H 'Content-Type: application/json' \
-d '{"data": "{\"hello\":\"world\"}", "store_stamped_file": true, "idempotent": true, "idempotency_window": 3600}'
```

#### Stamping to a Collection Identified by a Name

1. Stamping a file:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'collection_name=Test Collection' \
-F 'file=@testfile.txt' \
--form-string 'store_stamped_file=true' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

2. Stamping inline data:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'collection_name=Test Collection' \
--form-string 'data=1212121212' \
--form-string 'store_stamped_file=true' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

3. Stamping a Content Identifier (CID) without revealing data:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'collection_name=Test Collection' \
--form-string 'data_cid=0x229c036f2bcedbb9c44521c22a84d82ae328fef03e942c42b447d4ae67bbd800' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

#### Stamping to a Collection Identified by a Content Identifier (Collection CID)

1. Stamping a file:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'collection_cid=0x36f028580bb02cc8272a9a020f4200e346e276ae664e45ee80745574e2f5ab80' \
-F 'file=@testfile.txt' \
--form-string 'store_stamped_file=true' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

2. Stamping a Content Identifier (CID) without revealing data:
```bash
curl -X POST https://app.vbase.com/api/v1/stamps \
-H "Authorization: Bearer $VBASE_API_KEY" \
--form-string 'collection_cid=0x36f028580bb02cc8272a9a020f4200e346e276ae664e45ee80745574e2f5ab80' \
--form-string 'data_cid=0x229c036f2bcedbb9c44521c22a84d82ae328fef03e942c42b447d4ae67bbd800' \
--form-string 'idempotent=true' \
--form-string 'idempotency_window=3600'
```

<a id="collection-cid-validation-behavior"></a>
#### Collection CID validation behavior

To create a new stamp using `collection_cid`, the collection must be registered
to the authenticated vBase app user (`UserCollection`). This requirement applies
with both `store_stamped_file=true` and `store_stamped_file=false`. A CID that
exists only on-chain or is registered only to another account is rejected.

File storage is attempted when the request includes a file or inline `data`
and either `store_stamped_file=true` or the account's S3 storage setting is enabled.
Turning off the request flag alone still permits storage if the account has it
enabled (the default for new accounts). With `data_cid` alone there are no bytes
to upload.

The following outcomes apply when supplying `collection_cid` directly. A new
stamp includes an idempotent request for which no matching receipt was found.
Collection CID matching for idempotency is case-sensitive, while registration
lookup is case-insensitive. Indexed receipts use lowercase CIDs. Use a lowercase
`collection_cid` from the first request and on retries. Even an identical
mixed-case retry can miss an indexed receipt and create another stamp.
The table assumes successful audit persistence and, where applicable, successful
file storage except in the explicit upload-failure case.

| Scenario | HTTP status | Error or result | File and record behavior |
|---|---:|---|---|
| Idempotent replay of a matching indexed receipt for the caller and collection | 200 | `commitment_receipt` only; `file_object` is omitted | The match is checked before the registration lookup, so replay can succeed even if the local registration is absent or unnamed. It creates no new stamp or stamp audit record and uploads no file. |
| New stamp with a CID unknown to the caller's app account (including a CID registered only to another user) | 400 | `Collection CID is not registered in your vBase app account: {collection_cid}. Stamping with collection_cid requires a known collection name for storage, so on-chain-only collections are not supported.` | Rejected before blockchain stamping, storage upload or creation of a `UserStampedFiles` audit row, for either storage setting. |
| New stamp with an owned registration but the collection is missing on-chain for the caller's signing address | 400 | `Collection CID has not been created by the current user: {collection_cid}. Please create a collection first.` | A failed `UserStampedFiles` record is saved. If file storage was enabled and the upload succeeds, the file is stored under `internal/non_confirmed/`; it remains a failed stamp and the response contains only the error. This is a rare or legacy state simulated by an internal regression test. |
| New confirmed stamp with an owned, valid named collection | 201 | `commitment_receipt` and `file_object` | When storage succeeds, the file is stored under the collection's `stamped/` folder, and `file_object` contains `file_name` and `file_path`. When storage is disabled by both settings, or only a `data_cid` is supplied, `file_object` is `null`. |
| New confirmed stamp with an owned registration whose stored name is the empty string | 201 | `commitment_receipt` and `file_object` | This legacy state uses the submitted `collection_cid` as the collection folder if file storage succeeds. With storage disabled by both settings or a CID-only input, `file_object` is `null`. |
| New stamp with an owned registration whose stored name is nonempty but whitespace-only | 400 when file storage is attempted; 201 when no upload is needed and the stamp is confirmed | `Empty path component` for the storage rejection; otherwise `commitment_receipt` and `file_object: null` | A storage-path rejection occurs before a blockchain stamp, file upload or creation of a `UserStampedFiles` audit row. A stamp-only request can succeed. |
| New stamp confirmed on-chain but final file upload fails | 400 | The upload error in `error` | The audit record can contain a successful stamp receipt with failed storage status. Verify the stamp outcome before retrying. |

Use the [REST API guide](rest-api-user-guide.md#request-validation-rules) for
request validation rules and the [one-write-at-a-time procedure](rest-api-user-guide.md#one-blockchain-write-at-a-time-per-user)
when a write outcome is uncertain.

## Verify Endpoint

### Curl Examples

See [curl command conventions](rest-api-user-guide.md#curl-command-conventions) for quoting and multipart fields.

1. Verifying CIDs:
```bash
curl -X POST 'https://app.vbase.com/api/v1/stamps/verify' \
  -H "Authorization: Bearer $VBASE_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "cids": ["0xdb...5"],
    "filter_by_user": false
  }'
```

## Python Examples

```python
"""
A Python client for the VBase API to stamp files and data.
"""
from typing import TypedDict, Optional, Dict, Any, List
import json
import os
import logging
import requests
from dotenv import load_dotenv

load_dotenv()

# Configure logger
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("VBaseClient")
REQUEST_TIMEOUT = 1000


class StampData(TypedDict, total=False):
    """
    TypedDict for the data to be sent in the stamp request.
    """

    data: Optional[str]
    data_cid: Optional[str]
    collection_cid: Optional[str]
    store_stamped_file: bool
    idempotent: bool
    idempotency_window: int


class VBaseClientAPI:
    """
    A client for interacting with the VBase API.
    """

    def __init__(self, base_url: str, api_token: str):
        self.base_url = base_url.rstrip("/")
        self.api_token = api_token
        self.stamp_url = f"{self.base_url}/api/v1/stamps"
        self.verify_url = f"{self.base_url}/api/v1/stamps/verify"

    def stamp(
        self,
        input_data: Optional[StampData] = None,
        input_files: Optional[Dict[str, Any]] = None,
    ) -> Dict[str, Any]:
        """
        Send a stamp request to the VBase API.
        """
        headers = {"Authorization": f"Bearer {self.api_token}"}
        if input_files is None:
            input_files = {}

        try:
            resp = requests.post(
                self.stamp_url,
                data=input_data,
                files=input_files,
                headers=headers,
                timeout=REQUEST_TIMEOUT,
            )
            resp.raise_for_status()
        except requests.HTTPError as e:
            body = getattr(e.response, "text", "")
            logger.error(
                "stamp: HTTP %s at %s. Body: %s",
                getattr(e.response, "status_code", "?"),
                self.stamp_url,
                body,
            )
            raise
        except requests.RequestException as e:
            logger.error("stamp: Request failed to %s: %s", self.stamp_url, e)
            raise

        try:
            return resp.json()
        except json.JSONDecodeError:
            logger.error(
                "stamp: Failed to parse JSON. Status=%s Body=%s",
                resp.status_code,
                resp.text,
            )
            raise

    def verify(
        self,
        object_hashes: List[str],
        filter_by_user: Optional[bool] = False,
    ) -> Dict[str, Any]:
        """Send a verification request to the VBase API."""
        headers = {
            "Authorization": f"Bearer {self.api_token}",
            "Content-Type": "application/json",
            "Accept": "application/json",
        }
        payload = {
            "cids": object_hashes,
            "filter_by_user": bool(filter_by_user),
        }

        try:
            resp = requests.post(
                self.verify_url, json=payload, headers=headers, timeout=REQUEST_TIMEOUT
            )
            resp.raise_for_status()
        except requests.HTTPError as e:
            body = getattr(e.response, "text", "")
            logger.error(
                "verify: HTTP %s at %s. Body: %s",
                getattr(e.response, "status_code", "?"),
                self.verify_url,
                body,
            )
            raise
        except requests.RequestException as e:
            logger.error("verify: Request failed to %s: %s", self.verify_url, e)
            raise

        try:
            return resp.json()
        except json.JSONDecodeError:
            logger.error(
                "verify: Failed to parse JSON. Status=%s Body=%s",
                resp.status_code,
                resp.text,
            )
            raise


API_TOKEN = os.environ["VBASE_API_KEY"]
BASE_URL = "https://app.vbase.com"

def test_stamp_file():
    """
    Test function to stamp a file.
    """
    client = VBaseClientAPI(base_url=BASE_URL, api_token=API_TOKEN)
    data: StampData = {
        "store_stamped_file": "true",
        "idempotent": "true",
        "idempotency_window": "3600",
    }

    with open("test_api.py", "rb") as f:
        files = {
            "file": f,
        }
        result = client.stamp(data, files)

    logger.info("Stamping file result:")
    logger.info(result)


def test_stamp_data():
    """
    Test function to stamp a file.
    """
    client = VBaseClientAPI(base_url=BASE_URL, api_token=API_TOKEN)
    data: StampData = {
        "data": "1212121212",
        "store_stamped_file": "true",
        "idempotent": "true",
        "idempotency_window": "3600",
    }
    result = client.stamp(data)
    logger.info("Stamping file result:")
    logger.info(result)


def test_stamp_data_cid():
    """
    Test function to stamp a file.
    """
    client = VBaseClientAPI(base_url=BASE_URL, api_token=API_TOKEN)
    data: StampData = {
        "data_cid": "0x229c036f2bcedbb9c44521c22a84d82ae328fef03e942c42b447d4ae67bbd800",
        "idempotent": "true",
        "idempotency_window": "3600",
    }
    result = client.stamp(data)
    logger.info("Stamping file result:")
    logger.info(result)


def test_verify():
    """
    Test function to verify CIDs.
    """
    client = VBaseClientAPI(base_url=BASE_URL, api_token=API_TOKEN)
    object_cids = ["0xdba7e3f5ccf6e119894d5396221b75c149f77fc158a45333eb284382a8112a55"]
    result = client.verify(object_cids, filter_by_user=False)
    logger.info("Verify file result:")
    logger.info(result)


# EXAMPLE USAGE
if __name__ == "__main__":
    test_stamp_file()
    test_stamp_data()
    test_stamp_data_cid()
```
