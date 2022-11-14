## Actualizar sitio web

### Descripción

Permite actualizar la información del sitio web donde se visualizan los posts y las páginas

### Responsable

* Camilo Tafur
* Ivan Rodriguez
  
### Escenarios de prueba

1. Actualizar el título del sitio web
2. Actualizar el lenguaje de publicacion del sitio web
3. Actualizar la metadata del sitio web
4. Actualizar la tarjeta informativa del twitter del sitio web
5.  Actualizar las cuentas de redes sociales del sitio web

### Herramientas

#### Kraken

##### properties.json

```json
{
  "LOGIN_URL": "http://localhost:2368/ghost/#/signin",
  "USERNAME": "dc.tafur10@uniandes.edu.co",
  "PASSWORD": "MISW202216"
}
```

##### update_website.feature

```feature
Feature: Update website

  @user1 @web
  Scenario: As an administrator user I want to update my website title
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the settings button
    And I wait for 1 seconds
    When I click the general button
    And I wait for 1 seconds
    When I click the title and description expand button
    And I wait for 1 seconds
    When I enter the new website title "My updated website title"
    When I click the save button
    And I wait for 1 seconds
    Then I see the success update title message

  @user2 @web
  Scenario: As an administrator user I want to update my website publication language
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the settings button
    And I wait for 1 seconds
    When I click the general button
    And I wait for 1 seconds
    When I click the publication language expand button
    And I wait for 1 seconds
    When I enter the new language "es"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see the success update title message

  @user3 @web
  Scenario: As an administrator user I want to update mywebsite meta data
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the settings button
    And I wait for 1 seconds
    When I click the general button
    And I wait for 1 seconds
    When I click the meta data expand button
    And I wait for 1 seconds
    When I enter the meta title "Group 20"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see the success update title message

  @user4 @web
  Scenario: As an administrator user I want to update mywebsite twitter card
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the settings button
    And I wait for 1 seconds
    When I click the general button
    And I wait for 1 seconds
    When I click the twitter data expand button
    And I wait for 1 seconds
    When I enter the twitter title "My updated website title"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see the success update title message

  @user5 @web
  Scenario: As an administrator user I want to update mywebsite social accounts
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the settings button
    And I wait for 1 seconds
    When I click the general button
    And I wait for 1 seconds
    When I click the social accounts expand button
    And I wait for 1 seconds
    When I enter a facebook website "https://www.facebook.com/ghost"
    And I wait for 1 seconds
    When I enter a twitter website "https://www.twiite.com/ghost"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see the success update title message
```

##### update-website-steps.js

```js
const { When, Then } = require('@cucumber/cucumber');
const { expect } = require('chai');

When('I click the settings button', async function () {
  const element = await this.driver.$('a[href="#/settings/"]');
  return await element.click();
});

When('I click the general button', async function () {
  const element = await this.driver.$('a[href="#/settings/general/"]');
  return await element.click();
});

When('I click the title and description expand button', async function () {
  const element = await this.driver.$('span*=Expand');
  const parent = await element.$('..');
  return await parent.click();
});

When('I click the publication language expand button', async function () {
  const elements = await this.driver.$$('span*=Expand');
  const parent = await elements[2].$('..');
  return await parent.click();
});

When('I click the meta data expand button', async function () {
  const elements = await this.driver.$$('span*=Expand');
  const parent = await elements[3].$('..');
  return await parent.click();
});

When('I click the twitter data expand button', async function () {
  const elements = await this.driver.$$('span*=Expand');
  const parent = await elements[4].$('..');
  return await parent.click();
});

When('I click the social accounts expand button', async function () {
  const elements = await this.driver.$$('span*=Expand');
  const parent = await elements[6].$('..');
  return await parent.click();
});

When('I enter the new website title {kraken-string}', async function (location) {
  const element = await this.driver.$('.ember-text-field.gh-input.ember-view');
  return await element.setValue(location);
});

When('I enter the new language {kraken-string}', async function (location) {
  const element = await this.driver.$('.ember-text-field.gh-input.ember-view');
  return await element.setValue(location);
});

When('I enter the meta title {kraken-string}', async function (location) {
  const element = await this.driver.$('.ember-text-field.gh-input.ember-view');
  return await element.setValue(location);
});

When('I enter the twitter title {kraken-string}', async function (location) {
  const element = await this.driver.$('.ember-text-field.gh-input.ember-view');
  return await element.setValue(location);
});

When('I enter a facebook website {kraken-string}', async function (location) {
  const element = await this.driver.$('input[placeholder="https://www.facebook.com/username"]');
  return await element.setValue(location);
});

When('I enter a twitter website {kraken-string}', async function (location) {
  const element = await this.driver.$('input[placeholder="https://twitter.com/username"]');
  return await element.setValue(location);
});

Then('I see the success update title message', async function () {
  const element = await this.driver.$$('span*=Saved');
  expect(element).to.exist;
});
```

