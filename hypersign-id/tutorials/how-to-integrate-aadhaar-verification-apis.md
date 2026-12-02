# How to Integrate Aadhaar Verification APIs?

> **⚠️ Aadhaar OTP verification is temporarily unavailable**
>
> The Aadhaar OTP service (`POST /aadhaar/otp/generate`) is currently down, so OTPs cannot be sent and `POST /aadhaar/otp/verify` cannot be completed.
>
> **Please use Aadhaar QR verification (`POST /aadhaar/qr/verify`) instead.** Pass the Aadhaar Secure QR string in `qrString`. It returns the same `aadhaarData` fields as the OTP flow, including the holder's photo for Face Match.
>
> We'll update this notice when OTP verification is restored.



Hypersign's **Compliant Aadhaar Verification APIs** enable organizations to securely verify an individual's Aadhaar identity while supporting modern privacy and compliance requirements.

The platform provides multiple verification methods that can be used independently or combined to achieve the desired level of identity assurance:

* **Aadhaar OTP Verification** – Verify an individual's Aadhaar using the OTP sent to their Aadhaar-linked mobile number.
* **Aadhaar Secure QR Verification** – Verify the authenticity of an Aadhaar card by validating the UIDAI-issued digital signature embedded in the Secure QR Code and extract the verified Aadhaar details.
* **Aadhaar Face Match** – Perform biometric verification by comparing a live selfie with the Aadhaar photograph to confirm that the person presenting the Aadhaar is its legitimate holder.
* **Selective Disclosure** – Request only the Aadhaar attributes required for your business purpose, reducing unnecessary personal data processing while receiving cryptographically verifiable proof of the disclosed information.

These APIs can be combined to support different onboarding and verification journeys based on your application's security, compliance, and user experience requirements.

Whether you are building a banking application, digital onboarding platform, employee verification system, or customer KYC workflow, Hypersign enables you to implement Aadhaar verification with **Privacy by Design**, **data minimization**, and **cryptographic verifiability** from day one.



***

## Supported Verification Flows

<figure><img src="../../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

## Base URL

```
https://api.cavach.hypersign.id
```

## Authentication

All Aadhaar Verification APIs require an **Access Token** for authentication.

Authentication is a two-step process:

1. Generate a **KYC API Secret** from the Hypersign Dashboard.
2. Exchange the API Secret for a short-lived **Access Token**.

