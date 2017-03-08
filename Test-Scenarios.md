### Negative Test Cases
- Client (browser etc.,) is not connected to server (either due to user is offline or internet is not working or timing out), upon which if a command is received (either by voice or text etc.,) system should be responsive enough to inform the user about the problem and politely refuse to work

- When user types something, which is in other language or font, which Lucy cannot understand 
     - Eg. 
         - `$#@!*??`  
         - `朋五麼最要國平好小，發演的！`

- When user just types in a link or dictates a link, which does not exists (returned with 4xx or 5xx response code)

### User Experience Test Cases

- What is the average length of the conversation? is it long enough, which indicates the BOT is able to provide smart responses, hence user can carry longer conversations