#### Playwright
```js   
    console.log('--------------------------------------------------------------------------------------------------------------');
    console.log('Update website - Scenario 1 - As an administrator user I want to update my website title');
    console.log('--------------------------------------------------------------------------------------------------------------');
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 1/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/settings/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 1/2 - Click general settings.png' });
    await page.locator('a[href="#/settings/general/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('text=Expand').first().click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('.ember-text-field.gh-input.ember-view').first().fill('My updated website title');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 1/3 - Fill the title form.png' });
    await page.locator('text=Save').click();
    await new Promise((r) => setTimeout(r, 500));
    await page.screenshot({ path: './Update website - Scenario 1/4 - Update the website successfully.png' });
    console.log('Update website - Scenario 1 - Completed');

    console.log('--------------------------------------------------------------------------------------------------------------');
    console.log('Update website - Scenario 2 - As an administrator user I want to update my website publication language');
    console.log('--------------------------------------------------------------------------------------------------------------');
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 2/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/settings/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 2/2 - Click general settings.png' });
    await page.locator('a[href="#/settings/general/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('text=Expand>>nth=2').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('.ember-text-field.gh-input.ember-view').first().fill('es');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 2/3 - Fill the publication language.png' });
    await page.locator('text=Save').click();
    await new Promise((r) => setTimeout(r, 500));
    await page.screenshot({ path: './Update website - Scenario 2/4 - Update the website successfully.png' });
    console.log('Update website - Scenario 2 - Completed');

    console.log('--------------------------------------------------------------------------------------------------------------');
    console.log('Update website - Scenario 3 - As an administrator user I want to update my website meta data');
    console.log('--------------------------------------------------------------------------------------------------------------');
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 3/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/settings/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 3/2 - Click general settings.png' });
    await page.locator('a[href="#/settings/general/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('text=Expand>>nth=3').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('#metaTitle').fill('content management system');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 3/3 - Fill the meta data.png' });
    await page.locator('#metaDescription').fill('custom pages');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 3/4 - Fill the meta description.png' });
    await page.locator('text=Save').click();
    await new Promise((r) => setTimeout(r, 500));
    await page.screenshot({ path: './Update website - Scenario 3/5 - Update the website successfully.png' });
    console.log('Update website - Scenario 3 - Completed');

    console.log('--------------------------------------------------------------------------------------------------------------');
    console.log('Update website - Scenario 4 - As an administrator user I want to update my website twitter card');
    console.log('--------------------------------------------------------------------------------------------------------------');
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 4/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/settings/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 4/2 - Click general settings.png' });
    await page.locator('a[href="#/settings/general/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('text=Expand>>nth=4').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('#twitterTitle').fill('My website title updated');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 4/3 - Fill the twitter title.png' });
    await page.locator('#twitterDescription').fill('content');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 4/4 - Fill the twitter description.png' });
    await page.locator('text=Save').click();
    await new Promise((r) => setTimeout(r, 500));
    await page.screenshot({ path: './Update website - Scenario 4/5 - Update the website successfully.png' });
    console.log('Update website - Scenario 4 - Completed');

    console.log('--------------------------------------------------------------------------------------------------------------');
    console.log('Update website - Scenario 5 - As an administrator user I want to update my website social accounts');
    console.log('--------------------------------------------------------------------------------------------------------------');
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 5/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/settings/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 5/2 - Click general settings.png' });
    await page.locator('a[href="#/settings/general/"]').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('text=Expand>>nth=6').click();
    await new Promise((r) => setTimeout(r, 1000));
    await page.locator('.gh-input').first().fill('https://www.facebook.com/ghost');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 5/3 - Fill the facebook page url.png' });
    await page.locator('.gh-input>>nth=1').fill('https://www.twitter.com/ghost');
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Update website - Scenario 5/4 - Fill the twitter profile url.png' });
    await page.locator('text=Save').click();
    await new Promise((r) => setTimeout(r, 500));
    await page.screenshot({ path: './Update website - Scenario 5/5 - Update the website successfully.png' });
    console.log('Update website - Scenario 5 - Completed');
```