The generated Access Token must be included in the `Authorization` header of every API request. Please also read [#detailed-steps-to-generate-access-token](how-to-integrate-aadhaar-verification-apis.md#detailed-steps-to-generate-access-token "mention")section.

## Generate Aadhaar OTP

Generates an OTP on the mobile number linked with the Aadhaar number.

### POST /api/v1/aadhaar/otp/generate

#### Request Body

```
{
  "aadhaar_number": "111122223333",
  "reason": "For KYC"
}
```

| Field            | Type   | Required | Description                                                                                                    |
| ---------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------------- |
| `aadhaar_number` | string | Yes      | 12-digit Aadhaar number of the user. **For development/sandbox mode, use `111122223333`.**                     |
| `reason`         | string | Yes      | Purpose for generating the OTP (for example: `"For KYC"`). This may be used for audit and compliance purposes. |

#### Successful Response

```
{
  "success": "true",
  "message": "success",
  "data": {
    "ref_id": "3f4d8a6d-8f4c-4d7d-bbb7-7d7d73d83b44",
    "message": "OTP generated successfully."
  }
}
```

| Field          | Type   | Description                                                                                                                                   |
| -------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `success`      | string | Indicates whether the request was processed successfully.                                                                                     |
| `message`      | string | Overall status of the API response.                                                                                                           |
| `data.ref_id`  | string | Reference ID for this OTP generation request. This value **must be passed** to the **OTP Verify API** along with the OTP entered by the user. |
| `data.message` | string | Additional message describing the result of the operation.                                                                                    |

#### Error Response

```
{
    "success": false,
    "error": {
        "code": "400",
        "message": ""Invalid Aadhaar OTP""
    }
}
```

`error.details` holds one or more readable messages that you can show to the end user.

#### Status codes

| Status | Message in error.details                                                                        | Meaning and what to do                                                                                                                                                      |
| ------ | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 201    | OTP sent successfully                                                                           | The OTP was sent. Keep `ref_id` for the verify call. It is valid for 10 minutes.                                                                                            |
| 400    | Invalid Aadhaar number Invalid Aadhaar details                                                  | The Aadhaar number is not valid or not in the 12-digit format. Ask the user to check it. Retrying the same number will not help.                                            |
| 400    | This Aadhaar number is not linked to a mobile number, so an OTP cannot be sent                  | OTP verification is not possible for this Aadhaar number. Offer the user another verification method.                                                                       |
| 400    | aadhaar\_number must be a string reason should not be empty                                     | The request body is incomplete or has the wrong types. Fix the request.                                                                                                     |
| 401    | Invalid or expired token Token expired                                                          | Your access token is missing, invalid or expired. Get a new token and retry.                                                                                                |
| 402    | Insufficient credits                                                                            | Your account has run out of credits. Top up from the dashboard.                                                                                                             |
| 429    | An OTP was already requested for this Aadhaar number. Please try again after 45 seconds         | An OTP was sent recently. Wait the number of seconds shown, then retry. The user may already have the earlier OTP, but it has no usable `ref_id`, so they need the new one. |
| 429    | Aadhaar verification request limit exceeded. Please try again later                             | Too many requests. Back off and retry later.                                                                                                                                |
| 502    | Aadhaar verification service is temporarily unavailable OTP could not be sent. Please try again | The Aadhaar network did not respond and no OTP was sent. Wait about 60 seconds and retry once. Don't retry in a tight loop.                                                 |
| 500    | Internal server error                                                                           | An unexpected error on our side. Retry later, and contact support if it continues.                                                                                          |



## Verify Aadhaar OTP

Verifies the OTP entered by the user and returns the verified Aadhaar details obtained from UIDAI.

> **When to use:**\
> Invoke this API after successfully generating an OTP using the **Generate Aadhaar OTP API**.

### POST /api/v1/aadhaar/otp/verify

#### Request Body

```
{
  "ref_id": "3f4d8a6d-8f4c-4d7d-bbb7-7d7d73d83b44",
  "otp": "111111"
}
```

| Field    | Type   | Required | Description                                                                                               |
| -------- | ------ | -------- | --------------------------------------------------------------------------------------------------------- |
| `ref_id` | string | Yes      | Reference ID returned by the **Generate Aadhaar OTP API**.                                                |
| `otp`    | string | Yes      | 6-digit OTP received on the Aadhaar-linked mobile number. **For sandbox/development mode, use `111111`.** |

#### Successful Response

Example

```json
{
  "success": "true",
  "message": "success",
  "data": {
    "verified": true,
    "aadhaarData": {
      "referenceId": "01*********7022057***79",
      "name": "XYZ",
      "dob": "30-09-1996",
      "gender": "M",
      ...
      ...
      ...,
      "villageTownCity": "Bihar",
      "jpegImage": "<Base64 Encoded Image>"
    }
  }
}
```

| Field              | Type    | Description                                                                          |
| ------------------ | ------- | ------------------------------------------------------------------------------------ |
| `success`          | string  | Indicates whether the request was processed successfully.                            |
| `message`          | string  | Overall status of the API response.                                                  |
| `data.verified`    | boolean | Indicates whether the Aadhaar data and digital signature were successfully verified. |
| `data.aadhaarData` | object  | Verified Aadhaar details returned after successful verification.                     |

The response contains verified Aadhaar information returned by UIDAI. The `photo` field can be directly used with the Face Match API.



#### Status Codes

| Status | Message in error.details                                                                                 | Meaning and what to do                                                                                                                  |
| ------ | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 200    | (no error)                                                                                               | Verified. Read `data.aadhaarData`, or `data.presentation` if you sent a `QueryRequest`.                                                 |
| 400    | Invalid Aadhaar OTP                                                                                      | The OTP is wrong. The user can enter it again with the same `ref_id`.                                                                   |
| 400    | Aadhaar OTP could not be verified. Please request a new OTP and try again Invalid or expired Aadhaar OTP | This OTP can't be used. Call generate again for a new OTP.                                                                              |
| 400    | OTP is required otp must be a string                                                                     | The request body is incomplete. Fix the request.                                                                                        |
| 401    | Invalid or expired token                                                                                 | Your access token is missing, invalid or expired. Get a new token and retry.                                                            |
| 402    | Insufficient credits                                                                                     | Your account has run out of credits. Top up from the dashboard.                                                                         |
| 404    | Reference id not found OTP has expired or is no longer valid. Please request a new OTP                   | The `ref_id` is unknown, more than 10 minutes old, or its OTP has expired. Call generate again for a new OTP.                           |
| 429    | OTP verification is still in progress. Please try again after 30 seconds                                 | An earlier verify for this OTP is still being processed. Wait the number of seconds shown, then retry with the same `ref_id` and OTP.   |
| 502    | Aadhaar verification service is temporarily unavailable. Please request a new OTP and try again          | The Aadhaar network did not respond, and the OTP can no longer be used. Don't resubmit the same OTP. Call generate again for a new one. |
| 500    | Internal server error                                                                                    | An unexpected error on our side. Retry later, and contact support if it continues.                                                      |

## Verify Aadhaar Secure QR

Verifies the authenticity of an Aadhaar Secure QR Code by validating its digital signature and extracting the Aadhaar details embedded within it.

Unlike a standard QR code scanner, this API performs **cryptographic signature verification** to ensure that the QR code was issued by UIDAI and has not been tampered with.

> **When to use:**\
> Use this API when the user presents a physical or digital Aadhaar card containing a Secure QR Code. This API provides an offline Aadhaar verification mechanism without requiring OTP authentication.

### POST /api/v1/aadhaar/qr/verify

#### Request Body

```json
{
  "qrString": "<Aadhaar QR String>"
}
```

| Field      | Type   | Required | Description                                                                                                                                                           |
| ---------- | ------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `qrString` | string | Yes      | The Aadhaar Secure QR Code content extracted by the client application after scanning the Aadhaar card. The complete QR string should be passed without modification. |

#### What Happens Internally?

Hypersign

* verifies UIDAI digital signature
* validates QR authenticity
* extracts Aadhaar information
* extracts Aadhaar photograph
* returns verified data

#### Successful Response

```
{
  "success": "true",
  "message": "success",
  "data": {
    "verified": true,
    "aadhaarData": {
      "referenceId": "01*********7022057***79",
      "name": "XYZ",
      "dob": "30-09-1996",
      "gender": "M",
      ..
      ...
      ...
      "mobileHash": "xxxxxx1234",
      "villageTownCity": "Bihar",
      "jpegImage": "<Base64 Encoded Image>"
    }
  }
}
```

The extracted `photo` can be used with the Face Match API.

| Field              | Type    | Description                                                                                 |
| ------------------ | ------- | ------------------------------------------------------------------------------------------- |
| `success`          | string  | Indicates whether the request was processed successfully.                                   |
| `message`          | string  | Overall status of the API response.                                                         |
| `data.verified`    | boolean | Indicates whether the Aadhaar Secure QR Code's digital signature was successfully verified. |
| `data.aadhaarData` | object  | Verified Aadhaar details extracted from the Secure QR Code.                                 |

> **Note:** The fields within `aadhaarData` are identical to those returned by the **Verify Aadhaar OTP API**. Refer to the **Aadhaar Data** section in the previous API for a complete description of each field.



## Aadhaar Face Match

Compares a live selfie captured by the user with the photograph obtained from the Aadhaar verification process and returns a biometric similarity score.

The Aadhaar photograph can be obtained from either:

* **Verify Aadhaar OTP API** (`POST /api/v1/aadhaar/otp/verify`)
* **Verify Aadhaar Secure QR API** (`POST /api/v1/aadhaar/qr/verify`)

> **When to use:**\
> Use this API when biometric verification is required in addition to Aadhaar verification. This API helps confirm that the person presenting the Aadhaar document is the legitimate Aadhaar holder.

### POST /api/v1/aadhaar/face/match

#### Request Body

```
{
  "face1": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ...",
  "face2": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ..."
}
```

| Field   | Type   | Required | Description                                                                                                                                                                                                                   |
| ------- | ------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `face1` | string | Yes      | Base64-encoded Aadhaar photograph returned by either the **Verify Aadhaar OTP API** or the **Verify Aadhaar Secure QR API**. The image must include the appropriate Data URI prefix (for example, `data:image/jpeg;base64,`). |
| `face2` | string | Yes      | Base64-encoded live selfie captured by the client application. The image must include the appropriate Data URI prefix (for example, `data:image/jpeg;base64,`).                                                               |

#### Successful Response

```json
{
  "success": "true",
  "message": "success",
  "data": {
    "userImageScore": 88.23,
    "verified": true
  }
}
```

| Field                 | Type    | Description                                                                                                          |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| `success`             | string  | Indicates whether the request was processed successfully.                                                            |
| `message`             | string  | Overall status of the API response.                                                                                  |
| `data.userImageScore` | number  | Similarity score between the Aadhaar photograph and the live selfie. Higher values indicate a stronger facial match. |
| `data.verified`       | boolean | Indicates whether the similarity score meets the configured verification threshold.                                  |

## Aadhaar Data Returned Through API

| Field               | Type           | Description                                                                                                                                                                                        |
| ------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `referenceId`       | string         | Masked Aadhaar reference identifier.                                                                                                                                                               |
| `name`              | string         | Full name of the Aadhaar holder.                                                                                                                                                                   |
| `dob`               | string         | Date of birth.                                                                                                                                                                                     |
| `gender`            | string         | Gender (`M`, `F`, or `O`).                                                                                                                                                                         |
| `careOf`            | string         | Parent, spouse, or guardian name.                                                                                                                                                                  |
| `house`             | string         | House or building name/number.                                                                                                                                                                     |
| `street`            | string         | Street or road name.                                                                                                                                                                               |
| `landmark`          | string         | Nearby landmark.                                                                                                                                                                                   |
| `villageTownCity`   | string         | Village, town, or city.                                                                                                                                                                            |
| `postOffice`        | string         | Post office name.                                                                                                                                                                                  |
| `subDistrict`       | string         | Sub-district or Taluk.                                                                                                                                                                             |
| `district`          | string         | District name.                                                                                                                                                                                     |
| `state`             | string         | State or Union Territory.                                                                                                                                                                          |
| `pincode`           | string         | Postal PIN code.                                                                                                                                                                                   |
| `mobileHash`        | string \| null | Hex-encoded SHA-256 hash of the Aadhaar-linked mobile number. Present only in older-format Aadhaar Secure QR codes; `null` for current QR codes or when no mobile number is linked.                |
| `mobileLast4Digits` | string \| null | Last 4 digits of the Aadhaar-linked mobile number. Present in current-format (V2/V3) Aadhaar Secure QR codes, which most users have; `null` for older QR codes or when no mobile number is linked. |
| `jpegImage`         | string         | Base64-encoded photograph of the Aadhaar holder. This image can be passed directly to the **Face Match API** for biometric verification.                                                           |

## Complete Integration Examples

### OTP + Face Match

{% code expandable="true" %}
```mermaid
sequenceDiagram
    autonumber

    participant User
    participant Client as Client Application
    participant Hypersign as Hypersign API
    participant UIDAI
    participant Face as Face Match Engine

    User->>Client: Enter Aadhaar Number

    Client->>Hypersign: POST /api/v1/aadhaar/otp/generate
    Note right of Client: aadhaar_number, reason

    Hypersign->>UIDAI: Generate OTP
    UIDAI-->>Hypersign: OTP Generated
    UIDAI-->>User: Send OTP to Registered Mobile

    Hypersign-->>Client: success, ref_id

    User->>Client: Enter OTP

    Client->>Hypersign: POST /api/v1/aadhaar/otp/verify
    Note right of Client: ref_id, otp

    Hypersign->>UIDAI: Verify OTP
    UIDAI-->>Hypersign: Aadhaar Verified + Aadhaar Data

    Hypersign-->>Client: Aadhaar Details + jpegImage

    User->>Client: Capture Live Selfie

    Client->>Hypersign: POST /api/v1/aadhaar/face/match
    Note right of Client: face1 = Aadhaar Photo\nface2 = Live Selfie

    Hypersign->>Face: Compare Faces
    Face-->>Hypersign: Similarity Score + Verification Result

    Hypersign-->>Client: verified, userImageScore

    Client-->>User: Identity Verification Complete

```
{% endcode %}

### QR + Face Match

{% code overflow="wrap" expandable="true" %}
```mermaid
sequenceDiagram
    autonumber

    participant User
    participant Client as Client Application
    participant Hypersign as Hypersign API
    participant Face as Face Match Engine

    User->>Client: Scan Aadhaar Secure QR Code

    Client->>Client: Extract QR String

    Client->>Hypersign: POST /api/v1/aadhaar/qr/verify
    Note right of Client: qrString

    Hypersign->>Hypersign: Verify UIDAI Digital Signature
    Hypersign->>Hypersign: Extract Aadhaar Data & Photograph

    Hypersign-->>Client: Aadhaar Details + jpegImage

    User->>Client: Capture Live Selfie

    Client->>Hypersign: POST /api/v1/aadhaar/face/match
    Note right of Client: face1 = Aadhaar Photo\nface2 = Live Selfie

    Hypersign->>Face: Compare Faces
    Face-->>Hypersign: Similarity Score + Verification Result

    Hypersign-->>Client: verified, userImageScore

    Client-->>User: Identity Verification Complete
```
{% endcode %}

### OTP Only

{% code overflow="wrap" expandable="true" %}
```mermaid


sequenceDiagram
    autonumber

    participant User
    participant Client as Client Application
    participant Hypersign as Hypersign API
    participant UIDAI

    User->>Client: Enter Aadhaar Number

    Client->>Hypersign: POST /api/v1/aadhaar/otp/generate
    Note right of Client: aadhaar_number, reason

    Hypersign->>UIDAI: Generate OTP
    UIDAI-->>Hypersign: OTP Generated
    UIDAI-->>User: Send OTP to Registered Mobile

    Hypersign-->>Client: success, ref_id

    User->>Client: Enter OTP

    Client->>Hypersign: POST /api/v1/aadhaar/otp/verify
    Note right of Client: ref_id, otp

    Hypersign->>UIDAI: Verify OTP
    UIDAI-->>Hypersign: Aadhaar Verified + Aadhaar Data

    Hypersign-->>Client: Aadhaar Verification Result

    Client-->>User: Verification Complete

```
{% endcode %}

## Choosing the Right Verification Flow

The choice of verification flow depends on the level of identity assurance your application requires.

| Capability                                |        Aadhaar Verification + Face Match (OTP + Face Match / QR + Face Match)       |               Aadhaar Verification Only (OTP)              |
| ----------------------------------------- | :---------------------------------------------------------------------------------: | :--------------------------------------------------------: |
| Verifies Aadhaar Information              |                                          ✅                                          |                              ✅                             |
| Verifies the Person is the Aadhaar Holder |                                          ✅                                          |                              ❌                             |
| Biometric Face Verification               |                                          ✅                                          |                              ❌                             |
| Helps Prevent Identity Fraud              |                                          ✅                                          |                              ❌                             |
| Higher Identity Assurance                 |                                          ✅                                          |                         ⚠️ Limited                         |
| Recommended For                           | Banking, Financial Services, Insurance, High-value Transactions, Digital Onboarding | Low-risk onboarding, Basic KYC, Mobile Number Verification |

> **Why add Face Match?**
>
> OTP verification confirms that the user has access to the mobile number linked to the Aadhaar. However, it does **not** confirm that the person entering the OTP is the actual Aadhaar holder.
>
> Face Match adds a biometric verification step by comparing the Aadhaar photograph with a live selfie, providing a much higher level of confidence that the individual being onboarded is the legitimate Aadhaar holder.

### Recommended Verification Flow by Use Case

| Use Case                                | Recommended Flow                  |
| --------------------------------------- | --------------------------------- |
| Banking & Financial Services            | Aadhaar Verification + Face Match |
| NBFC Loan Onboarding                    | Aadhaar Verification + Face Match |
| Insurance KYC                           | Aadhaar Verification + Face Match |
| Securities & Investment Account Opening | Aadhaar Verification + Face Match |
| Digital Customer Onboarding             | Aadhaar Verification + Face Match |
| High-value Transactions                 | Aadhaar Verification + Face Match |
| Employee Verification                   | Aadhaar Verification + Face Match |
| Telecom SIM Verification                | Aadhaar Verification Only\*       |
| Low-risk Customer Onboarding            | Aadhaar Verification Only         |
| Basic Identity Verification             | Aadhaar Verification Only         |
| Mobile Number Verification              | Aadhaar Verification Only         |

> **Note:** _If stronger identity assurance or fraud prevention is required, Face Match can be added to the Aadhaar verification flow._

## Privacy by Design with Selective Disclosure

### Why Request Only the Data You Need?

Many applications do not require the complete Aadhaar record to perform their business function.

For example:

* An age-gated service may only need the user's **date of birth**.
* A customer onboarding flow may only require the **name** and **reference ID**.
* A logistics application may only need the **name** and **address**.
* An employee verification portal may only require the **name** and **photograph**.

Requesting the complete Aadhaar dataset when only a few attributes are required increases the amount of personal data processed by your application.

Modern privacy regulations, including India's **Digital Personal Data Protection (DPDP) Act**, encourage organizations to collect and process only the personal data necessary for a specific purpose. Reducing the amount of personal data handled by your application lowers privacy risk, simplifies compliance, and limits unnecessary exposure of sensitive information.

Hypersign helps you implement this **Privacy by Design** approach from day one through **Selective Disclosure**.<br>

#### **What is Selective Disclosure?**

Selective Disclosure is a privacy-preserving mechanism that allows a verifier to request **only the Aadhaar > attributes required for a specific business purpose**, instead of receiving the complete Aadhaar record. Instead > of disclosing all available Aadhaar information, the API returns only the fields requested by your application. For example, if your application only requires:

* Name
* Date of Birth
* Reference ID the response will contain only those attributes.

#### **How does Selective Disclosure helps your organizations?**

* Reduce personal data processing
* Follow the principle of data minimization
* Lower compliance and privacy risks
* Build privacy-first applications

### Using Selective Disclosure

Selective Disclosure is supported by both Aadhaar verification APIs:

* `POST /api/v1/aadhaar/otp/verify`
* `POST /api/v1/aadhaar/qr/verify`

To request only specific Aadhaar attributes, include an additional `QueryRequest` object in the request body.

#### Request Format

```json
{
  "... existing request fields ...",

  "QueryRequest": {
    "query": [
      {
        "type": "QueryByFrame",
        "credentialQuery": {
          "frame": {
            "@context": [
              "https://www.w3.org/2018/credentials/v1",
              "https://w3id.org/citizenship/v1",
              "https://w3id.org/security/bbs/v1"
            ],
            "type": [
              "VerifiableCredential",
              "AadhaarCardCredential"
            ],
            "issuer": {},
            "issuanceDate": {},
            "credentialSubject": {
              "@explicit": true,
              "type": [
                "AadhaarCard",
                "Person"
              ],
              "referenceId": {},
              "name": {},
              "dob": {}
            }
          }
        }
      }
    ],
    "domain": "verifier.example.com", // verifier domain name
    "challenge": "99612b24-63a9-11ea-b99f-4f66f3e4f81a" // challenge can be generated and stored on your server
  }
}
```

The requested Aadhaar attributes are specified inside the `credentialSubject` object. To request an attribute, include its field name with an empty object (`{}`).

For example:

```json
"credentialSubject": {
  "@explicit": true,
  "type": [
    "AadhaarCard",
    "Person"
  ],
  "name": {},
  "dob": {},
  "referenceId": {}
}
```

The API will return only:

* `name`
* `dob`
* `referenceId`

\
You can choose fields from [#aadhaar-data-returned-through-api](how-to-integrate-aadhaar-verification-apis.md#aadhaar-data-returned-through-api "mention")

#### Response Format

When **Selective Disclosure** is used, the response format differs from the standard Aadhaar verification response.

Instead of returning the complete `aadhaarData` object, the API returns a **W3C Verifiable Presentation (VP)** containing only the attributes requested in the `QueryRequest`.

**Example Response**

```json
{
  "success": true,
  "message": "success",
  "data": {
    "verified": true,
    "presentation": {
      "...": "Verifiable Presentation"
    }
  }
}
```

The `presentation` contains:

* A **Verifiable Presentation**
* One or more **Verifiable Credentials**
* Only the Aadhaar attributes requested in the `credentialSubject` frame
* Cryptographic proofs proving the authenticity and integrity of the disclosed information

The returned `presentation` follows the **W3C Verifiable Credentials** specification and contains:

| Property               | Description                                                                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `holder`               | DID of the Aadhaar holder presenting the credential.                                                                                       |
| `verifiableCredential` | Contains the selectively disclosed Aadhaar attributes.                                                                                     |
| `credentialSubject`    | Contains only the requested Aadhaar fields.                                                                                                |
| `proof`                | Cryptographic proof demonstrating that the disclosed attributes originate from a valid Aadhaar credential and have not been tampered with. |

Sample Response where the verifier only requested name and dob:

{% code overflow="wrap" expandable="true" %}
```json
{
  "success": true,
  "message": "success",
  "data": {
    "verified": true,
    "presentation": {
      "@context": [
        "https://www.w3.org/2018/credentials/v1",
        "https://w3id.org/citizenship/v1",
        "https://w3id.org/security/bbs/v1"
      ],
      "type": "VerifiablePresentation",
      "holder": "did:hid:z6MkwK7q57hdxE1hp3KR93W3Gd68x4Fc6G4Wp3SVSYqZqahS",
      "verifiableCredential": [
        {
          "@context": [
            "https://www.w3.org/2018/credentials/v1",
            "https://w3id.org/citizenship/v1",
            "https://w3id.org/security/bbs/v1"
          ],
          "id": "vc:hid:testnet:zkFzFSjfY1zNei6UD6SSRcDyPskh6DDJ6xrEsbuojt2fehBu48",
          "type": [
            "AadhaarCardCredential",
            "VerifiableCredential"
          ],
          "credentialSubject": {
            "id": "did:hid:z6MkwK7q57hdxE1hp3KR93W3Gd68x4Fc6G4Wp3SVSYqZqahS",
            "type": [
              "Person",
              "AadhaarCard"
            ],
            "dob": "09-06-1998",
            "name": "Amrita Kumari",
          },
          "issuanceDate": "2026-07-07T01:29:40.250Z",
          "issuer": "did:hid:z6MkmYYZ8iquQVoCVtjZYC4YT4Q3rS8ad8S69Fho6SBKRXZD",
          "proof": {
            "type": "BbsBlsSignatureProof2020",
            "created": "2026-07-07T01:29:40Z",
            "nonce": "LmztbVCHaHYgol73+4NXwoAPjUoham6LG6OyA2/o2HmvyiCMoObtKmYZdILMGWKDZPc=",
            "proofPurpose": "assertionMethod",
            "proofValue": "ABkB8DMvl5xbPGF+UqtA......aCj7hlMrAc5bR0kb2xxEFccH",
            "verificationMethod": "did:hid:z6MkmYYZ8iquQVoCVtjZYC4YT4Q3rS8ad8S69Fho6SBKRXZD#key-3"
          }
        }
      ],
      "proof": {
        "type": "BbsBlsSignature2020",
        "created": "2026-07-07T01:29:40Z",
        "challenge": "99612b24-63a9-11ea-b99f-4f66f3e4f81a",
        "domain": "verifier.example.com",
        "proofPurpose": "authentication",
        "proofValue": "laTiLAE11kDzYMFBU3ZVnv...BkG7KYma9urLMBCo4x5JoTWPaG1p7URXapIpy1ng+avITVXJin9XQoxPxyNA==",
        "verificationMethod": "did:hid:z6MkwK7q57hdxE1hp3KR93W3Gd68x4Fc6G4Wp3SVSYqZqahS#key-3"
      }
    }
  }
}
```
{% endcode %}

## Detailed Steps To Generate Access Token

### Step 1: Generate a KYC API Secret

Log in to the [**Hypersign Dashboard**](https://entity.dashboard.hypersign.id/) and navigate to: **Developer Hub → API Keys**

Generate a new **KYC API Secret** and securely store it in your application's environment variables.

Example:

```
KYC_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxx
```

> **Important:** Never expose your `KYC_API_SECRET` in client-side applications (Web, Android, or iOS). It should only be used from your trusted backend or server environment.

### Step 2: Generate an Access Token

Exchange the `KYC_API_SECRET` for an Access Token by calling the following endpoint.

#### Request

```
POST https://api.entity.dashboard.hypersign.id/api/v1/app/oauth?grant_type=access_service_kyc
```

#### Request Headers



| Header           | Value              |
| ---------------- | ------------------ |
| X-Api-Secret-Key | `<KYC_API_SECRET>` |
| Accept           | application/json   |

#### Successful Response

```
{
  "access_token": "<ACCESS_TOKEN>",
  "expiresIn": 3600
}
```

The returned Access Token is valid until the time specified by the `expiresIn` field.

**Do not generate a new Access Token before every API call.**

Instead:

* Cache the Access Token locally.
* Reuse the cached token for subsequent API requests.
* Automatically generate a new Access Token only after the current token expires.

### Step 3: Authenticate API Requests

Include the generated Access Token in the `Authorization` header of every Aadhaar Verification API request.

#### Required Headers

| Header        | Value                   |
| ------------- | ----------------------- |
| Authorization | `Bearer <ACCESS_TOKEN>` |
| Content-Type  | `application/json`      |

All APIs require authentication. Include the following headers with every request.

***

## Need Help?



For complete request/response schemas, SDKs, and API playground, refer to the Hypersign OpenAPI documentation.<br>

<br>

#### &#x20;  <br>
