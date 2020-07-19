It's pretty simple to use Southnode. Start by adding it to the file you're working in:
```js
const SouthNode = require('southnode')
const sn = new SouthNode()
```

Then, append an API reference to the end of `sn` (use camelcase, per JavaScript standard):

## .profile(username)
### Arguments:
- **username:**
  - **Type:** String
  - **Required?** Yes
### Example:
```js
sn.profile("doamatto")
  .then(res => {
    console.log(res);
  }).catch(e => {
    console.error(e);
});
```

## .miniProfile(username)
### Arguments:
- **username:**
  - **Type:** String
  - **Required?** Yes
### Example:
```js
sn.miniProfile("doamatto")
  .then(res => {
    console.log(res);
  }).catch(e => {
    console.error(e);
});
```

## .lobby(lobbyid, authToken)
### Arguments:
- **lobbyid:**
  - **Type:** String
  - **Required?** Yes
- **authToken:**
  - **Type:** String
  - **Required?** No
### Example:
```js
sn.lobby("c1503ee1-c0c8-4daa-8fa8-33db2731ea4d", "57fefbb8-a772-4f13-a56d-902fbb12f170")
  .then(res => {
    console.log(res);
  }).catch(e => {
    console.error(e);
});
```