# How to integrate consent management?

Use Hypersign consent management to ask people before you use their data, and to keep proof of what they agreed to. This guide shows how to add it to a journey that you already have.

**In short:** you add one consent screen before you collect any data, and a few API calls behind it. Your existing verification or business process does not change.

## Where you can use it

You can use it wherever you need someone's permission to collect, check, share or keep their data:

| Who              | Asks for consent to             | Later, someone says                   | Your record shows                            |
| ---------------- | ------------------------------- | ------------------------------------- | -------------------------------------------- |
| **Hospital**     | Share a report with the insurer | "Who allowed you to share my report?" | The patient's consent, and when it was given |
| **Lender**       | Check a bank statement          | "Why did you look at my account?"     | The purpose that was agreed to               |
| **Event gate**   | Scan a guest's face at the gate | "Why did you scan my face?"           | The consent, and for what use                |
| **Hiring team**  | Keep a CV on file for one year  | "Why do you still have my CV?"        | How long you may keep it                     |
| **Online shop**  | Send offers by email            | "Why do you email me?"                | The exact text that was agreed to            |
| **Any business** | Check a customer's identity     | "Why do you have my date of birth?"   | Which data was listed, and why               |

The steps are the same for all of them. Only the text of your notice changes.

### The example in this guide

We use the last one: **EventCo sells tickets, and must check a buyer's full name and date of birth.** It already has an ID verification step, and wants to add consent to it.

If your case is different, replace "ID verification" with your own step, such as sharing the report or checking the bank statement.

## Contents

