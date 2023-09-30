# Server/Client Message Codes

When the ChatJS server and client interact with each other, they send with their message certain codes.

## Server to Client Codes

| Code | Op    | Type | Explanation |
| ---- | ----- | ---- | - |
| `0`  |       |      | This message deals with establishing new connections and signing in, or signing up. |
| `0`  | `0`   |      | Success: A connection has been established. |
| `0`  | `1`   |      | This message deals with confirmation codes or registration errors. |
| `0`  | `1`   | `0`  | Success: The confirmation code has been sent. |
| `0`  | `1`   | `1`  | Error: An account already registered the email. |
| `0`  | `1`   | `2`  | Error: An account already registered the username. |
| `0`  | `1`   | `3`  | Error: The password is not strong enough. |
| `0`  | `2`   |      | This message deals with responses to a registration confirmation code. |
| `0`  | `2`   | `0`  | Success: The account was been successfully created. |
| `0`  | `2`   | `1`  | Error: Incorrect code inputted. |
| `0`  | `2`   | `2`  | Error: Confirmation code has expired. |
| `0`  | `401` |      | Error: The user has given an incorrect password. |
| `0`  | `403` |      | Error: The user has an invalid session ID. |
| `0`  | `404` |      | Error: The user has given an incorrect username. |
| `1`  |       |      | This message deals with resuming a discontinued user session. |
| `1`  | `0`   |      | Sent all messages to the user, but not images. |
| `4`  |       |      | This message deals with social interactions, like friend requests, or notifications. |
| `4`  | `0`   |      | Returned main social data about user. |
| `4`  | `1`   |      | A user was sent a new friend request. |
| `4`  | `2`   |      | Success: User's friend request accepted. |
| `4`  | `3`   |      | Failure: User's friend request rejected. |
| `4`  | `4`   |      | Success: User's friend request cancelled. |
| `4`  | `5`   |      | Success: The user's friend request that was submitted was recognized. |
| `4`  | `6`   |      | Notification for a profile edit request. |
| `4`  | `7`   |      | User removed from a friend group, or DM. |
| `4`  | `8`   |      | User has been sent a message by a friend. |
| `5`  |       |      | Success: The user has sent a message to the server. |
| `10` |       |      | Success: The user's ping has been recognized. A.k.a a 'pong'. |