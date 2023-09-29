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
| `1`  |       |      | This message deals with  |
| `1`  | `0`   |      | X |
| `4`  |       |      | X |
| `4`  | `0`   |      | X |
| `4`  | `1`   |      | X |
| `4`  | `2`   |      | X |
| `4`  | `3`   |      | X |
| `4`  | `4`   |      | X |
| `4`  | `5`   |      | X |
| `4`  | `6`   |      | X |
| `4`  | `7`   |      | X |
| `4`  | `8`   |      | X |
| `5`  |       |      | X |
| `10` |       |      | X |

### Code `0`: New Connection

A new connection has been established between the server and a client. It occurs when a client initially connects to the server. Along with this code, an additional opcode and type code are given to show the status of the new connection:

### Code `1`: Resume Session

This code indicates that the server is instructing the client to resume a previously established session. This is important in scenarios where a client temporarily disconnected and is now rejoining the session.

### Code `4`: Socials

This code signifies that the server is sending social-related information or updates to the client. Social includes friend requests, notifications, or other social interaction data.

### Code `5`: Message Sent

This code indicates that a message has been sent from the server to the client. The content and purpose of the message are conveyed in the message payload.

### Code `10`: Pong

In network communications, a "ping" is often used to check the reachability of a host. The "pong" is the response to a ping. In this context, it is a response from the server to acknowledge the client's ping or to indicate that the server is still responsive.