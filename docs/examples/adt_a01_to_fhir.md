---
title: ADT^A01 (HL7 v2) to FHIR R4 Patient + Encounter
description: Worked example channel that receives an ADT^A01 admission over MLLP and maps it to a FHIR R4 Bundle
---

# ADT^A01 (HL7 v2) to FHIR R4 Patient + Encounter

This example receives an HL7 v2 `ADT^A01` (admit/visit notification) over
MLLP and writes a FHIR R4 `Bundle` containing a `Patient` and an
`Encounter` to a file.

::: tip One possible way
This is one way of building the channel, not the only way. The engine lets
people develop in many different styles. This example uses mapper steps plus
an outbound JSON template, because that makes every field mapping visible.
Other channels skip mapper steps entirely and construct the outbound message
template on the fly in code, so the template itself may contain `{}` where
values are filled in. Neither style is the recommended one; pick the one
your team can read and maintain.
:::

All data in this example is synthetic.

## What the channel does

- **Source:** TCP Listener (MLLP) on port `6661`, HL7 v2.x data type,
  auto-generated ACK (`AA`) after destinations complete.
- **Destination:** File Writer that writes the FHIR Bundle as JSON, one file
  per message (`bundle-fhir-<messageId>.json`), to the directory configured
  in the destination (the imported channel uses `/tmp/adt-a01-example`;
  change it to a directory that exists on your server, or replace the File
  Writer with an HTTP Sender to post the Bundle to a FHIR server).
- **Transformer:** mapper steps extract each HL7 field into a variable, an
  outbound JSON template holds the Bundle skeleton, and a final JavaScript
  step fills the template from the mapped variables. Note that
  `${variable}` placeholders are not substituted on their own in the
  outbound template, which is why the JavaScript step exists.

## Field mapping

| HL7 v2 field | FHIR R4 target | Notes |
| --- | --- | --- |
| `MSH-10` message control ID | `Bundle.identifier.value` | With system `urn:hl7v2:message-control-id` |
| `PID-3.1` identifier | `Patient.identifier[0].value` | |
| `PID-3.4` assigning authority | `Patient.identifier[0].system` | Prefixed with `urn:example:` |
| `PID-5.1` / `PID-5.2` name | `Patient.name[0].family` / `given[0]` | |
| `PID-7` date of birth | `Patient.birthDate` | Reformatted to `YYYY-MM-DD` |
| `PID-8` sex | `Patient.gender` | `M` → `male`, `F` → `female`, `O` → `other` |
| `PV1-2` patient class | `Encounter.class` | `I` → `IMP`, `O` → `AMB`, `E` → `EMER` (v3-ActCode) |
| `PV1-3` assigned location | `Encounter.location[0].location.display` | Components joined with ` / ` |
| `PV1-44` admit date/time | `Encounter.period.start` | Reformatted as an ISO dateTime, keeping the UTC offset (required by FHIR when a time is present) |

`Encounter.status` is fixed to `in-progress`, and `Encounter.subject`
references the `Patient` entry in the same Bundle.

## Example input

```text
MSH|^~\&|SYNTHETIC_SYSTEM|SYNTHETIC_HOSPITAL|OIE|EXAMPLE|20261225090000||ADT^A01^ADT_A01|MSG-SYNTHETIC-0001|P|2.5.1
EVN|A01|20261225090000
PID|1||SYN-000123^^^SYNTHETIC_HOSPITAL^MR||SYNTHETIC_FAMILY^SYNTHETIC_GIVEN||19850314|F
PV1|1|I|WARD3^ROOM12^BED2|||||||||||||||||||||||||||||||||||||||||20261225084500+0100
```

The channel answers with an `AA` acknowledgement:

```text
MSA|AA|MSG-SYNTHETIC-0001
```

## Example output

