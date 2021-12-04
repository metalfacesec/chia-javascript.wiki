Welcome to the official chia-javascript documentation! Below you will find info and examples for all of the functionality in this library.

## Installation
You can install the library using the command below.

`npm install chia-javascript`

## Full Documentation

#### Wallet
**getWallets()**

_This function grabs a list of wallets._

Example:
```javascript
const { Wallet } = require('chia-javascript');

async function getWallets() {
        try {
                let wallet = new Wallet();
                let a = await wallet.getWallets();
                console.log(a);
        } catch (err) {
                console.log(err);
        }
}

// Or the same thing using promises
let walletWithPromise = new Wallet();
walletWithPromise.getWallets()
.then(response => {
        console.log(response);
})
.catch(error => {
        console.log(error);
});

getWallets();

```

Response:
```javascript
{
  success: true,
  wallets: [ { data: '', id: 1, name: 'Chia Wallet', type: 0 } ]
}
```



