## backendService.login(attrs)

Attempt to authenticate via backend using credentials provided in `attrs` argument.

```javascript
# Example login
let credentials = {
  EmailAddress: 'tester@localhost',
  Password: 'mypassword1'
};
backendService
  .login(credentials)
  .then(function (res) => {
    let session = res.data;
  })
  .catch(function (err) => {
  });
```