```json
{
    "resourceType": "Bundle",
    "type": "collection",
    "identifier": {
        "system": "urn:hl7v2:message-control-id",
        "value": "MSG-SYNTHETIC-0001"
    },
    "entry": [
        {
            "fullUrl": "urn:uuid:3fa85f64-5717-4562-b3fc-2c963f66afa6",
            "resource": {
                "resourceType": "Patient",
                "identifier": [
                    {
                        "system": "urn:example:SYNTHETIC_HOSPITAL",
                        "value": "SYN-000123"
                    }
                ],
                "name": [
                    {
                        "family": "SYNTHETIC_FAMILY",
                        "given": [
                            "SYNTHETIC_GIVEN"
                        ]
                    }
                ],
                "birthDate": "1985-03-14",
                "gender": "female"
            }
        },
        {
            "fullUrl": "urn:uuid:7c9e6679-7425-40de-944b-e07fc1f90ae7",
            "resource": {
                "resourceType": "Encounter",
                "status": "in-progress",
                "class": {
                    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
                    "code": "IMP",
                    "display": "inpatient encounter"
                },
                "subject": {
                    "reference": "urn:uuid:3fa85f64-5717-4562-b3fc-2c963f66afa6"
                },
                "period": {
                    "start": "2026-12-25T08:45:00+01:00"
                },
                "location": [
                    {
                        "location": {
                            "display": "WARD3 / ROOM12 / BED2"
                        }
                    }
                ]
            }
        }
    ]
}
```

## Import the channel

Download the exported channel:
<a href="/examples/adt_a01_to_fhir_channel.xml" download>adt_a01_to_fhir_channel.xml</a>

In the Administrator, import the XML file as a new channel, review the
source port and the destination directory, then deploy and start it.

::: warning Change the destination directory
The imported File Writer writes to `/tmp/adt-a01-example`. Change it to a
directory that exists on your server before deploying, or the destination
will fail.
:::

### Import through the REST API

To import into a local test instance, run these commands from the directory
containing the downloaded XML. Check the port and output directory in the
XML first. Each command prompts for the admin password. Use `-k` only for
local testing with a self-signed certificate.

```bash
curl -k --fail -u admin \
  -H 'X-Requested-With: curl' \
  -H 'Content-Type: application/xml' \
  -H 'Accept: text/plain' \
  --data-binary @adt_a01_to_fhir_channel.xml \
  https://localhost:8443/api/channels
```

The import returns a boolean. Continue only if it returns `true`. Use the
top-level `<id>` from the XML to deploy the channel. The supplied channel
starts automatically on deployment (`initialState` is `STARTED`).

```bash
channel_id=0d24ee1c-c019-4356-90d8-8c3342467140
curl -k --fail -u admin -X POST -H 'X-Requested-With: curl' \
  "https://localhost:8443/api/channels/${channel_id}/_deploy?returnErrors=true"
```

If the channel is stopped, start it from the same shell:

```bash
curl -k --fail -u admin -X POST -H 'X-Requested-With: curl' \
  "https://localhost:8443/api/channels/${channel_id}/_start"
```

## Send the test message

Send the example input over MLLP to port `6661` with any MLLP client.
To use the Python client below, save the [example input](#example-input)
as `a01.hl7` and the script as `send.py`, then run `python3 send.py a01.hl7`.

```python
import socket
import sys
from pathlib import Path

segments = Path(sys.argv[1]).read_bytes().splitlines()
message = b'\r'.join(segments) + b'\r'
frame = b'\x0b' + message + b'\x1c\r'
with socket.create_connection(('127.0.0.1', 6661), timeout=10) as sock:
    sock.sendall(frame)
    ack = bytearray()
    while not ack.endswith(b'\x1c\r'):
        chunk = sock.recv(4096)
        if not chunk:
            raise ConnectionError('Connection closed before the ACK was complete')
        ack.extend(chunk)
    print(ack.decode(errors='replace'))
```

You should receive the `AA` acknowledgement shown above, and a new
`bundle-fhir-<messageId>.json` file in the destination directory containing
the Bundle shown in [Example output](#example-output).

## Verification

This example was built and verified against Open Integration Engine
**4.7.0**:

1. The channel was created, deployed, and started on a 4.7.0 server.
2. The synthetic `ADT^A01` above was sent over MLLP; the channel returned
   `MSA|AA|MSG-SYNTHETIC-0001` and produced the Bundle shown.
3. The channel was exported to XML, imported into a second, clean 4.7.0
   instance with an empty database, deployed, and started there.
4. The same message was sent again; the resulting Bundle was identical to
   the first one.

The downloadable XML uses `/tmp/adt-a01-example` as the destination
directory. It includes the UUIDs and UTC offset handling shown above.

## Optional: FHIR validation

This example does not require any plugin. If you want the output Bundle
validated against FHIR profiles, the community plugin
[fhir-datatype-Eclipse-OIE](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE)
adds a FHIR data type with HAPI FHIR validation. It is not used or tested
in this example.
