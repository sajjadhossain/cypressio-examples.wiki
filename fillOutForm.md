This method fills out the form dynamically, the form is visible on the home page. It is different from `type` in that it invokes the `assertFormElements` and `assertInputValues` method when called. In order to use this function agnostically, you need to change the fixtures it asserts against in `fixtures/test-application/test_application/elements/form.js` and change the loop logic in `cypress/support/assertions/formElements.js`.

We should use Cypress commands in this fashion because it is both modular and allows us to reuse the commands dynamically.

Use `cy.fillOutForm()` to call this method.

## page object

The page object should look like this:

```js
module.exports = {
  inputs: {
    total: 9,
    identifiers: [
      '#input__text',
      '#input__password',
      '#input__webaddress',
      '#input__emailaddress',
      '#input__phone',
      '#input__search',
      '#input__text2',
      '#input__text3',
      '#input__text4'
    ]
  }
}
```

## values object

The values object should look like this:

```js
{
  inputs: [
    'Some Unique Input',
    'AVery5afePa55w0rd',
    'http://withpulp.com',
    'sajjad@withpulp.com',
    '347-661-3441',
    'Some Unique Search Term',
    '1000000',
    'Some Unique Error Message',
    'Some Unique Validation Message'
  ]
}
```
