# MQTT Certificates

A project keeps a list of CA and client certificates under **Device > Certificates**. **MQTT_CLIENT** refers to a certificate by its name, in its `CA_CERT` and `CLIENT_CERT` inputs, and the build carries the list to the device. The list is the same in the OpenPLC Editor and the OpenPLC Web editor, and it is saved with the project.

You need the list when:

- your broker's certificate is signed by a private CA: add that CA certificate and name it in `CA_CERT`;
- your broker asks for a client certificate (Runtime v4 only): add the client certificate and name it in `CLIENT_CERT`;
- your program runs on a board with TLS: a board checks the broker only against a CA certificate of the list.

On Runtime v4, a broker whose certificate is signed by a public CA needs no entry in the list.

**Certificates** appears under **Device** in the project tree when the selected target's MQTT client supports TLS: OpenPLC Runtime v4 and the boards with TLS listed in [Targets and limits](README#targets-and-limits).

---

## Adding a certificate

1. In the project tree, open **Device > Certificates**.
2. Click **+ Add Certificate**.
3. Enter a **Name**, for example `plant-ca`. This is the name you give to `CA_CERT` or `CLIENT_CERT`.
4. Paste the certificate into **Certificate (PEM format)**, or click **Browse File...** and pick a `.pem`, `.crt` or `.cer` file.
5. Check the **Certificate Details** box: the number of blocks, the size and the SHA-256 fingerprint. Compare the fingerprint with the one your broker's administrator gives you.
6. Click **Add Certificate**.

![The Add Certificate dialog with the name plant-ca, a pasted CA certificate and the Certificate Details box showing 1 block, 0.7 KiB and the SHA-256 fingerprint](images/certificates-add-dialog.png)

The certificate appears in the list with its name, number of blocks, size and fingerprint. The counter next to the button shows how much of the list is used.

![The Certificates screen with one entry, plant-ca: 1 block, 0.7 KiB, its SHA-256 fingerprint, and the Replace and Remove actions. The counter reads 1 of 16 certificates, 0.7 KiB of 64 KiB](images/certificates-list.png)

Then name the certificate in your program:

```
client1(ENABLE := connect, BROKER := 'broker.plant.local', CA_CERT := 'plant-ca');
```

Build and upload the program so the device receives the list.

---

## Replacing a certificate

When a certificate is renewed, click **Replace** on its row. The dialog keeps the name, shows the current certificate's details, and takes the new PEM text or file. Programs that use the name need no change. Build and upload the program again so the device receives the new certificate.

## Removing a certificate

Click **Remove** on the row and confirm. **MQTT_CLIENT** blocks that still use the name end with error code 5 (certificate name unknown) after the next upload.

A device keeps the certificates of its last upload. To retire a compromised CA certificate, remove or replace it in every project that names it, then build and upload each of those programs again, on every board and runtime that runs them.

---

## Rules and limits

| Rule | Value |
|---|---|
| Certificates per project | 16 |
| Certificate blocks per entry | 8 (a CA chain can sit in one entry) |
| Size of one entry | 16 KiB |
| Size of the whole list | 64 KiB |
| Name | 1 to 64 characters: letters, digits, underscore, hyphen and dot |

- Names are compared without regard to case: `Plant-CA` and `plant-ca` cannot both be in the list. To change the certificate under an existing name, use **Replace**.
- Only `-----BEGIN CERTIFICATE-----` blocks are accepted, with nothing but whitespace between them.
- A private key is refused. The dialog says so and the key is not kept.

> **Warning:** Private keys never go in the certificate list. When a broker asks for a client certificate, give the key to the `CLIENT_KEY` input of **MQTT_CLIENT**. The key is then part of the program and travels with the project file and the upload, so treat such a project as a secret.

---

## Related pages

- [MQTT Client](README)
- [MQTT function blocks](function-blocks)
