## Actualizar perfil

### Descripción

Permite actualizar la información del usuario autenticado, así como la contraseña de inicio de sesión

### Responsable

* Camilo Tafur
* Ivan Rodriguez
  
### Escenarios de prueba

1. Actualizar la información del usuario
2. Cambiar la contraseña cuando se ha escrito la antigua contraseña mal
3. Cambiar la contraseña exitosamente

### Herramientas

#### Kraken

##### properties.json

```json
{
  "LOGIN_URL": "http://localhost:2368/ghost/#/signin",
  "USERNAME": "dc.tafur10@uniandes.edu.co",
  "PASSWORD": "MISW202216",
  "NEW_PASSWORD": "MISW202215",
  "WRONG_PASSWORD": "WRONGPASSWORD"
}
```

##### update_profile.feature

```feature
Feature: Update profile

  @user1 @web
  Scenario: As an administrator user I want to update my profile
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the user dropdown trigger
    And I wait for 1 seconds
    When I click the profile menu item
    And I wait for 1 seconds
    When I click the location input
    And I wait for 1 seconds
    When I enter location "My updated location"
    And I wait for 1 seconds
    When I enter website "http://myupdatedwebsite.com"
    And I wait for 1 seconds
    When I enter facebook profile "https://www.facebook.com/myusername"
    And I wait for 1 seconds
    When I enter twitter profile "https://www.twitter.com/myusername"
    And I wait for 1 seconds
    When I enter bio "My updated bio"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see the success update profile message

  @user2 @web
  Scenario: As an administrator user I want to change my password
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the user dropdown trigger
    And I wait for 1 seconds
    When I click the profile menu item
    And I wait for 1 seconds
    When I click the old password input
    And I wait for 1 seconds
    When I enter the old password "<PASSWORD>"
    And I wait for 1 seconds
    When I enter the new password "<NEW_PASSWORD>"
    And I wait for 1 seconds
    When I confirm the new password "<NEW_PASSWORD>"
    And I wait for 1 seconds
    When I click the change password button
    And I wait for 1 seconds
    Then I see the success change password message

  @user3 @web
  Scenario: As an administrator user I want to ensure my password can not be changed if it is not correct
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the user dropdown trigger
    And I wait for 1 seconds
    When I click the profile menu item
    And I wait for 1 seconds
    When I click the old password input
    And I wait for 1 seconds
    When I enter a wrong password "<WRONG_PASSWORD>"
    And I wait for 1 seconds
    When I enter the new password "<NEW_PASSWORD>"
    And I wait for 1 seconds
    When I confirm the new password "<NEW_PASSWORD>"
    And I wait for 1 seconds
    When I click the change password button
    And I wait for 1 seconds
    Then I see the error change password message
```

##### update-profile-steps.js

```js
const { When, Then } = require('@cucumber/cucumber');
const { expect } = require('chai');

When('I click the user dropdown trigger', async function () {
  const element = await this.driver.$('.ember-view.ember-basic-dropdown-trigger');
  return await element.click();
});

When('I click the profile menu item', async function () {
  const element = await this.driver.$('*=Your profile');
  return await element.click();
});

When('I click the location input', async function () {
  const element = await this.driver.$('#user-location');
  return await element.click();
});

When('I enter location {kraken-string}', async function (location) {
  const element = await this.driver.$('#user-location');
  return await element.setValue(location);
});

When('I enter website {kraken-string}', async function (website) {
  const element = await this.driver.$('#user-website');
  return await element.setValue(website);
});

When('I enter facebook profile {kraken-string}', async function (facebook) {
  const element = await this.driver.$('#user-facebook');
  return await element.setValue(facebook);
});

When('I enter twitter profile {kraken-string}', async function (twitter) {
  const element = await this.driver.$('#user-twitter');
  return await element.setValue(twitter);
});

When('I enter bio {kraken-string}', async function (bio) {
  const element = await this.driver.$('#user-bio');
  return await element.setValue(bio);
});

When('I click the old password input', async function () {
  const element = await this.driver.$('#user-password-old');
  return await element.click();
});

When('I enter the old password {kraken-string}', async function (oldPassword) {
  const element = await this.driver.$('#user-password-old');
  return await element.setValue(oldPassword);
});

When('I enter a wrong password {kraken-string}', async function (wrongPassword) {
  const element = await this.driver.$('#user-password-old');
  return await element.setValue(wrongPassword);
});

When('I enter the new password {kraken-string}', async function (newPassword) {
  const element = await this.driver.$('#user-password-new');
  return await element.setValue(newPassword);
});

When('I confirm the new password {kraken-string}', async function (confirmPassword) {
  const element = await this.driver.$('#user-new-password-verification');
  return await element.setValue(confirmPassword);
});

When('I click the change password button', async function () {
  const element = await this.driver.$('span*=Change Password');
  const parent = await element.$('..');
  return await parent.click();
});

Then('I see the success update profile message', async function () {
  const element = await this.driver.$$('span*=Saved');
  expect(element).to.exist;
});

Then('I see the success change password message', async function () {
  const element = await this.driver.$$('.gh-notification');
  expect(element).to.exist;
});

Then('I see the error change password message', async function () {
  const element = await this.driver.$$('.gh-alert.gh-alert-red');
  expect(element).to.exist;
});
```