1. [What you add to your journey](how-to-integrate-consent-management.md#1-what-you-add-to-your-journey)
2. [Before you start](how-to-integrate-consent-management.md#2-before-you-start)
3. [Set up once: create your notice](how-to-integrate-consent-management.md#3-set-up-once-create-your-notice)
4. [For each user: ask, record, continue](how-to-integrate-consent-management.md#4-for-each-user-ask-record-continue)
5. [Connect it to your existing verification](how-to-integrate-consent-management.md#5-connect-it-to-your-existing-verification)
6. [When something goes wrong](how-to-integrate-consent-management.md#6-when-something-goes-wrong)
7. [After you have the consent](how-to-integrate-consent-management.md#7-after-you-have-the-consent)
8. [Go-live checklist](how-to-integrate-consent-management.md#8-go-live-checklist)
9. [API reference](how-to-integrate-consent-management.md#9-api-reference)

## 1. What you add to your journey

| Your journey today                           | With consent                                   |
| -------------------------------------------- | ---------------------------------------------- |
| 1. User starts verification                  | 1. User starts verification                    |
|                                              | **2. User reads your notice and agrees**       |
| 2. User gives their ID document and a selfie | 3. User gives their ID document and a selfie   |
| 3. You get their name and date of birth      | 4. You get their name and date of birth        |
|                                              | **5. You save the `recordId` with the result** |

The consent screen comes **before** the user types an ID number, uploads a document or takes a selfie, because those are personal data too.

This is what happens behind the screen:

```mermaid
sequenceDiagram
    actor User
    participant App as Your app
    participant Server as Your server
    participant HS as Hypersign

    User->>App: Starts verification
    App->>Server: Start
    Server->>HS: Create the user's DID (first time only)
    Server->>HS: 1. Create a consent request
    HS-->>Server: Request with your signed notice
    Server-->>App: Notice text
    App-->>User: Consent screen
    User->>App: Taps "I agree"
    App->>Server: User agreed
    Server->>HS: 2. Agree
    HS-->>Server: Signed agreement
    Server->>HS: 3. Verify
    HS-->>Server: Consent record (recordId)
    Server->>HS: Your existing ID verification
    HS-->>Server: Name and date of birth
    Server->>Server: Save the result with the recordId
```

### Words used in this guide

| Word               | Meaning                                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Notice**         | What you tell the user: which data you want, why, and for how long. You create it once and use it for every user                    |
| **Request**        | You asking one user to agree to that notice. It is open for 30 minutes by default                                                   |
| **Agreement**      | The user's "yes", signed                                                                                                            |
| **Consent record** | The complete proof: the notice, the request and the agreement. Its ID is the `recordId`                                             |
| **Anchor**         | A fingerprint written to the blockchain. It proves when something existed and that it was not changed. It contains no personal data |
| **DID**            | A digital ID for your user. You create it through our API; the user does not see it                                                 |

## 2. Before you start

You need:

* Your **ID (KYC) service** and the **SSI service linked to it**, both in the Hypersign dashboard.
* An **issuer DID** set on your ID service. It signs your notices.
* The **API secret key** of each service.

### Get access tokens with the right permissions

You already use access tokens for our APIs. **A default token does not include the consent permissions, so you must ask for them.** Send the list when you create the token:

```bash
# KYC token
curl -X POST "https://api.entity.dashboard.hypersign.id/api/v1/app/oauth?grant_type=access_service_kyc" \
  -H "X-Api-Secret-Key: $KYC_API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"permissions": ["WRITE_CONSENT_REQUEST", "READ_CONSENT_REQUEST", "READ_CONSENT_RECORD"]}'

# SSI token
curl -X POST "https://api.entity.dashboard.hypersign.id/api/v1/app/oauth?grant_type=access_service_ssi" \
  -H "X-Api-Secret-Key: $SSI_API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"permissions": ["WRITE_DID", "WRITE_CREDENTIAL", "VERIFY_CREDENTIAL", "WRITE_PRESENTATION", "VERIFY_PRESENTATION", "CHECK_LIVE_STATUS"]}'
```

The token is in `access_token`. It is valid for 4 hours by default.

> **Your list replaces the default permissions.** If you use one KYC token for consent and for KYC sessions, add the session permissions you need to the list too, such as `WRITE_SESSION` and `READ_SESSION`. Or use two tokens.

> **Keep both tokens on your server.** Never send them to a browser or a mobile app. With them, anyone could record a consent that nobody gave.

### How to call the APIs

* **Consent APIs:** your ID service's API URL (`$KYC_URL` below) + `/api/v1/consent/...`, with the headers `x-kyc-access-token` and `x-ssi-access-token`. Results are inside `data`.
* **Creating a user's DID:** your SSI service's API URL (`$SSI_URL` below), with the header `Authorization: Bearer <SSI token>`. The result is not inside `data`.

Both URLs are in the dashboard.

### What it costs

**One consent costs 1 API credit of your ID service.** It is charged when a user agrees, in [step 2](how-to-integrate-consent-management.md#step-2-record-that-the-user-agreed). If the call returns an error, the credit is given back. The other consent APIs are free, so you do not pay when a user says no.

* **Call agree once for each request.** Every successful call costs 1 credit, also when you repeat it for the same request.
* **Your SSI service charges its own credits too,** because creating a DID, signing, checking and anchoring happen there:

| Step                                  | SSI API credits | SSI blockchain credits |
| ------------------------------------- | --------------- | ---------------------- |
| Create the user's DID (once per user) | 7               | 0                      |
| Step 1: create a request              | 5               | 2,000                  |
| Step 2: agree                         | 15              | 0                      |
| Step 3: verify                        | 15              | 2,000                  |

These are the usual amounts for a request that goes through without retries. Make sure that both services have enough credits.

## 3. Set up once: create your notice

The notice is what the user agrees to. Create it once in the dashboard, and use its ID for every user. You do not need any code for this.

### Create it in the dashboard

1. Open your ID service in the Hypersign dashboard.
2. In the menu, go to **Consent** → **Notices**, and click **Create notice**.
3. Fill in the form. For EventCo it looks like this:

| Field                                            | Example                                                                                                                                                                   |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Company name**                                 | EventCo Pvt Ltd                                                                                                                                                           |
| **Website**                                      | eventco.example                                                                                                                                                           |
| **Contact for data questions**                   | privacy@eventco.example                                                                                                                                                   |
| **Language**                                     | en                                                                                                                                                                        |
| **Purpose**                                      | To check your identity and age before you buy a ticket                                                                                                                    |
| **Data used** (one per line)                     | <p>Full name<br>Date of birth<br>Photo of your ID document, only to check your name and date of birth<br>Photo of your face, only to check that the document is yours</p> |
| **Shared with** (one per line)                   | Hypersign, which does the check for us                                                                                                                                    |
| **Kept until**                                   | 30 days after the event                                                                                                                                                   |
| **How to withdraw consent**                      | Write to privacy@eventco.example, or use Settings > Privacy in our app                                                                                                    |
| **How to complain to the Data Protection Board** | Write to us first. You can also complain to the data protection authority in your country                                                                                 |
| **Agree statement**                              | I agree to the use of my data as described above                                                                                                                          |

4. Under **Text shown to the user**, click **Write from the fields above** to get a first version. Read it, and change it where needed. This is the exact text that your user sees.
5. Click **Publish**. This signs the notice with your issuer DID. After that it cannot be edited, only replaced by a new version.

### Keep the notice ID in your configuration

The page now shows **Notice ID, for your API calls**. Copy it, and save it in your server's configuration, next to your API URLs:

```bash
# .env
KYC_URL=https://...              # API URL of your ID service
SSI_URL=https://...              # API URL of your SSI service
NOTICE_ID=ntc_3kQ9xWb7LmZa       # from Consent > Notices
```

Your server sends this ID each time it asks a user for consent, in [step 1](how-to-integrate-consent-management.md#step-1-create-a-consent-request).

* **One ID for each environment:** the notices in your development and production services have different IDs.
* **The ID stays the same when you publish a new version,** so you do not need to change your configuration.
* **For several purposes or languages,** create a notice for each one, and keep all their IDs, for example `NOTICE_ID_EN` and `NOTICE_ID_FR`.

### Get the notice right

* **List everything you handle, not only what you keep.** EventCo wants a name and a date of birth, but it also handles a photo of the document and of the user's face. A document can show more, such as an address or an ID number: list what you read from it.
* **Only write what is true.** If the notice says you do not keep the address, your system must not store it.
* **Make the text and the fields agree.** Both are signed. If you change a field, check the text too.
* **To change a notice,** open it in the dashboard and click **Publish new version**. New requests use it automatically. Earlier consents keep the version that the user saw.

**The law in your country decides what a notice must say,** for example which rights to mention, which authority to name, and in which languages. The scale icons in the form refer to India's data protection law; if you work in another country, follow your own. Ask your legal adviser to check the text. This guide explains the technology; it is not legal advice.

## 4. For each user: ask, record, continue

### Create the user's DID (once per user)

**Each user needs one DID, and you create it only once.** Save it against your own user ID, and use the same DID every time you ask that user for consent:

| Your user ID | User DID              |
| ------------ | --------------------- |
| `10482`      | `did:hid:z6Mkf5rG...` |
| `10483`      | `did:hid:z6MkhaXg...` |

Before you ask for consent, look up the user's DID in this table. Call the API only if there is none yet:

```bash
curl -X POST "$SSI_URL/api/v1/did/create" \
  -H "Authorization: Bearer $SSI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"namespace": "", "options": {"keyType": "Ed25519VerificationKey2020"}}'
```

The response has the new DID in `did`. Save it before you continue.

* **Do not create a new DID for each consent.** The user's consents would then be under different DIDs, and nothing in them would show that they belong to the same user.
* **Do not share a DID between users.** Their consents would look like one person's.
* **Keep this table safe.** We do not know your user IDs, so only you can tell which user a DID belongs to.
* Use this `keyType`, because consent works with no other.

### Step 1. Create a consent request

```bash
curl -X POST "$KYC_URL/api/v1/consent/requests" \
  -H "x-kyc-access-token: $KYC_TOKEN" \
  -H "x-ssi-access-token: $SSI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"noticeId": "'"$NOTICE_ID"'", "reference": "verify-K7QM29XD", "referenceLabel": "verification"}'
```

`noticeId` is the ID that you saved in your configuration in [section 3](how-to-integrate-consent-management.md#3-set-up-once-create-your-notice). The request uses the latest version of that notice. For all fields, see [create a consent request](how-to-integrate-consent-management.md#create-a-consent-request).

`reference` is your own code for this verification, 8 to 64 letters, digits, `-` or `_`. It lets you find the consent later.

> **Never put a name, phone number, email address or government ID number in `reference`,** and no hash of one. It becomes part of evidence that cannot be changed.

Save these on your server:

| From the response        | Why                                |
| ------------------------ | ---------------------------------- |
| `data.request.id`        | The `requestId` for the next steps |
| `data.request.challenge` | You need it in step 3              |

**Start early.** This call waits for the blockchain, usually less than a minute. Make it when the user starts the journey, not when the consent screen opens. Set your HTTP timeout to more than 60 seconds.

### Show the consent screen

Take the text from the response, so that the user sees exactly what was signed:

* **Notice text:** `data.request.notice.credentialSubject.displayedText`
* **Next to the checkbox or button:** `data.request.notice.credentialSubject.agreeStatement`

```
┌──────────────────────────────────────────────┐
│  EventCo Pvt Ltd asks for your consent.      │
│                                              │
│  Why we need your data                       │
│  To check your identity and age before ...   │
│                                              │
│  What we use                                 │
│  - Full name                                 │
│  - Date of birth                             │
│  ...                                         │
│                                              │
│  [ ] I agree to the use of my data as        │
│      described above                         │
│                                              │
│     [ No, thanks ]        [ I agree ]        │
└──────────────────────────────────────────────┘
```

* Do not tick the box for the user.
* Make "No" as easy to choose as "Yes".
* Show the text as it is: do not shorten or translate it.

**If the user says no,** do not make the next calls, and do not collect the data. The request expires on its own. We only know that nobody agreed in time, so save the "no" in your own system if you need it. Offer another way to continue if you have one.

### Step 2. Record that the user agreed

Call this only after the user taps "I agree":

```bash
curl -X POST "$KYC_URL/api/v1/consent/requests/agree" \
  -H "x-kyc-access-token: $KYC_TOKEN" \
  -H "x-ssi-access-token: $SSI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"requestId": "req_8fJ2mQx7VbN4tRk1LpZs9WcY", "decision": "agreed", "userDid": "did:hid:z6Mk..."}'
```

`data` is the signed agreement. Send all of it, unchanged, in the next step. For all fields, see [agree](how-to-integrate-consent-management.md#agree).

### Step 3. Verify it and get the consent record

```bash
curl -X POST "$KYC_URL/api/v1/consent/agreements/verify" \
  -H "x-kyc-access-token: $KYC_TOKEN" \
  -H "x-ssi-access-token: $SSI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"requestId": "req_8fJ2mQx7VbN4tRk1LpZs9WcY", "agreement": { }, "expectedChallenge": "chl_..."}'
```

Put the agreement from step 2 in `agreement`, and the challenge **that you saved in step 1** in `expectedChallenge`.

* **`data.verification.result` is `verified`:** you have the user's consent. `data.record.id` is the `recordId`. Save it, and continue with your verification.
* **It is `failed`:** nothing was saved. `data.verification.checks` says why. Do not collect the data.

For all fields, see [verify](how-to-integrate-consent-management.md#verify).

**The consent does not exist until this step succeeds.** If you stop after step 2, the request expires and you have no proof.

### Do not make the user wait

Step 3 also waits for the blockchain, usually less than a minute. But the consent is saved before that. To let the user continue sooner:

1. Start step 3 in the background.
2. Every second or two, call `GET /consent/requests/{requestId}`.
3. As soon as `data.status` is `used`, the consent is saved, and you can start your verification.
4. Save the `recordId` when step 3 finishes.

If step 3 does not finish, `GET /consent/requests?search={requestId}` has the `recordId` too, in `data.data[0].recordId`. For all filters, see [find requests](how-to-integrate-consent-management.md#find-requests).

## 5. Connect it to your existing verification

Your verification calls stay as they are. We do not link a consent to a verification for you, so **save the `recordId` next to the verification result**. That is how you later show which consent covers which check.

### If you use our KYC widget or KYC session APIs

Show the consent screen in your own app, and **open the widget, or start the capture of the selfie and document, only after step 3 succeeds.**

* The widget does not ask for this consent itself yet. Its own approval screen, where users share their verified data, is a different thing and does not replace it.
* List what the widget collects in your notice, under **Data used**.
* To find the consent from your session, send your session ID as `sessionId` when you create the consent request.

### If you use our government ID APIs

We have APIs that check an ID number with the issuer, such as Aadhaar and PAN in India. Ask for consent **before** you ask for the ID number:

```
Consent:  create request → consent screen → agree → verify → recordId
Yours:    ask for the ID number, and call the API as you do today
Save:     name and date of birth + recordId
```

* Add the ID number to your notice, under **Data used**.
* These APIs can return more than you need, such as gender, address and photo. Mention that in your notice, take only the fields you need, and do not write the full response to your database or logs.

### If you verify users yourself, or do something else with the data

It works the same way: the consent APIs do not need our verification APIs. After step 3 succeeds, run your own step: call another provider, share the report, or start the face scan. Name everyone who receives the data in your notice, under **Shared with**.

### A table for your database

One row for each time you ask is enough:

| Column            | Example                       | Saved when             |
| ----------------- | ----------------------------- | ---------------------- |
| `user_id`         | `10482`                       | You create the request |
| `reference`       | `verify-K7QM29XD`             | You create the request |
| `request_id`      | `req_8fJ2...`                 | Step 1                 |
| `challenge`       | `chl_...`                     | Step 1                 |
| `consent_status`  | `asked`, `agreed`, `declined` | As the user goes on    |
| `record_id`       | `rec_a0a3...`                 | Step 3                 |
| `verification_id` | Your verification result      | After the verification |

Keep the user's DID in your user table, not here: it belongs to the user, and is the same for all their consents.

## 6. When something goes wrong

| What you see                    | What it means                                                                                        | What to do                                                                                                                    |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `400`                           | A field is missing or not valid                                                                      | Read `error.details`                                                                                                          |
| `401`                           | A token is missing or expired, or the SSI token is not for the SSI service linked to your ID service | Get a new token                                                                                                               |
| `403`                           | The token does not have the permission                                                               | Create the token with the list in [section 2](how-to-integrate-consent-management.md#2-before-you-start)                      |
| `409` on agree or verify        | The request is already used, expired, or not anchored yet. `error.details` says which                | Expired: create a new request and ask the user again. Not anchored: try again in a few seconds                                |
| `504` when you create a request | The request exists, but the blockchain is slow                                                       | Take the `requestId` from the error. Call `GET /consent/requests/{requestId}` every few seconds until `data.package` is there |
| `502` when you create a request | The request could not be created                                                                     | Create a new one                                                                                                              |
| `502` or `504` on verify        | Usually the consent is already saved, and only its anchor is late or failed                          | Send the same agreement again. You get the same record                                                                        |
| `402` on agree                  | Your ID service does not have enough credits                                                         | Add credits in the dashboard, and call again                                                                                  |
| `502` that keeps coming back    | The SSI service or the blockchain has a problem, or your SSI service does not have enough credits    | Read `error.details`, and check the credits of your SSI service                                                               |
| Your own timeout                | You do not know if the call arrived                                                                  | Agree and verify: send the same call again                                                                                    |

**Until step 3 succeeds or the request's status is `used`, you do not have consent.** Do not collect the data "for now".

## 7. After you have the consent

### See your consents

In the dashboard, open your ID service → **Consent**. You see how many users were asked and agreed, and every request with its status. Open one to see its notice, timeline and signed documents.

### Show proof to an auditor

In the dashboard, open a consent and click **Export record**. With the API:

```bash
curl "$KYC_URL/api/v1/consent/consents/rec_a0a3W98QYgU1D2Hiw2JqAJfw/report" \
  -H "x-kyc-access-token: $KYC_TOKEN"
```

`data` is the complete evidence. An auditor can check it against the blockchain without relying on us.

**What it proves:** which notice was used, that the agreement was signed for this request, when, and that nothing was changed since.

**What it does not prove:** who the person was, or that they read the notice. In this guide the user's key is held by the SSI service, so the signature is made for them after your app tells us that they agreed. Your `recordId` next to the verification result is what connects the consent to a verified person.

### If a user withdraws

There is no withdraw API yet. Do this in your own system:

1. Save the date of withdrawal next to the `recordId`.
2. Stop using the data, and delete it unless a law requires you to keep it.
3. Keep the consent record: it proves that you had consent until then.

### When to ask again

* You want to use the data for a **new purpose**, collect **more data**, or share it with **someone else**. Publish a new version of the notice first.
* The user withdrew earlier and comes back.

## 8. Go-live checklist

**Test in your development service first**

* [ ] Go through the whole journey with test data.
* [ ] Say no: no data is collected.
* [ ] Wait until the request expires: the user is asked again.
* [ ] Ask the same user twice: both consents have the same user DID.
* [ ] Send the same verify call twice: you get the same `recordId`.
* [ ] Find the consent in the dashboard, and export its record.

**Before you go live**

* [ ] Your legal adviser approved the notice, in every language you use.
* [ ] The notice follows the law of each country you use it in.
* [ ] The notice lists everything you collect, everyone who gets it, and how long you keep it.
* [ ] The consent screen comes before the first personal data.
* [ ] The box is not ticked in advance, and "No" works.
* [ ] Both tokens are only on your server, and you renew them before they expire.
* [ ] HTTP timeouts are more than 60 seconds.
* [ ] Your ID service and SSI service both have enough credits.
* [ ] `reference` contains no personal data.
* [ ] Every user has one DID, saved against your user ID.
* [ ] Every verification result has its `recordId`.
* [ ] Users can withdraw as easily as they agreed.
* [ ] You created the notice in your production service, and its ID is in your production configuration.

## 9. API reference

These are all the APIs that this guide uses:

| API                                                                                                         | What it does                               | Permission of the KYC token |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------- |
| [`POST /api/v1/did/create`](how-to-integrate-consent-management.md#create-a-user-did)                       | Create a user's DID, once per user         | None. This is an SSI API    |
| [`POST /api/v1/consent/requests`](how-to-integrate-consent-management.md#create-a-consent-request)          | Step 1: create a request                   | `WRITE_CONSENT_REQUEST`     |
| [`POST /api/v1/consent/requests/agree`](how-to-integrate-consent-management.md#agree)                       | Step 2: record that the user agreed        | `WRITE_CONSENT_REQUEST`     |
| [`POST /api/v1/consent/agreements/verify`](how-to-integrate-consent-management.md#verify)                   | Step 3: verify, and get the consent record | `WRITE_CONSENT_REQUEST`     |
| [`GET /api/v1/consent/requests/{requestId}`](how-to-integrate-consent-management.md#get-one-request)        | Check one request                          | `READ_CONSENT_REQUEST`      |
| [`GET /api/v1/consent/requests`](how-to-integrate-consent-management.md#find-requests)                      | Find requests and their `recordId`         | `READ_CONSENT_REQUEST`      |
| [`GET /api/v1/consent/consents/{recordId}/report`](how-to-integrate-consent-management.md#get-the-evidence) | Get the evidence for an auditor            | `READ_CONSENT_RECORD`       |

**Headers of the consent APIs**

| Header               | Required                 | Value                                                                                                               |
| -------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `x-kyc-access-token` | Yes                      | Your KYC token                                                                                                      |
| `x-ssi-access-token` | Yes for the `POST` calls | Your SSI token. The `GET` calls work without it, but then they cannot see that an anchor failed: it stays `pending` |
| `Content-Type`       | For the `POST` calls     | `application/json`                                                                                                  |

The consent responses below show what is inside `data`. `...` marks parts that are left out here. Times are in UTC.

### Create a user DID

`POST {SSI_URL}/api/v1/did/create`, with the header `Authorization: Bearer <SSI token>`

| Field             | Required         | Meaning                             |
| ----------------- | ---------------- | ----------------------------------- |
| `namespace`       | Yes              | Send an empty text, `""`            |
| `options.keyType` | Yes, for consent | Always `Ed25519VerificationKey2020` |

From the response you need only `did`. It is not inside `data`.

### Create a consent request

`POST {KYC_URL}/api/v1/consent/requests`

| Field            | Required | Meaning                                                                                                                                                      |
| ---------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `noticeId`       | Yes      | The notice to show, from your configuration                                                                                                                  |
| `version`        | No       | A version of the notice, as a number. Default: the latest                                                                                                    |
| `reference`      | No       | Your own code for the user or transaction: 8 to 64 letters, digits, `-` or `_`. Values that look like a phone number, an Aadhaar number or a PAN are refused |
| `referenceLabel` | No       | What the reference is, such as `order`: 1 to 32 letters, digits, `-` or `_`                                                                                  |
| `sessionId`      | No       | Your session ID, to find the request later: 1 to 128 letters, digits, `-` or `_`. It is not part of the signed evidence                                      |
| `challenge`      | No       | Your own one-time value: 16 to 128 letters, digits, `-` or `_`. We make one if you leave it out                                                              |

**Response** (`201`):

```json
{
  "type": "ConsentRequestPackage",
  "version": 1,
  "request": {
    "type": "ConsentRequest",
    "version": 1,
    "id": "req_8fJ2mQx7VbN4tRk1LpZs9WcY",
    "company": "did:hid:...",
    "domain": "eventco.example",
    "challenge": "chl_...",
    "reference": "verify-K7QM29XD",
    "referenceLabel": "verification",
    "created": "2026-12-30T10:15:00Z",
    "validUntil": "2026-12-30T10:45:00Z",
    "notice": {
      "credentialSubject": {
        "displayedText": "The full text for the user",
        "agreeStatement": "I agree to the use of my data as described above",
        "...": "..."
      },
      "...": "..."
    }
  },
  "requestAnchorCredential": { "...": "..." },
  "requestAnchorTx": { "network": "...", "txHash": "..." }
}
```

| Field                                        | Meaning                                                                            |
| -------------------------------------------- | ---------------------------------------------------------------------------------- |
| `request.id`                                 | The `requestId` for the other calls                                                |
| `request.company`                            | Your issuer DID                                                                    |
| `request.domain`                             | The website in your notice                                                         |
| `request.challenge`                          | Save it: verify needs it                                                           |
| `request.validUntil`                         | The consent must be verified before this time                                      |
| `request.notice`                             | Your signed notice. Its fields are in `credentialSubject`                          |
| `requestAnchorCredential`, `requestAnchorTx` | The request's anchor, and its blockchain transaction. You do not need to save them |

### Agree

`POST {KYC_URL}/api/v1/consent/requests/agree`

| Field                      | Required | Meaning                                                                      |
| -------------------------- | -------- | ---------------------------------------------------------------------------- |
| `requestId`                | Yes      | `request.id` from the call before                                            |
| `decision`                 | Yes      | Always `agreed`                                                              |
| `userDid`                  | Yes      | The user's DID                                                               |
| `userVerificationMethodId` | No       | The key of the DID to sign with. Default: the `userDid` followed by `#key-1` |

**Response** (`200`): `data` is the signed agreement, a `VerifiablePresentation`. You do not need to read it. Send it to verify as it is.

A successful call costs 1 API credit. If you call it again with the same `userDid`, you get the same agreement, and it costs 1 credit again. With another `userDid` you get `409`.

### Verify

`POST {KYC_URL}/api/v1/consent/agreements/verify`

| Field               | Required | Meaning                                                                   |
| ------------------- | -------- | ------------------------------------------------------------------------- |
| `requestId`         | Yes      | The same `requestId`                                                      |
| `agreement`         | Yes      | All of `data` from agree, unchanged                                       |
| `expectedChallenge` | Yes      | The `request.challenge` that you saved. Do not take it from the agreement |

**Response** (`200`):

```json
{
  "verification": {
    "result": "verified",
    "summary": "10 of 10 checks passed",
    "time": "2026-12-30T10:16:02.123Z",
    "requestId": "req_8fJ2mQx7VbN4tRk1LpZs9WcY",
    "userDid": "did:hid:z6Mk...",
    "checks": [
      { "name": "request-anchor", "result": "passed", "detail": "..." }
    ]
  },
  "record": {
    "type": "ConsentRecord",
    "version": 1,
    "id": "rec_a0a3W98QYgU1D2Hiw2JqAJfw",
    "request": { "...": "..." },
    "requestAnchorCredential": { "...": "..." },
    "requestAnchorTx": { "network": "...", "txHash": "...", "blockHeight": 123456, "blockHash": "..." },
    "agreement": { "...": "..." },
    "auditAnchorCredential": { "...": "..." },
    "auditAnchorTx": { "network": "...", "txHash": "..." }
  }
}
```

| Field                 | Meaning                                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `verification.result` | `verified` or `failed`                                                                                                          |
| `verification.checks` | Each check, with the reason in `detail`. If it starts with "Could not check", a service could not be reached: call verify again |
| `record`              | The complete evidence. It is missing when the result is `failed`                                                                |
| `record.id`           | The `recordId`. Save it                                                                                                         |

A failed verification is also a `200`, so always read `verification.result`.

### Get one request

`GET {KYC_URL}/api/v1/consent/requests/{requestId}`

**Response** (`200`):

```json
{
  "requestId": "req_8fJ2mQx7VbN4tRk1LpZs9WcY",
  "status": "used",
  "anchorStatus": "submitted",
  "noticeId": "ntc_3kQ9xWb7LmZa",
  "noticeVersion": 1,
  "challenge": "chl_...",
  "reference": "verify-K7QM29XD",
  "referenceLabel": "verification",
  "fingerprint": "...",
  "validUntil": "2026-12-30T10:45:00.000Z",
  "agreedAt": "2026-12-30T10:16:00.000Z",
  "usedAt": "2026-12-30T10:16:02.000Z",
  "userDid": "did:hid:z6Mk...",
  "anchorCredentialId": "...",
  "anchorTxHash": "...",
  "createdAt": "2026-12-30T10:15:00.000Z",
  "package": { "type": "ConsentRequestPackage", "...": "..." }
}
```

| Field          | Meaning                                                                                                                                                               |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`       | Can the request still be used? See below                                                                                                                              |
| `anchorStatus` | Is the request on the blockchain? See below                                                                                                                           |
| `agreedAt`     | When agree was called. `null` before that. **This is not yet a consent**                                                                                              |
| `usedAt`       | When the consent was saved. `null` before that                                                                                                                        |
| `package`      | The same data as in the response of [create a consent request](how-to-integrate-consent-management.md#create-a-consent-request). `null` until the request is anchored |

`reference`, `referenceLabel`, `sessionId`, `userDid` and the anchor fields are missing if they have no value.

| `status`  | Meaning                                                       |
| --------- | ------------------------------------------------------------- |
| `open`    | The user can agree                                            |
| `used`    | The consent is saved. It stays `used` after `validUntil`      |
| `expired` | Time ran out before a consent was saved. Create a new request |

| `anchorStatus`        | What to do                                       |
| --------------------- | ------------------------------------------------ |
| `pending`             | Wait, and call again in a few seconds            |
| `submitted`           | Continue                                         |
| `failed` or `revoked` | Create a new request                             |
| `suspended`           | The request cannot be used while it is suspended |

### Find requests

`GET {KYC_URL}/api/v1/consent/requests?search=verify-K7QM29XD`

All filters are optional. Text must match exactly.

| Filter          | Finds                                                                            |
| --------------- | -------------------------------------------------------------------------------- |
| `search`        | A `reference`, a `requestId` or a `recordId`                                     |
| `reference`     | Only a `reference`                                                               |
| `sessionId`     | Your session ID                                                                  |
| `status`        | `open`, `used` or `expired`                                                      |
| `noticeId`      | Requests for one notice                                                          |
| `noticeVersion` | Requests for one version. Send it together with `noticeId`                       |
| `proofStatus`   | `pending` or `failed`: consents that are saved, but whose record is not anchored |
| `from`, `to`    | Requests created on these days, such as `2026-12-01`. Both days are included     |
| `utcOffset`     | The time zone of these days, such as `%2B05:30` for +05:30. Default: UTC         |
| `page`          | Default: 1                                                                       |
| `limit`         | Requests on one page, 1 to 100. Default: 10                                      |

**Response** (`200`), newest first:

```json
{
  "totalCount": 1,
  "page": 1,
  "limit": 10,
  "data": [
    {
      "requestId": "req_8fJ2mQx7VbN4tRk1LpZs9WcY",
      "status": "used",
      "recordId": "rec_a0a3W98QYgU1D2Hiw2JqAJfw",
      "proofStatus": "anchored",
      "...": "..."
    }
  ]
}
```

Each request has the fields of [get one request](how-to-integrate-consent-management.md#get-one-request), without `package`, and also:

| Field         | Meaning                                                                                                                                                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `recordId`    | The consent record. `null` until the request is `used`                                                                                                                                            |
| `proofStatus` | `anchored`, `pending` or `failed`: the anchor of the consent record. `null` until the request is `used`. If it is `failed`, the consent is still saved: call verify again with the same agreement |

### Get the evidence

`GET {KYC_URL}/api/v1/consent/consents/{recordId}/report`

**Response** (`200`): `data` is the same `record` that [verify](how-to-integrate-consent-management.md#verify) returned.

You get `409` while the record is not anchored. Try again in a minute. If the error says that the anchor failed, call verify again with the same agreement.

### Errors

Every consent API returns errors in this form. The reason is in `error.details`:

```json
{
  "success": false,
  "message": "Conflict",
  "error": {
    "code": 409,
    "details": ["Consent request req_8fJ2mQx7VbN4tRk1LpZs9WcY is expired. Create a new one"]
  }
}
```

You get `404` if the notice, request or record does not exist in your service. For the other codes and what to do, see [section 6](how-to-integrate-consent-management.md#6-when-something-goes-wrong).
