# Root Christmas Control

This is a 500-point Web Exploitation ACUCyS challenge.

### Problem Description

Santa's running the Reindeer Command Center from the beach, but the control panel might not be as locked down as it looks. Holiday shortcuts, festive scripts, and trusted badges all play a role in keeping things running. Somewhere in the summer heat, a small oversight could turn a regular elf into the one calling the shots.

`https://ch6.christmas.acucysctf.org/`

### Solving the problem

Initially I believed there might be an opportunity for Cross-Site Scripting as the username you signed in with would be displayed by the page, and therefore might be used directly in the program. After spending a minute on a few payloads with no success, I decided to change direction.

Examining the source of the page, I discovered a .js file with a base64 encoded 'signing key' with the value `Q2hyaXN0bWFzMjAyNQ==`. After decoding from Base64, the key became `Christmas2025`.
Due to the existance of a signing key, I knew we were likely dealing with tokens. After capturing a GET request to the 'console' with BurpSuite's proxy, I discovered that we were using JSON Web Tokens (JWTs.) This thinking was based off the matching `payload`.`signiture` format that JWTs follow. The full 'reindeer_auth' token was `Tzo0OiJVc2VyIjoyOntzOjg6InVzZXJuYW1lIjtzOjU6InNhbnRhIjtzOjQ6InJvbGUiO3M6NDoidXNlciI7fQ%3D%3D.bc28c03a2316e7de3144fe903e08f90e192f575947916520b7a0e4a79020a0e2` 

The first step was to decipher the payload, which is commonly base64url encoded. `Tzo0OiJVc2VyIjoyOntzOjg6InVzZXJuYW1lIjtzOjU6InNhbnRhIjtzOjQ6InJvbGUiO3M6NDoidXNlciI7fQ%3D%3D` became `O:4:"User":2:{s:8:"username";s:5:"santa";s:4:"role";s:4:"user";}` after using [Cyberchef's](https://gchq.github.io/CyberChef) 'URL Decode' and 'From Base64' operations. 

The second step is understanding the signature. As the signature was 256 bits long, my assumption was that it was hashed with a SHA-256 HMAC algorithm. To verify, I entered the decoded payload into the 'HMAC' operation, using the `Christmas2025` key that was discovered earlier, and sure enough it matched the original!

Now that we have figured out how the token is manufactured, it's time to forge our own. I edited the original payload to become: `O:4:"User":2:{s:8:"username";s:5:"santa";s:4:"role";s:5:"admin";}`. The key changes are the 's' (likely size) value and the 'role' name value. We directly change our role to admin here. I use this value to recreate the signature. Using the 'HMAC' operation with SHA-256 and the same key. `3e6a8430442b4701740f685cea405baa4f96ace220894725fc979f7d278c275f` is our **signature**.

Next, I encoded the new payload with base64 and url encoding. `Tzo0OiJVc2VyIjoyOntzOjg6InVzZXJuYW1lIjtzOjU6InNhbnRhIjtzOjQ6InJvbGUiO3M6NToiYWRtaW4iO30%3D` is our **payload**.

Finally, the token becomes **payload** + **.** + **signature**, so `Tzo0OiJVc2VyIjoyOntzOjg6InVzZXJuYW1lIjtzOjU6InNhbnRhIjtzOjQ6InJvbGUiO3M6NToiYWRtaW4iO30%3D.3e6a8430442b4701740f685cea405baa4f96ace220894725fc979f7d278c275f` We can replace the origninal `reindeer_auth` value with this. Sending it reveals the flag:
![flag.png](flag.png) 
