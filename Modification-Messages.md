A user will occasionally update their personal information such as contact information or payment information. Or request some other action that results in a state change such as making a purchase or submitting a forum post. Such a change or action should be protected from unauthorized inspection as well as from replays which may have undesirable consequences.

This communication occurs between a trusted services network client and server.

h3. Request Properties

|_. Security Property |_. API Return Value |_. Reason |
| Encryption Required | true | The request contains confidential and sensitive user data. |
| Integrity Protection Required | true | Data modification may cause the server to update the user's account with incorrect or invalid information, or to conduct an unauthorized transaction. |
| Non-Replayable Required | true | A replayed request would overwrite any newer account information or perform a transaction multiple times. |
| Service Tokens Expected | false | No service tokens are expected. |
| User Associated | string
@UserAuthenticationData@ | The request is made on behalf of the specific user. User authentication data must be provided if a user ID token does not already exist. |

h3. Response Properties

|_. Security Property |_. API Return Value |_. Reason |
| Encryption Required | true | The response may contain confidential or sensitive data confirming receipt. |
| Integrity Protection Required | true | Data modification may result in an incorrect confirmation message being displayed to the user. |
| Non-Replayable Required | false | Responses are always non-replayable. |
| Service Tokens Expected | false | The response is the last communication for this MSL transaction. Therefore no service tokens are expected in response to the response. |
| User Associated | @null@
@null@ | The trusted services response is not associated with a user. |