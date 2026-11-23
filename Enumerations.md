When using libdave, you might receive an enumerated value. To compare an enum value, you can use `litdave.enums`.

Here's an example code in which you could find an enum useful:

```lua
litdave.setLogSinkCallback(function(severity, _, _, message)
	if severity == litdave.enums.loggingSeverity.ERROR then -- We use an enum here!
		print("Severely important: " .. message)
	end
end)
```

## Enumerations

### codec

Supported media codecs for encryption

| Name    | Value | Description                  |
| ------- | ----- | ---------------------------- |
| UNKNOWN |   0   | Unknown or unspecified codec |
| OPUS    |   1   | Opus audio codec             |
| VP8     |   2   | VP8 video codec              |
| VP9     |   3   | VP9 video codec              |
| H264    |   4   | H.264/AVC video codec        |
| H265    |   5   | H.265/HEVC video codec       |
| AV1     |   6   | AV1 video codec              |

***

### mediaType

Media stream type classification

| Name    | Value | Description  |
| ------- | ----- | ------------ |
| AUDIO   |   0   | Audio stream |
| VIDEO   |   1   | Video stream |

***

### encryptorResultCode

Result codes returned by encryption operations

| Name                | Value | Description                                   |
| ------------------- | ----- | --------------------------------------------- |
| SUCCESS             |   0   | Encryption succeeded                          |
| ENCRYPTION_FAILURE  |   1   | Encryption failed                             |
| MISSING_KEY_RATCHET |   2   | No key ratchet available                      |
| MISSING_CRYPTOR     |   3   | Missing cryptographic context                 |
| TOO_MANY_ATTEMPTS   |   4   | Too many attempts to encrypt the frame failed |

***

### decryptorResultCode

Result codes returned by decryption operations

| Name                | Value | Description                      |
| ------------------- | ----- | -------------------------------- |
| SUCCESS             |   0   | Decryption succeeded             |
| DECRYPTION_FAILURE  |   1   | Decryption failed                |
| MISSING_KEY_RATCHET |   2   | No key ratchet available         |
| INVALID_NONCE       |   3   | Invalid nonce in encrypted frame |
| MISSING_CRYPTOR     |   4   | Missing cryptographic context    |

***

### loggingSeverity

Log message severity levels

| Name    | Value | Description               |
| ------- | ----- | ------------------------- |
| VERBOSE |   0   | Verbose debug information |
| INFO    |   1   | Informational messages    |
| WARNING |   2   | Warning messages          |
| ERROR   |   3   | Error messages            |
| NONE    |   4   | Messages to be ignored    |