## Crear Miembro

### Descripción

Permite la creación de nuevos miembros al equipo.

### Responsable

* Camilo Tafur
* Ivan Rodriguez
  
### Escenarios de prueba

1. Crear un nuevo miembro
2. Crear un nuevo miembro con un correo invalido

### Herramientas

#### Kraken

##### properties.json

```json
{
  "LOGIN_URL": "http://localhost:2368/ghost/#/signin",
  "USERNAME": "user@test.com",
  "PASSWORD": "Pass12345"
}
```

##### update_website.feature

```feature
Feature: Create member

  @user1 @web
  Scenario: As an administrator user I want to create a member
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the page members item
    And I wait for 1 seconds
    When I click the new member button
    And I wait for 1 seconds
    When I enter the member name "Test"
    And I wait for 1 seconds
    When I enter the member email "<USERNAME>"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see the success member creation

  @user2 @web
  Scenario: As an administrator user I want to create a member wihout a valid email
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the page members item
    And I wait for 1 seconds
    When I click the new member button
    And I wait for 1 seconds
    When I enter the member name "Test"
    And I wait for 1 seconds
    When I enter the member email "test"
    And I wait for 1 seconds
    When I click the save button
    And I wait for 1 seconds
    Then I see a error message
```

##### update-website-steps.js

```js
const { When, Then } = require('@cucumber/cucumber');
const { expect } = require('chai');

When('I click the page members item', async function () {
  const element = await this.driver.$('a[href="#/members/"]');
  return await element.click();
});

When('I click the new member button', async function () {
  const element = await this.driver.$('a[href="#/members/new/"]');
  return await element.click();
});

When('I enter the member name {kraken-string}', async function (location) {
  const element = await this.driver.$('#member-name');
  return await element.setValue(location);
});

When('I enter the member email {kraken-string}', async function (location) {
  const element = await this.driver.$('#member-email');
  return await element.setValue(location);
});

When('I click the subscribed to newsletter button', async function () {
  const element = await this.driver.$('.switch');
  return await element.click();
});

Then('I see the success member creation', async function () {
  const element = await this.driver.$$('span*=Saved');
  expect(element).to.exist;
});

Then('I see a error message', async function () {
  const element = await this.driver.$$('span*=Retry');
  expect(element).to.exist;
});
```

#### Playwright
```js   
    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Create member - Scenario 1 - As an administrator user I want to create a member')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Create Member - Scenario 1/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/members/"]').first().click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 1/2 - Click Members.png'});
    await page.locator('a[href="#/members/new/"]').first().click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 1/3 - Click new member.png'});
    await page.type('input[id=member-name]', 'New member');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 1/4 - Fill the member name.png'});
    await page.type('input[id=member-email]', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 1/5 - Fill the member email.png'});
    await page.locator('text=Save').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 1/6 - Update the website successfully.png'})
    console.log('Create member - Scenario 1 - Completed')

    browser = await playwright[browserType].launch();
    context = await browser.newContext();
    page = await context.newPage();

    //Abrir la URL a probar en la página y cargar el proyecto en una SPA
    await page.goto(url);
    await new Promise(r => setTimeout(r, 3000));
    console.log('Project loaded');

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Create member - Scenario 2 - As an administrator user I want to avoid creating a member with an invalid email')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.type('input[id=identification]', adminUser);
    await new Promise((r) => setTimeout(r, 1000));
    await page.type('input[id=password]', password);
    await new Promise((r) => setTimeout(r, 1000));
    await page.screenshot({ path: './Create Member - Scenario 2/1 - Sign in.png' });
    await page.click('.login.gh-btn.gh-btn-login');
    await new Promise((r) => setTimeout(r, 3000));
    await page.locator('a[href="#/members/"]').first().click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 2/2 - Click Members.png'});
    await page.locator('a[href="#/members/new/"]').first().click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 2/3 - Click new member.png'});
    await page.type('input[id=member-name]', 'New member');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 2/4 - Fill the member name.png'});
    await page.type('input[id=member-email]', 'invalid-email');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 2/5 - Fill the member email.png'});
    await page.locator('text=Save').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.locator('text=Invalid Email.')
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Create Member - Scenario 2/6 - Update the website successfully.png'})
    console.log('Create member - Scenario 2 - Completed')
```