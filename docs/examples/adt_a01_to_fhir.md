---
title: ADT^A01 (HL7 v2) to FHIR R4 Patient + Encounter
description: Worked example channel that receives an ADT^A01 admission over MLLP and maps it to a FHIR R4 Bundle
---

# ADT^A01 (HL7 v2) to FHIR R4 Patient + Encounter

This example receives an HL7 v2 `ADT^A01` (admit/visit notification) over
MLLP and writes a FHIR R4 `Bundle` containing a `Patient` and an
`Encounter` to a file.

::: tip One possible way
This basic example uses mapper steps and an outbound JSON template to
make each field mapping visible. You can also build the Bundle in code.
:::

All data in this example is synthetic.

## What the channel does

- **Source:** TCP Listener (MLLP) on port `6661`, HL7 v2.x data type.
  The source filter accepts only `ADT^A01` messages (`MSH-9.1` is `ADT`
  and `MSH-9.2` is `A01`). Filtered messages produce no Bundle.
- **Destination:** File Writer that writes the FHIR Bundle as JSON, one file
  per message (`bundle-fhir-<messageId>.json`), to the directory configured
  in the destination (the imported channel uses `/tmp/adt-a01-example`).
  You can also replace the File Writer with an HTTP Sender to post the
  Bundle to a FHIR server. The postprocessor reads destination 1. If you
  replace the File Writer, change that destination's type, or update the
  ID in the postprocessor.
- **Transformer:** mapper steps extract each HL7 field into a variable, an
  outbound JSON template holds the Bundle skeleton, and a final JavaScript
  step fills the template from the mapped variables. Note that
  `${variable}` placeholders are not substituted on their own in the
  outbound template, which is why the JavaScript step exists.

The channel postprocessor returns AR for messages rejected by the source
filter. Accepted messages receive AA only after the synchronous File
Writer reports success, or AE if transformation or writing fails.

## Field mapping

| HL7 v2 field | FHIR R4 target | Notes |
| --- | --- | --- |
| `MSH-10` message control ID | `Bundle.identifier.value` | With system `urn:hl7v2:message-control-id` |
| `PID-3.1` identifier | `Patient.identifier[0].value` | Only the first repetition of `PID-3` is used. If its ID is empty, the channel omits `Patient.identifier` and ignores later repetitions. |
| `PID-3.4` assigning authority | `Patient.identifier[0].system` | From the same first repetition of `PID-3`, prefixed with `urn:example:` |
| `PID-5.1` / `PID-5.2` name | `Patient.name[0].family` / `given[0]` | |
| `PID-7` date of birth | `Patient.birthDate` | Reformatted to `YYYY-MM-DD` |
| `PID-8` sex | `Patient.gender` | `M` → `male`, `F` → `female`, `O` → `other`, anything else → `unknown` |
| `PV1-2` patient class | `Encounter.class` | `I` → `IMP`, `O` → `AMB`, `E` → `EMER` (v3-ActCode). Any other value falls back to `IMP`. |
| `PV1-3` assigned location | `Encounter.location[0].location.display` | Components joined with ` / ` |
| `PV1-44` admit date/time | `Encounter.period.start` | The mapper uses `java.time` to preserve the UTC offset and format the time to whole seconds. Without a time or offset, it keeps only the date. If the field is empty, the channel omits `period`. Invalid dates cause a transformation error. Day, minute, second and fraction precision are accepted; other precisions, including hour only, cause a transformation error. |

`Encounter.status` is fixed to `in-progress`, and `Encounter.subject`
references the `Patient` entry in the same Bundle.

The template uses two fixed `urn:uuid:` values to make the example output
reproducible. In a real channel, generate and store a UUID for each new
`Patient` and `Encounter`. Look up the stored UUID when a later message
refers to the same patient or encounter.

## Example input

```text
MSH|^~\&|SYNTHETIC_SYSTEM|SYNTHETIC_HOSPITAL|OIE|EXAMPLE|20261225090000||ADT^A01^ADT_A01|MSG-SYNTHETIC-0001|P|2.5.1
EVN|A01|20261225090000
PID|1||SYN-000123^^^SYNTHETIC_HOSPITAL^MR||SYNTHETIC_FAMILY^SYNTHETIC_GIVEN||19850314|F
PV1|1|I|WARD3^ROOM12^BED2|||||||||||||||||||||||||||||||||||||||||20261225084500+0100
```

After writing the Bundle, the channel returns this acknowledgement segment:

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

Download the exported channel `ADT-A01 to FHIR example`:
<a href="/examples/adt_a01_to_fhir_channel.xml" download>adt_a01_to_fhir_channel.xml</a>

In the Administrator, import the XML file as a new channel, review the
source port, then deploy and start it. On the first write, the File Writer
creates `/tmp/adt-a01-example` if it is missing and the server has
permission to create it.

### Import through the REST API

To import into a local test instance, run these commands from the directory
containing the downloaded XML. Check the port in the XML first. Each
command prompts for the admin password. Use `-k` only for local testing
with a self-signed certificate.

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

## Optional: FHIR validation

This example does not require any plugin. If you want the output Bundle
validated against FHIR profiles, the community plugin
[fhir-datatype-Eclipse-OIE](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE)
adds a FHIR data type with HAPI FHIR validation. It is not used or tested
in this example.