#### Playwright

```js
console.log('--------------------------------------------------------------------------------------------------------------');
console.log('Update profile - Scenario 1 - As an administrator user I want to update my profile');
console.log('--------------------------------------------------------------------------------------------------------------');
await page.type('input[id=identification]', adminUser);
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=password]', password);
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 1/1 - Sign in.png' });
await page.click('.login.gh-btn.gh-btn-login');
await new Promise((r) => setTimeout(r, 3000));
await page.locator('.ember-view.ember-basic-dropdown-trigger').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 1/2 - Click your profile.png' });
await page.locator('text=Your profile').click();
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-location]', 'My updated location');
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-website]', 'http://myupdatedwebsite.com');
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-facebook]', 'https://www.facebook.com/myusername');
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-twitter]', 'https://www.twitter.com/myusername');
await new Promise((r) => setTimeout(r, 1000));
await page.type('textarea[id=user-bio]', 'My updated bio');
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 1/3 - Fill the profile form.png' });
await page.locator('text=Save').click();
await new Promise((r) => setTimeout(r, 500));
await page.screenshot({ path: './Update profile - Scenario 1/4 - Update the profile successfully.png' });
console.log('Update profile - Scenario 1 - Completed');

console.log('--------------------------------------------------------------------------------------------------------------');
console.log('Update profile - Scenario 2 - As an administrator user I want to ensure my password can not be changed if it is not correct');
console.log('--------------------------------------------------------------------------------------------------------------');
await page.type('input[id=identification]', adminUser);
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=password]', password);
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 2/1 - Sign in.png' });
await page.click('.login.gh-btn.gh-btn-login');
await new Promise((r) => setTimeout(r, 3000));
await page.locator('.ember-view.ember-basic-dropdown-trigger').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 2/2 - Click your profile.png' });
await page.locator('text=Your profile').click();
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-password-old]', 'FakePassword');
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-password-new]', 'MISW202216');
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-new-password-verification]', 'MISW202216');
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 2/3 - Fill the password form.png' });
await page.locator('text=Change Password').click();
await new Promise((r) => setTimeout(r, 500));
await page.screenshot({ path: './Update profile - Scenario 2/4 - Change the profile unsuccessfully.png' });
console.log('Update profile - Scenario 2 - Completed');

console.log('--------------------------------------------------------------------------------------------------------------');
console.log('Update profile - Scenario 3 - As an administrator user I want to change my password');
console.log('--------------------------------------------------------------------------------------------------------------');
await page.type('input[id=identification]', adminUser);
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=password]', password);
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 3/1 - Sign in.png' });
await page.click('.login.gh-btn.gh-btn-login');
await new Promise((r) => setTimeout(r, 3000));
await page.locator('.ember-view.ember-basic-dropdown-trigger').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 3/2 - Click your profile.png' });
await page.locator('text=Your profile').click();
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-password-old]', password);
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-password-new]', 'MISW202215');
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=user-new-password-verification]', 'MISW202215');
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Update profile - Scenario 3/3 - Fill the password form.png' });
await page.locator('text=Change Password').click();
await new Promise((r) => setTimeout(r, 500));
await page.screenshot({ path: './Update profile - Scenario 3/4 - Change the profile succesfully.png' });
console.log('Update profile - Scenario 3 - Completed');
```