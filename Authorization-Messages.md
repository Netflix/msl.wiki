When a user wishes to perform a sequence of operations, one or more messages involved in the transaction is likely to grant authorization or move the process forward. The state of that sequence must be carried forward and the operations themselves must be protected against out-of-order execution. Service tokens are an excellent method by which to accomplish this.

This communication occurs between a trusted services network client and server.

h3. Request Properties

|_. Security Property |_. API Return Value |_. Reason |
| Encryption Required | true | The request contains confidential and sensitive data. |
| Integrity Protection Required | true | Data modification may result in incorrect or invalid data being used for the operation. |
| Non-Replayable Required | true | A replayed request would create inconsistent or incorrect state data. |
| Service Tokens Expected | true | The response will include a service token. |
| User Associated | string
@UserAuthenticationData@ | The request is made on behalf of the specific user. User authentication data must be provided if a user ID token does not already exist. |

h3. Response Properties

|_. Security Property |_. API Return Value |_. Reason |
| Encryption Required | true | The response may contain confidential or sensitive data used for the next operation of the sequence or to confirm the operation succeeded. |
| Integrity Protection Required | true | Data modification may result in incorrect data or an incorrect confirmation. |
| Non-Replayable Required | false | Responses are always non-replayable. |
| Service Tokens Expected | false | Trusted services servers do not expect clients to issue service tokens. |
| User Associated | @null@
@null@ | The trusted services response is not associated with a user. |