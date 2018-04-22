# Errors

# Client-side errors


> Contract has not been deployed to detected network (network/artifact mismatch)

https://ethereum.stackexchange.com/questions/19037/truffle-webpack-starts-with-error-metacoin-has-not-been-deployed-to-detected-ne?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

steps

step 1.
```
curl -X POST --data  '{"jsonrpc":"2.0","method":"net_version","params":[]}' http://localhost:7545
```

step 2. set network_id in `truffle.js`:
```
module.exports = {
  // See <http://truffleframework.com/docs/advanced/configuration>
  // for more about customizing your Truffle configuration!
  networks: {
    development: {
      host: "127.0.0.1",
      port: 7545,
      network_id: "4447" // Match any network id
    }
  }
};
```

step 3. delete `build/contracts` folder

step 4. run `truffle migrate --reset`

