
# rate-limited-allow-list

This service is intended to reduce the amount of code service teams need to write, maintain and later remove for managing a gradual rollout of a service or feature to a group of users (for example, as part of a private beta rollout). It is responsible for storing a list of the user's identifiers and the rollout limits, and allow the service can check against that allow list.

## How does it work

This service allows you to specify the number of users you want to allow, i.e. the rate, by setting that limit. When a user's identifier is not already stored and the total count of users is within the configured limits for that allow list, the user will be added to the list and a positive response will be returned. If the configured limit for new users has already been reached and the user's identifier is not on the allow list, a negative response is returned, indicating to the calling service that they should not allow the user into their service. Currently, an allow list will expire after 90 days. Similarly, a user record will also expire after 90 days, even if the allow list is recreated.

You can manage the numbers of users to onboard over time - add, remove, to control the rate at which users are onboarded via the admin frontend [rate-limited-allow-list-admin-frontend](https://github.com/hmrc/rate-limited-allow-list-admin-frontend). 

## What it is not

- It is not a replacement for other forms of authentication or authorisation. You should still make use of other predicates to ensure a user is allowed to use your service.
- It is not for storing values that need to be retrieved - it only allows you to check if a value is present. You cannot retrieve the original values back.
- It is not for long-term storage. The production TTL is set to 90 days since last update.
- It is not intended for "feature flagging" functionality in your service which can be done via config.
- It does not allow multiple identifiers to be checked in a single request. It is intended for single lookups.
- It does not allow "partial matches". Identifiers must match exactly.

## Integrating with rate-limited-allow-list

### 1. Decide on the identifier and the name for the allow list

Before starting any implementation you should decide upon a stable identifier you will use to identify users. For example, a national insurance number or other identifier retrieved from auth. _This cannot be a value provided by a user themselves_. Consider how agents, or groups with the same enrolment allocated to multiple accounts, will be affected if you use either the account identifier or a tax enrolment for the allow list.

You should also decide upon the name for the allow list. A service can have multiple allow lists and each will be treated as independent of the other. For example for use in a service named `fake-frontend` for a private beta, you can use the name `fake-frontend-private-beta-2026`.

If the same allow list needs to be used across multiple services, for example if you have multiple frontends, then you should choose one service as the service this will be associated with and use that service and the allow list name in all request.

If you have multiple user-facing microservices then all will need to use the same shared allow list. Allow lists are associated with an single microservice, which is a limitation of the authentication system used, however you will be prompted to enter the names of the service that will be allowed to use the allow list. For example `abc-frontend` and `defg-frontend` might be part of the same digital service. You can create the allow list for `abc-frontend` and allow `defg-frontend`. When calling the allow list from `defg-frontend` you will use `abc-frontend` in the path.

### 2. Create the config for the allow list

Using the admin service, [rate-limited-allow-list-admin-frontend](https://github.com/hmrc/rate-limited-allow-list-admin-frontend) create the allow list. When you create the allow list you will be prompted to specify which microservices are allowed to use this allow list.

### 3. Add a connector to your service

The service exposes a [single endpoint](#add-user-to-allow-list) to consuming services where service is the name of your service and feature is a name you chose previously. You must add appropriate tests to ensure this functionality works as you expect. 

Work with your performance analyst to determine what they may need to measure the performance impact of moving users to the new feature. In your connector you can choose to add metrics for these - for example if you want to track how many users are onboarded and match a profile - eg they are agent, then you can add metrics for that as needed. Avoid double counting by detecting if users were already added using the response returned.

### 4. Managing the number of users for an allow list

The number of users can be managed in the admin service [rate-limited-allow-list-admin-frontend](https://github.com/hmrc/rate-limited-allow-list-admin-frontend).

## API 

### Add user to allow list

This endpoint is used to add a user to the allow list. 

**URL:** `/rate-limited-allow-list/services/:service/allow-list/:allowList`

**Method:** `POST`

**Data Params:**
- content-type
- request body: JSON object
- Fields
    - `identifer`
    - is required: true
    - type: string

**Success Response:**
- **Status:** 200 <br/>
- **Content:**
    ```json
    { 
      "included": true 
    }
    ```
- **Description**:
    - included is true when the user is added to the list or has been added previously.
    - included is false when the user limits are reached.

**Error Response:**

- **Status:** 400

- **Description:** This error is returned when an request body is sent.

## License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
